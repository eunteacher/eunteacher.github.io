---
layout: post
title: '[Server Day 19] 락프리 스택 3부: 참조 횟수로 노드 수명 관리하기'
date: 2026-11-16
categories: [Dev, Server]
tags: [Server, C++, Thread, Stack, Lock Free, Reference Counting]
---

# 서버 Day 19 - 락프리 스택 3부: 참조 횟수로 노드 수명 관리하기

스택에서 빠진 노드라도 다른 스레드가 읽고 있다면 삭제하면 안 된다. 앞선 구현에서는 진행 중인 `Pop`을 모두 세고, 당장 지울 수 없는 노드를 별도 목록에 넣었다.

이번에는 **각 스레드가 읽으려는 노드에 대해 참조를 먼저 확보하고, 스택에서 분리한 뒤 마지막 참조까지 정리되면 메모리를 돌려주는 방식**을 살펴본다. 어떤 노드를 꺼낼지는 여전히 CAS로 결정한다. 달라지는 것은 그 노드를 언제 삭제하는지다.

## 실제 실행 흐름: 스택에서 값을 꺼내 포인터로 돌려준다

생산자 하나가 값을 넣고 1밀리초씩 쉬는 동안, 소비자 둘이 같은 스택에 `TryPop()`을 반복 호출한다. 이전 구현은 출력 매개변수에 값을 채우고 성공 여부를 반환했다. 이번 구현은 값이 있으면 `std::shared_ptr<T>`를, 스택이 비었으면 빈 포인터를 반환한다.

```cpp
auto data = s.TryPop();

if (data != nullptr)
{
    std::cout << *data << "\n";
}
```

노드 자체를 `shared_ptr<Node>`로 관리하는 방법도 있지만, 여기서 실행되는 코드는 **노드의 수명은 내·외부 카운터로 관리하고, 꺼낸 값의 수명은 `shared_ptr<T>`에 맡긴다.**

## 주소를 읽는 것만으로는 노드를 보호할 수 없다

다음 두 동작을 따로 한다고 생각해 보자.

```text
1. head에서 노드 주소를 읽는다.
2. 그 노드의 참조 횟수를 올린다.
```

두 동작 사이에 다른 스레드가 노드를 꺼내 삭제할 수 있다. 그러면 참조 횟수를 올리기 위해 노드에 접근하는 것 자체가 이미 늦다.

그래서 `head`에 **노드 주소와 외부 참조 횟수**를 함께 넣는다.

```cpp
struct CountedNodePtr
{
    int externalCount = 0;
    Node* ptr = nullptr;
};

std::atomic<CountedNodePtr> _head{};
```

이 구조에서는 노드 자체를 먼저 건드리지 않고, `head`에 대해 CAS로 외부 참조 횟수를 올릴 수 있다.

### 두 카운터는 무엇을 세는가?

| 필드 | 저장 위치 | 역할 |
|---|---|---|
| `externalCount` | 포인터와 함께 저장 | 연결 자체의 기본 참조와 해당 연결을 통해 잡은 참조를 기록 |
| `internalCount` | 노드 안에 저장 | 참조 반납과, 노드를 제거했을 때 넘겨받는 외부 참조를 정산 |

내부 카운터는 그 순간의 사용자 수를 그대로 표시하는 숫자가 아니다. 예를 들어 외부 횟수를 줄이는 대신 내부 카운터에 반납부터 기록할 수 있다. 두 숫자를 쓰는 이유는 **참조를 얻을 때는 아직 안전하지 않을 수 있는 노드를 건드리지 않고, 이미 가진 참조를 반납할 때는 노드 안의 카운터를 쓸 수 있기 때문**이다.

`Node::next`도 단순한 주소가 아니라 `CountedNodePtr`다. 새 원소를 넣을 때 예전 `head`의 주소만 기억하면 그 연결이 이미 기록한 횟수를 잃는다. 주소와 횟수를 함께 `next`에 보관하면, 나중에 그 링크가 다시 `head`가 될 때 두 값을 함께 넘길 수 있다.

예를 들어 `_head`가 `{3, A}`일 때 새 노드 `X`를 넣으면, `_head`는 `{1, X}`가 되고 `X->next`는 `{3, A}`를 보관한다. `X`를 꺼내면 `{3, A}`가 다시 `_head`로 올라온다. 주소와 함께 횟수도 돌아오는 것이다.

