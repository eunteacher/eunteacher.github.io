---
layout: post
title: '[Server Day 20] 더미 노드와 참조 횟수로 구현하는 락프리 큐'
date: 2026-11-30
categories: [Dev, Server]
tags: [Server, C++, Thread, Queue, Lock Free, CAS, Reference Counting]
---

# 서버 Day 20 - 더미 노드와 참조 횟수로 구현하는 락프리 큐

스택은 원소를 넣고 꺼낼 때 모두 맨 위를 바꾼다. 큐는 뒤에 넣고 앞에서 꺼내므로 삽입 위치와 제거 위치를 따로 관리한다. 이 구현에서는 `_tail`이 삽입할 빈 노드를, `_head`가 다음에 꺼낼 위치를 가리킨다.

앞에서 구현한 락프리 스택처럼 노드를 읽기 전에 참조를 확보한다. 큐에서는 **한 노드가 먼저 `_tail`의 대상이 되고, 이후 `_head`의 대상이 된다.** 따라서 두 포인터가 각자의 참조를 언제 내려놓는지도 추적해야 한다.

## 실행 코드에서 큐를 사용하는 방식

`ConcurrentQueue.h`에 큐가 정의되어 있고, `GameServer.cpp`의 생산자와 소비자가 이 큐를 사용한다. 생산자 하나가 `0~99` 사이의 값을 `LockFreeQueue<int32>`에 넣고 1밀리초씩 쉰다. 소비자 둘은 같은 큐에서 `TryPop()`을 반복 호출하고 값이 들어 있는 포인터를 받으면 출력한다.

```cpp
auto data = q.TryPop();

if (data != nullptr)
{
    std::cout << *data << "\n";
}
```

큐는 먼저 넣은 원소를 먼저 꺼내는 FIFO 구조다. 다만 두 소비자가 꺼낸 뒤 각자 출력하므로, **꺼낸 순서와 화면에 찍히는 순서는 달라질 수 있다.** 처음 FIFO 동작을 확인할 때는 소비자 하나로 `10`, `20`을 넣고 같은 순서로 꺼내 보는 편이 읽기 쉽다.

## 더미 노드는 큐의 맨 뒤에 있는 빈칸이다

큐를 생성하면 데이터가 없는 더미 노드 하나를 만들고, `_head`와 `_tail`을 모두 그 노드에 둔다. 값을 넣을 때는 **현재 더미 노드를 채우고, 그 뒤에 새 더미 노드를 붙인다.**

```text
초기      _head, _tail → A[빈칸]

10 삽입   _head → A[10] → B[빈칸] ← _tail

20 삽입   _head → A[10] → B[20] → C[빈칸] ← _tail

10 제거           _head → B[20] → C[빈칸] ← _tail

20 제거                   _head, _tail → C[빈칸]
```

마지막 값을 꺼내도 뒤의 더미 노드는 남는다. 그래서 다음 값을 넣을 때도 기존 더미를 채우는 같은 절차를 사용할 수 있다.

| 필드 | 역할 |
|---|---|
| `_head` | 다음에 꺼낼 위치. 큐가 비어 있으면 맨 뒤 더미를 가리킴 |
| `_tail` | 현재 삽입 위치를 가리키며, 삽입을 마치면 새 더미로 이동 |
| `Node::data` | 저장된 값의 주소. 생산자들은 CAS로 이 자리를 선점함 |
| `Node::next` | 다음 노드 주소와 외부 참조 횟수를 담은 연결 |

## Push()는 기존 빈칸을 채운 뒤 tail을 옮긴다

`Push()`는 넣을 값과 새 더미를 준비한 뒤 `IncreaseExternalCount(_tail, oldTail)`로 현재 뒤쪽 노드의 참조를 확보한다. 그 후 다음 코드를 실행한다.

```cpp
T* oldData = nullptr;

if (oldTail.ptr->data.compare_exchange_strong(oldData, newData.get()))
{
    oldTail.ptr->next = dummy;
    oldTail = _tail.exchange(dummy);
    FreeExternalCount(oldTail);
    newData.release();
    break;
}

oldTail.ptr->ReleaseRef();
```

