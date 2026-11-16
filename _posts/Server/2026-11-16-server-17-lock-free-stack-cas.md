---
layout: post
title: '[Server Day 17] 락프리 스택 1부: CAS로 삽입과 제거 구현하기'
date: 2026-11-16
categories: [Dev, Server]
tags: [Server, C++, Thread, Stack, Lock Free, CAS]
---

# 서버 Day 17 - 락프리 스택 1부: CAS로 삽입과 제거 구현하기

뮤텍스로 보호하는 스택에서는 한 스레드가 원소를 넣거나 꺼내는 동안, 다른 스레드는 같은 잠금을 기다린다. 연결 리스트로 만든 스택에서는 맨 위를 가리키는 포인터인 `head`를 **CAS(Compare-And-Swap)**로 갱신하는 방법도 있다.

핵심은 **다른 스레드가 맨 위 노드를 바꿨다면, 새 주소를 기준으로 다시 시도한다**는 점이다. 생산자 하나와 소비자 둘이 같은 스택을 사용하는 예제로 이 흐름을 살펴본다.

## 어떤 코드가 실행되는가?

| 파일 | 역할 |
|---|---|
| `GameServer.cpp` | 생산자 하나와 소비자 둘을 시작한다 |
| `ConcurrentStack.h` | 뮤텍스를 사용하는 `LockStack`과 CAS를 사용하는 `LockFreeStack`을 정의한다 |

실행 코드에는 `LockQueue<int32> q`도 선언되어 있지만, 작업 스레드가 사용하는 자료구조는 `LockFreeStack<int32> s`다. 생산자는 `rand() % 100`으로 만든 값을 넣고, 두 소비자는 `TryPop()`에 성공할 때마다 꺼낸 값을 출력한다.

```text
생산자: Push(value) → 공유 스택 ← TryPop(data): 소비자 1
                               ← TryPop(data): 소비자 2
```

생산자는 하나뿐이지만, 값을 넣는 도중에 소비자가 맨 위 노드를 꺼낼 수 있다. **삽입끼리만 충돌하는 것이 아니라 삽입과 제거도 같은 주소를 바꾼다.**

## 스택의 맨 위는 head가 가리킨다

각 노드는 데이터와 다음 노드의 주소인 `next`를 가진다. `head`가 `nullptr`이면 스택이 비어 있다.

```text
head → [A] → [B] → nullptr
```

스택은 마지막에 넣은 원소가 먼저 나오는 자료구조다. 새 노드를 맨 앞에 붙이고, 꺼낼 때도 맨 앞에서 꺼낸다. 여러 스레드가 같은 스택에 접근할 때는 **누가 어떤 값으로 head를 바꿀 수 있는가**가 중요하다.

| 구성 요소 | 역할 | 여러 스레드가 접근하는 방식 |
|---|---|---|
| `_head` | 현재 맨 위 노드의 주소 | 원자적으로 읽고 바꾼다 |
| `Node::next` | 바로 아래 노드의 주소 | 새 노드를 공개하기 전에 설정하고, 이 버전에서는 공개한 뒤 바꾸지 않는다 |
| `Node::data` | 노드에 담긴 값 | 초기화한 뒤 공개하며, 제거에 성공한 쪽이 결과를 읽는다 |

Day 07의 스핀락도 CAS를 썼지만, 그때 CAS로 바꾼 것은 잠금 표시였다. 이번에는 CAS 성공과 동시에 스택의 맨 위가 직접 바뀐다. 잠금을 획득한 스레드가 이후에 구조를 바꾸기를 기다릴 필요가 없다.

## 원자적 읽기와 쓰기를 따로 하면 왜 부족할까?

다음 코드에서 `_head.load()`와 `_head.store()`는 각각 원자적이다. 그러나 **주소를 읽는 것과 새 주소를 쓰는 것 사이에 다른 스레드가 끼어들 수 있다.** 아래는 문제를 설명하기 위한 코드다.

```cpp
node->next = _head.load();
_head.store(node);
```