## 1. 노드를 읽기 전에 사용권을 얻는다

`IncreaseHeadCount()`는 현재 `head`의 주소와 횟수가 예상했던 값과 일치하면, 주소는 그대로 두고 횟수만 1 늘린다. 실패하면 새로 읽은 `head`를 기준으로 다시 시도한다.

```text
head 읽기 → CAS로 해당 head의 외부 참조 +1 → 노드 읽기
```

즉, 예전에 읽은 주소를 바로 따라가지 않는다. 그 주소가 들어 있는 `head`를 기준으로 참조를 확보하는 데 성공한 다음에 `ptr->next`를 읽는다.

예를 들어 두 스레드가 `head = { 횟수 1, 주소 A }`를 읽었다고 하자. 한쪽이 먼저 `{ 횟수 2, 주소 A }`로 바꾸면, 다른 쪽의 CAS는 주소가 같아도 실패한다. 실패한 쪽은 갱신된 값부터 다시 비교해 `{ 횟수 3, 주소 A }`를 만든다. 두 스레드가 동시에 접근해도 횟수 증가가 덮어쓰이지 않는다.

참조 획득의 CAS와 노드 제거의 CAS는 목적이 다르다. **첫 번째 CAS는 노드를 안전하게 읽을 몫을 확보하고, 두 번째 CAS는 스택에서 그 노드를 뺀다.**

| 실행 위치 | 성공했을 때 바뀌는 값 | 성공한 뒤 할 수 있는 일 |
|---|---|---|
| `IncreaseHeadCount()` | 같은 노드의 외부 카운터만 1 증가 | 확보한 참조로 노드의 `next` 읽기 |
| `TryPop()` | `_head`를 다음 노드의 주소와 횟수로 교체 | 값의 소유권을 가져오고 참조 정산 시작 |

## 2. CAS에 성공하면 노드를 스택에서 분리한다

참조를 잡은 뒤에는 기존과 같이 CAS로 `head`를 다음 노드로 옮긴다. 다만 다른 스레드가 같은 노드의 외부 참조 횟수만 바꿔도, 주소와 횟수의 묶음이 달라지므로 CAS에 실패할 수 있다.

| 결과 | 하는 일 |
|---|---|
| 제거 성공 | 데이터를 꺼내고, 다른 스레드가 가진 참조를 내부 카운터 쪽에서 정산 |
| 제거 실패 | 해당 노드에 잡았던 참조를 반납하고 다시 시도 |

이때 노드를 삭제하는 기준은 CAS 성공 여부만이 아니다. **이미 스택에서 빠졌는지, 아직 이 노드를 사용할 참조가 남아 있는지**를 함께 판단해야 한다.

### CAS에 실패하면 어느 노드에 참조를 돌려줄까?

`_head.compare_exchange_strong(oldHead, ptr->next)`가 실패하면 `oldHead`는 비교할 때 읽은 `head`로 바뀐다. 이제 `oldHead.ptr`가 전혀 다른 노드를 가리킬 수 있다. 그래서 이미 확보한 참조는 CAS 전에 따로 저장한 **`ptr`의 내부 카운터**에 반납한다. 갱신된 `oldHead`는 다음 시도에 사용한다.

## 3. 왜 externalCount에서 2를 뺄까?

새 노드는 `externalCount = 1`로 시작한다. 맨 위 노드를 꺼내는 스레드도 주소를 사용하기 전에 자기 참조 하나를 확보한다.

```cpp
const int countIncrease = oldHead.externalCount - 2;
```

여기서 빼는 두 개는 **head가 들고 있던 기본 참조 하나**와 **제거에 성공한 스레드 자신의 참조 하나**다. 둘은 이 제거 과정에서 끝나므로, 다른 시도가 확보한 참조만 내부 카운터에 넘긴다.

단순한 예로 `A`를 두 스레드가 보려고 한다고 하자.

| 시점 | A의 외부 참조 횟수 |
|---|---|
| 다른 참조 없이 스택의 맨 위에 있음 | 1 |
| 소비자 1이 참조를 얻음 | 2 |
| 소비자 2도 참조를 얻음 | 3 |