`data`에 주소를 넣는 CAS는 빈칸을 채우는 생산자를 정한다. 성공하면 그 노드의 `next`를 새 더미로 연결하고, `_tail.exchange(dummy)`로 뒤쪽 포인터를 이동한다. 실패한 생산자는 그 시도에서 확보했던 참조를 `ReleaseRef()`로 반납한 뒤 다시 시도한다.

각 단계가 바꾸는 값은 다음과 같다.

| 시점 | 노드 A | 공유 _tail | 소비자가 A를 꺼낼 수 있는가? |
|---|---|---|---|
| 큐가 처음 비어 있음 | `data = nullptr` | A | 아직 꺼낼 값이 없음 |
| 생산자가 데이터 CAS에 성공 | `data = 10의 주소` | A | 빈 큐에서 시작했다면 `_head`와 `_tail`이 여전히 같음 |
| 생산자가 `A->next`를 기록 | `next = B` | A | 소비자는 여전히 두 포인터가 같은 상태로 판단할 수 있음 |
| 생산자가 `_tail`을 이동 | `A[10] → B[빈칸]` | B | A는 `_tail` 앞에 있으므로 제거를 시도할 수 있음 |

이 코드에서 **데이터 주소를 넣는 CAS와 소비자가 값을 꺼낼 수 있게 되는 시점은 서로 다르다.** 빈 큐에서 시작했다면 생산자가 `next`를 연결하고 `_tail`을 뒤로 옮긴 뒤에야 소비자가 A를 꺼낼 수 있다. 기본 메모리 순서인 `seq_cst` 아래에서 이 이동을 관찰한 소비자는 생산자가 앞서 기록한 `next`를 읽을 수 있다. [C++ 원자 연산의 메모리 순서](https://eel.is/c++draft/atomics.order)

`oldTail = _tail.exchange(dummy)`는 새 더미를 가리키도록 포인터를 바꾸면서 **교체하기 직전의 주소와 카운터**를 가져온다. 그동안 다른 생산자가 기존 `_tail`의 참조를 더 확보했을 수 있으므로, 정산에는 처음 읽었던 카운터 대신 `exchange()`가 돌려준 카운터를 사용한다.

## head와 tail은 같은 방식으로 참조를 확보한다

`IncreaseExternalCount()`에는 `_head` 또는 `_tail`을 전달한다. 큐 전체의 참조를 세는 대신, 이번 연산이 사용할 포인터의 횟수를 CAS로 올린다.

```cpp
static void IncreaseExternalCount(std::atomic<CountedNodePtr>& counter, CountedNodePtr& oldCounter)
{
    while (true)
    {
        CountedNodePtr newCounter = oldCounter;
        ++newCounter.externalCount;

        if (counter.compare_exchange_strong(oldCounter, newCounter))
        {
            oldCounter.externalCount = newCounter.externalCount;
            return;
        }
    }
}
```

CAS가 실패하면 `oldCounter`가 비교할 때 읽은 값으로 바뀌므로, 다음 반복에서 새 주소와 횟수를 기준으로 다시 계산한다. CAS에 성공하면 해당 노드가 그 참조를 반납할 때까지 유지된다. 소비자는 여기에 더해 생산자가 `next`를 연결하고 `tail`을 옮겼는지 확인한 뒤 `next`를 읽는다.

## TryPop()은 head를 다음 노드로 옮긴다

소비자는 `IncreaseExternalCount(_head, oldHead)`로 앞쪽 노드를 읽는 데 필요한 참조를 확보한다. 그 노드가 아직 `_tail`과 같으면 참조를 반납하고 빈 결과를 반환한다.

```cpp
Node* ptr = oldHead.ptr;

if (ptr == _tail.load().ptr)
{
    ptr->ReleaseRef();
    return std::shared_ptr<T>();
}

if (_head.compare_exchange_strong(oldHead, ptr->next))
{
    T* result = ptr->data.load();
    FreeExternalCount(oldHead);
    return std::shared_ptr<T>(result);
}

ptr->ReleaseRef();
```

기대값인 `oldHead`가 그대로일 때만 `_head`를 다음 노드로 옮긴다. 실패하면 CAS가 `oldHead`를 갱신하므로 다음 반복에서 새 상태를 확인한다. 이번에 확보한 참조는 **CAS 전에 주소를 따로 저장해 둔 `ptr`에** 반납한다.

| 시점 | 소비자 1 | 소비자 2 |
|---|---|---|
| 처음 | A를 대상으로 참조 확보 | A를 대상으로 참조 확보 |
| 예시 실행 순서 | 2번 소비자가 참조를 얻는 동안 잠시 멈춤 | 최신 카운터를 가진 상태로 CAS에 성공해 A 제거 |
| 재개 | 기존 기대값으로 CAS에 실패하고 A의 참조를 반납 | A에서 꺼낸 값을 결과로 반환 |
| 다음 시도 | 갱신된 `head`를 기준으로 재시도 | 다음 호출에서 새 `head` 확인 |

주소가 같아도 외부 카운터가 바뀌면 CAS가 실패할 수 있다. 코드가 비교하는 값이 **주소와 카운터의 묶음**이기 때문이다.

### data를 읽은 뒤 왜 nullptr로 되돌리지 않을까?

`data`는 값의 주소이면서, 생산자가 그 노드를 이미 채웠음을 나타내는 표시다. 예전 `_tail`에 대한 참조를 가진 생산자가 뒤늦게 그 노드의 `data`를 검사할 수 있다. 소비자가 값을 꺼낸 후 포인터를 `nullptr`로 되돌리면, 그 생산자가 **이미 큐를 떠난 노드를 빈 삽입 위치로 보고** 데이터 CAS에 성공할 수 있다.

그래서 이 구현은 제거 CAS에 성공한 소비자만 `data.load()`를 실행하고, 그 주소를 `shared_ptr<T>`에 담아 반환한다. `Push()`의 `unique_ptr<T>`는 공개 전까지 새 값을 관리하고 성공 경로에서 `release()`로 소유권을 내려놓는다. `Node::data`는 원자 포인터이므로 노드를 지워도 포인터가 가리키던 `T`까지 자동으로 삭제하지 않는다. 반환한 `shared_ptr<T>`가 그 값의 수명을 관리한다.

## 큐의 노드에 카운터가 세 종류 있는 이유

| 카운터 | 저장 위치 | 의미 |
|---|---|---|
| `externalCount` | `CountedNodePtr` | 해당 포인터의 기본 참조와 그 포인터를 통해 확보한 참조를 기록 |
| `externalCountRemaining` | `NodeCounter` | 이 노드에 대해 `_head` 쪽과 `_tail` 쪽에서 마쳐야 할 정산 횟수. 초깃값은 2 |
| `internalCount` | `NodeCounter` | 포인터에서 넘겨받은 참조와 작업 스레드가 반납한 참조를 정산 |

`externalCountRemaining`의 초깃값 `2`는 **`_tail`이 이 노드를 떠날 때 한 번, `_head`가 떠날 때 한 번**을 뜻한다. 소비자 수와 무관하게 새 노드에는 두 번의 정산이 남아 있다. 각 스레드의 참조 확보는 `externalCount`에 기록된다.

예를 들어 다른 접근이 없는 상태에서 처음 더미 A에 값 `10`을 넣고 한 번 꺼내면 다음과 같다.

| 시점 | A에 남은 외부 포인터 정산 | A의 내부 카운터 |
|---|---|---|
| A 생성 | 2 | 0 |
| 생산자가 `tail`을 B로 옮기고 정산 | 1 | 0 |
| 소비자가 `head`를 B로 옮기고 정산 | 0 | 0. A 삭제 가능 |

이 예에서 각 작업은 자기 참조만 확보했다. 따라서 해당 포인터의 `externalCount`는 기본 참조 1과 자기 참조 1을 합친 2이고, 내부 카운터로 넘길 몫은 `2 - 2 = 0`이다.

### externalCount에서 빼는 2와 남은 정산 횟수 2의 차이

```cpp
const int32 countIncrease = oldNodePtr.externalCount - 2;

NodeCounter oldCounter = ptr->count.load();

while (true)
{
    NodeCounter newCounter = oldCounter;
    newCounter.externalCountRemaining--;
    newCounter.internalCount += countIncrease;

    if (ptr->count.compare_exchange_strong(oldCounter, newCounter))
    {
        if (newCounter.internalCount == 0 && newCounter.externalCountRemaining == 0)
        {
            delete ptr;
        }

        break;
    }
}
```

`externalCount - 2`에서 빼는 것은 **이전 포인터가 들고 있던 기본 참조 하나**와 **포인터를 옮긴 스레드 자신의 참조 하나**다. 예를 들어 다른 스레드도 같은 `head`의 참조를 얻어서 `externalCount`가 3이라면, 나머지 1만 내부 카운터로 넘긴다. `externalCountRemaining`은 이 정산을 `_head`와 `_tail` 중 한쪽에서 끝낼 때마다 1씩 감소한다.

다른 스레드가 포인터의 정산보다 먼저 참조를 반납할 수도 있다. 앞선 스택에서는 이를 잠시 음수로 나타냈다. 여기서는 `internalCount`가 **부호 없는 30비트 필드**라, 0에서 1을 빼면 저장값은 최댓값으로 돌아간다. 이 필드에 나중에 1이 더해지면 다시 0이 된다. 반납과 이전 내역을 맞추는 카운터라서, 중간의 큰 숫자를 실제 소비자 수로 읽으면 안 된다.

### 두 카운터를 한 번의 CAS로 갱신한다

`FreeExternalCount()`는 외부 포인터의 정산 횟수를 내리고 내부 참조를 더하는 일을 하나의 `NodeCounter` CAS로 처리한다. `ReleaseRef()`도 같은 객체를 CAS로 갱신한다. 그래서 갱신에 성공한 스레드는 **두 필드가 함께 반영된 상태에서** 삭제 여부를 확인한다.

삭제 조건은 `internalCount == 0 && externalCountRemaining == 0`이다. 아직 `_head` 또는 `_tail` 쪽의 정산이 남아 있거나, 다른 스레드가 잡은 참조가 남아 있다면 노드를 유지한다.

## 원본을 읽을 때 확인할 점

- **원자 포인터 초기화.** 원본의 `atomic<T*> data;`에는 초기값이 적혀 있지 않다. C++20의 기본 생성 규칙에서는 포인터가 널로 초기화되지만, 이전 표준 모드까지 고려한다면 `std::atomic<T*> data{nullptr};`처럼 빈 상태를 명시해야 한다. 삽입의 첫 CAS는 이 포인터가 `nullptr`이라고 기대한다. [WG21 원자 객체 초기화 제안 P0883R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0883r2)
- **삽입 진행.** 데이터를 채운 생산자가 `_tail`을 이동하기 전에 멈추면, 다른 생산자는 그 노드의 `data`가 이미 채워져 있어 CAS에 실패한다. 이 구현에는 다른 생산자가 진행 중인 연결 작업을 대신 마쳐 주는 코드가 없다. `std::atomic<CountedNodePtr>`의 락프리 여부도 구현에 따라 달라지므로, 클래스 이름만으로 전체 연산의 진행을 보장할 수는 없다. [C++ 원자 연산의 락프리 조건](https://eel.is/c++draft/atomics.lockfree)
- **장시간 실행과 종료.** 빈 큐를 반복 확인해도 `IncreaseExternalCount()`는 실행된다. 반납은 내부 카운터에 기록하므로 같은 노드에서 외부 횟수가 장시간 누적될 수 있다. 원본에는 큐가 소멸할 때 남은 노드와 마지막 더미를 정리하는 동작도 없다.

별도 종료형 테스트에서 원본 헤더를 MSVC의 C++20 모드로 빌드했다. `10`과 `20`이 삽입 순서대로 나오고, 빈 큐에서 빈 포인터가 돌아오며, 반환한 값을 큐가 비워진 뒤에도 읽을 수 있었다. 생산자 하나와 소비자 둘로는 서로 다른 값 1만 개를 중복이나 누락 없이 처리했다. 이 결과는 해당 실행에서의 동작을 확인한 것이다.

이 큐에서는 **생산자가 빈 노드를 채우고 뒤에 새 빈칸을 붙이며, 소비자는 앞쪽 노드를 제거한다.** 제거한 노드의 메모리는 `head`와 `tail` 양쪽의 정산과 작업 스레드의 참조 반납이 모두 끝났을 때 돌려준다.