처음 스택이 `A → B`라고 하자. 생산자가 새 노드 `X`를 준비하는 동안 소비자가 `A`를 꺼내면 다음 일이 생길 수 있다.

1. 생산자가 현재 맨 위인 `A`를 읽고 `X->next = A`로 준비한다.
2. 소비자가 `A`를 꺼내어 `_head`를 `B`로 옮긴다.
3. 생산자가 이미 준비해 둔 `X`를 `_head`에 그대로 저장한다.

그 결과 스택은 `X → B`가 아니라 `X → A → B`가 된다. **소비자가 꺼낸 A가 다시 스택에 연결된다.** 이 예제에서는 기존 노드를 해제하지 않으므로, 주소가 유효한 상태에서도 연결 자체가 잘못될 수 있음을 보여준다.

## Push(): 현재 head가 그대로일 때만 새 노드를 붙인다

`A`가 맨 위에 있고 새 노드 `X`를 넣는다고 하자. 먼저 `X`의 `next`를 `A`에 연결하고, 그다음 `head`를 `X`로 바꾼다.

```text
추가 전: head → [A] → [B]
추가 후: head → [X] → [A] → [B]
```

CAS를 쓰면 **준비할 때 봤던 head와 현재 head가 일치할 때만** 바꿀 수 있다. 원본의 `node->next = _head`는 원자 포인터에서 값을 읽는 코드다. 아래에서는 그 동작이 드러나도록 `.load()`로 표시했다.

다음은 `_head`가 `nullptr`로 초기화된 `std::atomic<Node*>` 멤버라고 가정한 부분 코드다.

```cpp
void Push(const T& value)
{
    Node* node = new Node(value);
    node->next = _head.load();

    while (_head.compare_exchange_weak(node->next, node) == false)
    {
    }
}
```

반복문 본문이 비어 있어도 매번 같은 포인터로만 비교하는 건 아니다. **CAS가 실패하면 첫 번째 인자에 비교할 때 읽은 값이 들어간다.** 여기서는 첫 번째 인자가 `node->next`이므로, 실패하면 새 노드가 현재 맨 위를 가리키도록 갱신된 상태에서 재시도한다. 새 노드는 CAS가 성공할 때까지 다른 스레드에 공개되지 않는다.