소비자 2가 제거에 성공하면 `3 - 2 = 1`을 내부 카운터에 더한다. 그 `1`은 소비자 1이 확보했던 참조를 정산할 몫이다. 소비자 1이 아직 반납하지 않았다면 나중에 뺄 값이고, 이미 반납했다면 내부 카운터에 기록된 `-1`과 상쇄된다.

실제로는 소비자 1의 반납이 먼저 일어날 수도 있다. 이때 내부 카운터가 잠시 음수가 되는 것은 **참조가 마이너스 개라는 뜻이 아니라, 반납부터 기록되었다는 뜻**이다. 나중에 제거를 성공한 쪽이 외부 참조를 더하면 두 기록이 합쳐진다.

코드에서 두 분기는 다음처럼 정산한다. `fetch_add()`와 `fetch_sub()`는 변경 **전** 값을 반환한다.

| 분기 | 카운터 갱신 | 갱신 후 0이 되는 조건 |
|---|---|---|
| 제거 성공 | `fetch_add(countIncrease)` | 이전 값이 `-countIncrease` |
| 제거 실패 | `fetch_sub(1)` | 이전 값이 `1` |

| 정산 순서 | 내부 카운터 변화 | 노드를 삭제하는 쪽 |
|---|---|---|
| 소비자 2가 참조를 넘긴 뒤 소비자 1이 반납 | `0 → 1 → 0` | 제거 CAS에 실패한 소비자 1 |
| 소비자 1이 먼저 반납하고 소비자 2가 참조를 넘김 | `0 → -1 → 0` | 제거 CAS에 성공한 소비자 2 |

예를 들어 첫 번째 순서에서 `fetch_sub(1) == 1`은 **빼기 전 값이 1이므로 이번 반납을 마치면 0**이라는 뜻이다. 두 번째 순서에서는 성공한 쪽이 `fetch_add(1)`을 했을 때 이전 값이 `-1`이라 정산이 끝난다. 노드를 꺼낸 스레드와 메모리를 돌려주는 스레드가 다를 수 있다.

한 스레드만 노드를 꺼내는 경우에는 `externalCount`가 `2`이고, 내부 카운터의 초깃값이 `0`이라면 넘길 몫도 `0`이다. 제거에 성공한 스레드가 곧바로 노드를 삭제할 수 있다.

## shared_ptr은 꺼낸 데이터의 수명을 담당한다

노드는 데이터를 `std::shared_ptr<T>`에 담아 두고, 제거에 성공한 쪽은 `swap()`으로 이를 결과 객체에 옮긴다.

```cpp
std::shared_ptr<T> result;
result.swap(ptr->data);
```

| 수명 관리 대상 | 사용하는 방법 |
|---|---|
| 스택에 연결되어 있거나 다른 스레드가 읽는 중인 `Node` | 주소와 내·외부 참조 카운터 |
| 스택에서 꺼낸 뒤 호출자가 사용하는 데이터 `T` | 반환한 `std::shared_ptr<T>` |

따라서 노드를 삭제한 뒤에도, 반환된 `shared_ptr`이 데이터를 소유하고 있으면 호출자는 데이터를 계속 쓸 수 있다.

노드의 수명을 `shared_ptr<Node>`로 관리하는 별도 설계도 가능하다. 여기서는 노드의 참조 횟수를 직접 관리하고, 반환 데이터에 `shared_ptr<T>`를 사용한다.

## 참조 횟수를 이용한 스택 구현

원본은 `IncreaseHeadCount()`부터 호출한 뒤 노드 주소가 `nullptr`인지 검사한다. 따라서 스택이 비어 있어도 호출할 때마다 빈 `_head`의 외부 카운터가 증가할 수 있다. 비어 있는 상태가 충분히 오래 이어지면 부호 있는 정수의 증가가 범위를 벗어날 수도 있다.

아래 C++20 학습용 코드는 **노드 주소가 null이면 증가시키지 않도록** 검사 위치를 앞당겼다. CAS 실패로 기대값이 빈 `head`로 갱신된 경우에도 같은 검사에서 멈춘다. 삽입·제거와 참조 정산의 흐름은 유지했고, 메모리 순서는 기본값인 `seq_cst`를 사용한다.

```cpp
#include <atomic>
#include <memory>

template <typename T>
class LockFreeStack
{
    struct Node;

    struct CountedNodePtr
    {
        int externalCount = 0;
        Node* ptr = nullptr;
    };

    struct Node
    {
        explicit Node(const T& value) : data(std::make_shared<T>(value))
        {
        }

        std::shared_ptr<T> data;
        std::atomic<int> internalCount{0};
        CountedNodePtr next;
    };

public:
    void Push(const T& value)
    {
        CountedNodePtr node{1, new Node(value)};
        node.ptr->next = _head.load();

        while (_head.compare_exchange_weak(node.ptr->next, node) == false)
        {
        }
    }

    std::shared_ptr<T> TryPop()
    {
        CountedNodePtr oldHead = _head.load();

        while (IncreaseHeadCount(oldHead))
        {
            Node* ptr = oldHead.ptr;

            if (_head.compare_exchange_strong(oldHead, ptr->next))
            {
                std::shared_ptr<T> result;
                result.swap(ptr->data);

                const int countIncrease = oldHead.externalCount - 2;

                if (ptr->internalCount.fetch_add(countIncrease) == -countIncrease)
                {
                    delete ptr;
                }

                return result;
            }

            if (ptr->internalCount.fetch_sub(1) == 1)
            {
                delete ptr;
            }
        }

        return {};
    }

private:
    bool IncreaseHeadCount(CountedNodePtr& oldHead)
    {
        while (oldHead.ptr != nullptr)
        {
            CountedNodePtr newHead = oldHead;
            ++newHead.externalCount;

            if (_head.compare_exchange_strong(oldHead, newHead))
            {
                oldHead.externalCount = newHead.externalCount;
                return true;
            }
        }

        return false;
    }

    std::atomic<CountedNodePtr> _head{};
};
```

### 호출하는 쪽은 어떻게 달라질까?

이전에는 `TryPop(value)`로 결과를 채우고 `bool`을 확인했다. 이번 구현에서는 반환된 포인터가 비어 있는지 확인한다.

```cpp
LockFreeStack<int> stack;
stack.Push(10);
stack.Push(20);

auto first = stack.TryPop();  // 20을 소유
auto second = stack.TryPop(); // 10을 소유
auto empty = stack.TryPop();  // 빈 shared_ptr
```

스택은 비었어도 `first`와 `second`가 가리키는 데이터는 남아 있다. 스택이 관리하는 연결과 호출자가 보관하는 데이터가 분리되었기 때문이다.

## 어떤 동작을 확인했는가?

별도의 종료 가능한 테스트에서 원본 헤더를 그대로 사용했다. 한 스레드에서 `10` 다음에 `20`을 넣으면 `20`, `10` 순서로 꺼내지고, 스택이 비워진 뒤에도 먼저 받은 포인터에 값이 남아 있었다. 생산자 하나와 소비자 둘을 실행한 테스트에서는 서로 다른 값 1만 개를 중복이나 누락 없이 꺼냈다.

이 결과는 삽입 순서, 반환값의 수명, 해당 테스트에서의 동시 처리 결과를 확인한 것이다. 모든 실행 순서에서 올바르다는 증명이나 장시간 실행의 안정성을 확인한 것은 아니다.

## 이 구현을 읽을 때 주의할 점

`std::atomic<CountedNodePtr>`는 주소와 횟수를 함께 원자적으로 다룬다. 다만 그 연산이 **내부 잠금 없이 구현되는지**는 환경에 따라 다르며, `_head.is_lock_free()`로 해당 원자 객체의 연산을 확인할 수 있다. 이 결과만으로 메모리 할당 등을 포함한 스택 전체의 진행 특성까지 보장되지는 않는다. [C++ 원자 타입의 연산 규칙](https://eel.is/c++draft/atomics.types.operations)

또한 노드를 꺼낼 때의 삭제 규칙과 스택 자체가 종료될 때의 정리 규칙은 별개다. 학습용 구현에는 스택 소멸 시 남은 노드를 정리하는 코드가 없다.

코드가 길어져도 확인할 흐름은 세 가지다. **참조를 잡은 뒤 읽고, CAS로 스택에서 빼고, 마지막 참조가 끝나면 삭제한다.** CAS는 스택의 구조를 갱신하고, 참조 횟수는 제거한 노드를 언제 삭제할지 판단한다.