`compare_exchange_weak()`는 값이 같아도 실패할 수 있으므로, 이처럼 반복해서 시도하는 코드에서 쓸 수 있다. [C++ 비교 교환 규칙](https://eel.is/c++draft/atomics.types.operations)

### 생산자가 준비하는 사이에 소비자가 A를 꺼내면?

앞서 본 상황에서 생산자가 이번에는 CAS를 사용한다고 하자.

| 시점 | 공유 head | X의 next | 생산자의 동작 |
|---|---|---|---|
| 새 노드 준비 | A | A | 처음 읽은 주소를 `X->next`에 넣음 |
| 소비자가 A를 제거 | B | A | 아직 `X`는 스택 밖에 있음 |
| 첫 번째 CAS | B | B | A와 B가 달라 실패. CAS가 `X->next`에 B를 기록 |
| 두 번째 CAS 성공 | X | B | B가 계속 맨 위라면 `head`를 X로 변경 |

최종 연결은 `X → B`다. **같은 `node->next`가 새 노드의 연결 주소이면서 CAS에 넘기는 기대값이기 때문에** 실패할 때 두 역할이 한꺼번에 갱신된다. 새 노드를 다시 만들 필요도 없다.

## TryPop(): head를 다음 노드로 옮긴다

`A`를 꺼내려면 `head`를 `A`의 다음 노드인 `B`로 옮긴다.

```text
꺼내기 전: head → [A] → [B] → [C]
꺼낸 후:   head ──────→ [B] → [C]
```

```cpp
bool TryPop(T& value)
{
    Node* oldHead = _head.load();

    while (oldHead && _head.compare_exchange_weak(oldHead, oldHead->next) == false)
    {
    }

    if (oldHead == nullptr)
    {
        return false;
    }

    value = oldHead->data;
    return true;
}
```

두 스레드가 모두 `A`를 꺼내려 해도, 이 예제처럼 노드가 삭제되거나 재삽입되지 않는 상황에서 `head`를 `A`에서 `B`로 바꾸는 데 성공하는 쪽은 하나다. 실패한 쪽은 CAS가 갱신해 준 `oldHead`를 기준으로 다시 시도한다. 새로 확인한 `oldHead`가 `nullptr`이면 꺼낼 원소가 없는 것이다.

| CAS 결과 | 지역 변수 `oldHead` | 다음 동작 |
|---|---|---|
| 성공 | 방금 꺼낸 노드의 주소가 그대로 남음 | 그 노드의 `data`를 출력 매개변수에 복사 |
| 실패 | 비교 당시 읽은 `_head`로 갱신됨 | 새 `oldHead`의 `next`를 기준으로 재시도 |

호출부의 `s.TryPop(OUT data)`에서 실제로 데이터를 돌려받는 이유는 `TryPop()`이 `T& value`를 받기 때문이다. 반환하는 `bool`은 성공 여부를 나타낸다.

### 두 소비자가 같은 노드를 봤을 때

| 순서 | 소비자 1 | 소비자 2 | 공유 head |
|---|---|---|---|
| 1 | `oldHead = A` | `oldHead = A` | A |
| 2 | CAS 성공, A를 꺼냄 | | B |
| 3 | | A를 기대했지만 CAS 실패. `oldHead`가 B로 갱신 | B |
| 4 | | 이번에는 B의 다음인 C를 사용해 CAS 성공 | C |

소비자 2는 다시 시도할 때 **새로 얻은 `oldHead`의 `next`를 읽는다.** 처음에 계산한 `A->next`를 계속 재사용하면, 비교 대상은 B인데 새 값도 B라서 원소를 빼지 않고도 성공으로 처리할 수 있다.

반복문의 `oldHead && ...`도 중요하다. 스택이 비었으면 오른쪽을 계산하지 않아 `nullptr->next`에 접근하지 않는다. CAS 실패로 `oldHead`가 `nullptr`로 바뀐 경우도 마찬가지다.

### 어느 순간에 스택이 바뀌었다고 볼까?

`Push()`에서 노드를 만드는 동안에는 다른 스레드가 그 노드를 볼 수 없다. **CAS가 성공하는 순간** 스택이 바뀐다. `TryPop()`도 마찬가지로, 결과를 출력하는 시점이 아니라 CAS가 성공하는 시점에 원소가 스택에서 빠진다.

여러 소비자가 값을 출력하면 먼저 꺼낸 스레드가 나중에 출력할 수 있다. 따라서 출력이 섞이는 것만 보고 스택의 LIFO 규칙이 깨졌다고 판단하면 안 된다.

## Push()와 TryPop()을 하나의 클래스로 보기

아래는 두 연산을 합친 학습용 예제다. **메모리 회수를 의도적으로 생략한 형태**라, 실제 서버에 그대로 쓰면 안 된다.

```cpp
#include <atomic>

template <typename T>
class LockFreeStack
{
    struct Node
    {
        explicit Node(const T& value) : data(value)
        {
        }

        T data;
        Node* next = nullptr;
    };

public:
    void Push(const T& value)
    {
        Node* node = new Node(value);
        node->next = _head.load();

        while (_head.compare_exchange_weak(node->next, node) == false)
        {
        }
    }

    bool TryPop(T& value)
    {
        Node* oldHead = _head.load();

        while (oldHead && _head.compare_exchange_weak(oldHead, oldHead->next) == false)
        {
        }

        if (oldHead == nullptr)
        {
            return false;
        }

        value = oldHead->data;
        return true;
    }

private:
    std::atomic<Node*> _head{nullptr};
};
```

### 작은 입력으로 먼저 따라가기

```cpp
LockFreeStack<int> stack;
stack.Push(10);
stack.Push(20);

int value = 0;
stack.TryPop(value); // true, value는 20
stack.TryPop(value); // true, value는 10
stack.TryPop(value); // false, 스택이 비어 있음
```

스레드를 추가하기 전에 이 순서로 포인터를 그려 보면 `Push()`와 `TryPop()`이 바꾸는 것이 모두 맨 위 주소라는 점이 보인다. 소비자가 둘인 예제에서는 여기에 **CAS 실패 시 현재 맨 위부터 다시 판단하는 과정**이 더해진다.

### 원자 포인터로 노드의 일반 멤버를 읽을 수 있는 이유

이 코드는 메모리 순서를 생략한 기본 원자 연산인 `seq_cst`를 사용한다. 생산자는 `data`와 `next`를 준비한 뒤 CAS로 주소를 공개한다. 그 공개를 관찰한 소비자가 초기화된 내용을 읽을 수 있는 이유는 앞에서 배운 메모리 순서와 연결된다.

다만 원자 포인터가 가리키는 객체까지 원자적으로 바뀌는 것은 아니다. 위 구현은 공개한 노드의 필드를 바꾸거나 해제하지 않는다는 조건에 기대고 있다. 그 조건을 바꾸면 다른 스레드의 접근까지 다시 확인해야 한다.

## 실행 결과는 어떻게 확인할까?

프로그램의 생산자와 소비자는 모두 무한 반복한다. 생산자는 대기 시간 없이 원소를 넣고, 소비자는 비어 있어도 `TryPop()`을 다시 호출한다. 그래서 실행 화면은 흐름을 관찰하는 데는 쓸 수 있지만, 출력 순서나 속도만으로 스택의 동작을 검증하기는 어렵다. 넣는 값도 `0~99` 사이에서 반복되므로, 같은 숫자가 두 번 찍혔다고 해서 같은 노드를 두 번 꺼냈다는 뜻은 아니다.

이를 구분하기 위해 원본 헤더의 스택을 별도 테스트에서 확인했다. 한 스레드에서는 `10`과 `20`을 넣어 `20`, `10` 순서와 빈 스택에서의 `false` 반환을 확인했다. 이어 서로 다른 값 1만 개를 미리 넣고 소비자 두 개가 각각의 값을 정확히 한 번씩 꺼내는지 확인했다. 이 테스트는 기본 동작을 확인한 것이며, 메모리 회수나 성능을 검증한 것은 아니다.

## 왜 delete oldHead를 바로 실행하지 않을까?

CAS는 `head`를 누가 바꿀지 정한다. 하지만 **스택에서 빠진 노드를 다른 스레드도 더 이상 읽지 않는지**까지 알려 주지는 않는다.

```text
소비자 1: oldHead에 A의 주소를 저장하고 멈춤
소비자 2: CAS로 A를 꺼낸 뒤, 만약 A를 바로 삭제한다면?
소비자 1: 다시 실행되어 A->next를 읽으려 함
```

소비자 1은 CAS의 두 번째 인자를 계산하기 위해 **CAS를 호출하기 전에** `A->next`를 읽는다. 이 시점에 A가 이미 삭제됐다면, 나중에 CAS가 실패해도 잘못된 메모리 접근은 막지 못한다.

그래서 원본에서는 `delete oldHead`가 주석 처리되어 있다. 바로 삭제해 생기는 문제는 피하지만, `new`로 만든 노드를 회수하지 않으므로 계속 실행하면 메모리 사용량이 늘어난다.

이 예제에서 직접 확인한 것은 뮤텍스 없이 CAS로 `_head`를 갱신하는 방법이다. 경쟁 중인 한 스레드는 여러 번 재시도할 수 있고, 원자 연산과 메모리 할당까지 포함한 구현 전체의 동작은 별도로 따져야 한다. [C++ 원자 연산의 락프리 조건](https://eel.is/c++draft/atomics.lockfree)

**CAS에 성공하면 노드는 스택에서 빠진다. 메모리를 돌려줄 수 있는지는 다른 스레드가 그 노드를 여전히 읽을 수 있는지에 달려 있다.** 다음 글에서는 이 두 시점을 분리하는 방법을 살펴본다.
