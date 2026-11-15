---
layout: post
title: '[Server Day 16] 잠금으로 보호하는 큐와 스택'
date: 2026-11-06
categories: [Dev, Server]
tags: [Server, C++, Thread, Queue, Stack, Mutex, Condition Variable]
---

# 서버 Day 16 - 잠금으로 보호하는 큐와 스택

여러 스레드가 하나의 큐나 스택을 함께 사용한다면 데이터를 넣고 꺼내는 과정을 동기화해야 한다. 사용하는 곳마다 잠금 코드를 작성할 수도 있지만, 한 곳에서 규칙을 빠뜨리면 문제가 생긴다.

자료구조 안에 뮤텍스와 조건 변수를 넣으면 **자료구조 자체가 안전한 연산을 제공하도록** 만들 수 있다.

이번에는 잠금으로 보호하는 `LockQueue<T>`와 `LockStack<T>`를 살펴본다.

## 큐와 스택의 차이

| 자료구조 | 꺼내는 순서 | 사용하는 함수 |
|---|---|---|
| 큐 | 먼저 넣은 데이터를 먼저 꺼냄, FIFO | front(), pop() |
| 스택 | 나중에 넣은 데이터를 먼저 꺼냄, LIFO | top(), pop() |

두 자료구조는 꺼내는 순서가 다르지만, 공유 데이터를 보호하는 방식은 같다.

## 데이터와 잠금 규칙을 하나의 클래스에 묶기

`LockQueue`는 다음 멤버를 가진다.

```cpp
std::queue<T> _queue;
std::mutex _mutex;
std::condition_variable _condVar;
```

| 멤버 | 역할 |
|---|---|
| _queue | 실제 데이터 저장 |
| _mutex | 데이터 접근 보호 |
| _condVar | 데이터가 들어올 때까지 대기 |

외부에서는 내부 큐에 직접 접근하지 않고 다음 함수를 사용한다.

```cpp
q.Push(value);
q.TryPop(data);
q.WaitPop(data);
```

잠금 규칙을 클래스 안으로 모으면, 사용하는 쪽은 원소를 넣고 꺼내는 작업에 집중할 수 있다.

## Push(): 잠금을 얻고 원소 추가하기

```cpp
void Push(T value)
{
    std::lock_guard<std::mutex> lock(_mutex);

    _queue.push(std::move(value));
    _condVar.notify_one();
}
```

실행 흐름은 다음과 같다.

```text
잠금 획득
→ 원소 추가
→ 대기 중인 소비자 하나에 통지
→ 함수 종료 시 잠금 해제
```

이 구현은 잠금을 가진 상태에서 통지한다. 올바른 사용이지만, 깨어난 소비자는 생산자가 잠금을 해제할 때까지 기다릴 수 있다. 필요하면 원소를 추가한 뒤 잠금 범위를 끝내고 통지하는 형태로 구성할 수도 있다.

### std::move()의 역할

`std::move(value)`는 전달받은 값을 내부 큐로 옮길 수 있도록 한다. `int`에서는 복사와 큰 차이가 없지만, 문자열처럼 데이터를 가진 객체에서는 불필요한 복사를 줄일 수 있다.

다만 `Push(T value)`는 인자를 값으로 받으므로, 호출자가 일반 변수를 전달하면 매개변수를 만드는 단계에서 복사가 발생할 수 있다.

`std::move()`가 스레드 안전성을 제공하는 것은 아니다. 이 코드에서 안전성을 담당하는 것은 뮤텍스다.

## TryPop(): 데이터가 없으면 false 반환하기

```cpp
bool TryPop(T& value)
{
    std::lock_guard<std::mutex> lock(_mutex);

    if (_queue.empty())
    {
        return false;
    }

    value = std::move(_queue.front());
    _queue.pop();

    return true;
}
```

| 반환값 | 의미 |
|---|---|
| true | 데이터를 꺼내 value에 저장함 |
| false | 큐가 비어 있어 꺼내지 못함 |

`value`는 참조 매개변수이므로, 함수가 성공하면 호출한 쪽의 변수에 결과를 저장한다.

### 확인과 꺼내기를 같은 잠금으로 보호해야 한다

다음 세 작업을 하나의 잠금 구간으로 묶는 것이 중요하다.

```text
empty 확인 → front 접근 → pop
```

각 단계를 따로 보호하면 소비자 두 개 사이에서 다음 상황이 생길 수 있다.

```text
소비자 A: 데이터가 있음을 확인
소비자 B: 마지막 데이터를 꺼냄
소비자 A: 비어 있는 큐의 front에 접근
```

각 함수에 잠금을 따로 거는 것만으로는 부족하다. **하나의 작업으로 완료해야 하는 범위 전체를 보호해야 한다.**

그래서 비어 있는지 확인하는 함수와 꺼내는 함수를 따로 호출하게 하기보다, 두 과정을 합친 `TryPop()`을 제공하는 구성이 유용하다.

### TryPop도 잠금을 기다릴 수 있다

`TryPop()`은 데이터가 들어오기를 기다리지 않는다는 의미다. 내부에서 일반 뮤텍스를 잠그므로, 다른 스레드가 잠금을 보유하고 있다면 잠금 획득은 기다릴 수 있다.

완전히 대기 없는 함수라는 뜻은 아니다.

## WaitPop(): 데이터가 들어올 때까지 대기하기

```cpp
void WaitPop(T& value)
{
    std::unique_lock<std::mutex> lock(_mutex);

    _condVar.wait(lock, [this] { return _queue.empty() == false; });

    value = std::move(_queue.front());
    _queue.pop();
}
```

큐가 비어 있으면 조건 변수에서 기다린다.

```text
잠금 획득
→ 큐 상태 확인
→ 비어 있으면 잠금을 놓고 대기
→ 통지 등을 받아 깨어남
→ 잠금 재획득
→ 조건 재확인
→ 데이터 꺼내기
```

조건식이 있는 `wait()`를 사용하므로 가짜 기상이 발생하거나 다른 소비자가 먼저 원소를 가져가도 조건을 다시 확인한다. 큐가 여전히 비어 있으면 다시 기다린다.

`[this]`는 람다 안에서 현재 객체의 `_queue`에 접근하기 위한 것이다. 큐를 복사해서 검사하는 것이 아니다.

| 함수 | 큐가 비어 있을 때 |
|---|---|
| TryPop() | false 반환 |
| WaitPop() | 데이터가 들어올 때까지 대기 |

## LockQueue 전체 구현

다음은 필요한 표준 헤더를 직접 포함한 학습용 구현이다.

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>
#include <utility>

template <typename T>
class LockQueue
{
public:
    LockQueue() = default;

    LockQueue(const LockQueue&) = delete;
    LockQueue& operator=(const LockQueue&) = delete;

    void Push(T value)
    {
        std::lock_guard<std::mutex> lock(_mutex);

        _queue.push(std::move(value));
        _condVar.notify_one();
    }

    bool TryPop(T& value)
    {
        std::lock_guard<std::mutex> lock(_mutex);

        if (_queue.empty())
        {
            return false;
        }

        value = std::move(_queue.front());
        _queue.pop();

        return true;
    }

    void WaitPop(T& value)
    {
        std::unique_lock<std::mutex> lock(_mutex);

        _condVar.wait(lock, [this] { return _queue.empty() == false; });

        value = std::move(_queue.front());
        _queue.pop();
    }

private:
    std::queue<T> _queue;
    std::mutex _mutex;
    std::condition_variable _condVar;
};
```

실제 종료 처리나 임의의 타입에서 발생하는 예외의 복구까지 갖춘 완성품은 아니다. 먼저 각 연산의 보호 범위와 대기 흐름에 집중하면 좋다.

## 생산자 하나와 소비자 둘로 사용하기

```text
생산자 하나 → 공유 큐 → 소비자 둘
```

생산자는 값을 하나 넣고 잠시 쉰다. 다음 부분 코드는 전역에 `LockQueue<int> q;`가 선언되어 있다고 가정한다.

```cpp
void Push()
{
    while (true)
    {
        int value = std::rand() % 100;
        q.Push(value);

        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}
```

소비자는 `TryPop()`이 성공했을 때 결과를 출력한다.

```cpp
void Pop()
{
    while (true)
    {
        int data = 0;

        if (q.TryPop(data))
        {
            std::cout << data << "\n";
        }
    }
}
```

스레드 구성은 다음과 같다. 위 예제를 사용할 때는 `<cstdlib>`, `<chrono>`, `<thread>`, `<iostream>` 헤더도 필요하다.

```cpp
std::thread t1(Push);
std::thread t2(Pop);
std::thread t3(Pop);

t1.join();
t2.join();
t3.join();
```

두 소비자가 함께 접근해도 꺼내기 전체가 같은 뮤텍스로 보호되므로, 같은 원소를 중복으로 꺼내지 않는다.

다만 큐에서 꺼내는 순서와 화면에 출력되는 순서는 다를 수 있다. 먼저 꺼낸 소비자가 출력 전에 멈추고, 다음 소비자가 먼저 출력할 수도 있기 때문이다. 출력 조각이 섞이는 문제도 큐의 잠금과는 별개다.

### 반복 확인 대신 WaitPop 사용하기

`TryPop()`을 계속 호출하면 큐가 비어 있어도 반복문이 돌아 CPU를 사용한다. 큐 접근은 안전해졌지만 바쁜 대기는 남아 있는 것이다.

기다리는 동안 다른 작업이 없다면 다음처럼 사용할 수 있다.

```cpp
void Pop()
{
    while (true)
    {
        int data = 0;
        q.WaitPop(data);

        std::cout << data << "\n";
    }
}
```

데이터가 없으면 대기하고, 들어오면 깨어나 처리한다. `TryPop()`만 사용하는 소비자는 조건 변수에서 기다리지 않으므로 `Push()`의 통지를 직접 사용하지 않는다.

## 복사를 금지하는 이유

```cpp
LockQueue(const LockQueue&) = delete;
LockQueue& operator=(const LockQueue&) = delete;
```

이는 복사 생성과 복사 대입을 금지한다.

동시성 자료구조를 복사하려면 원본을 다른 스레드가 수정하는 동안 어떻게 읽을지, 데이터를 복사한 뒤 잠금은 새로 만들지, 기존 대기자와 복사본의 관계는 무엇인지 등을 정해야 한다.

이 클래스는 그런 복사 동작을 제공하지 않고, 하나의 자료구조와 그 동기화 상태를 유지하도록 제한한다.

`mutex`와 `condition_variable` 자체도 복사할 수 없다. 이 멤버 구성에서는 기본 복사도 불가능하지만, `= delete`를 명시하면 사용 규칙이 더 분명해진다.

복사 가능한 동시성 자료구조를 만드는 것이 원천적으로 불가능한 것은 아니다. 별도의 복사 정책과 구현이 필요하다.

## LockStack은 꺼내는 위치가 다르다

스택도 같은 방식으로 `Push()`, `TryPop()`, `WaitPop()`을 제공할 수 있다.

내부 컨테이너를 `std::stack<T>`로 두고, 큐의 `front()` 대신 `top()`을 사용한다. `<stack>` 헤더가 필요하다.

```cpp
bool TryPop(T& value)
{
    std::lock_guard<std::mutex> lock(_mutex);

    if (_stack.empty())
    {
        return false;
    }

    value = std::move(_stack.top());
    _stack.pop();

    return true;
}
```

`WaitPop()`도 조건을 `_stack.empty() == false`로 바꾸고, 잠금을 얻은 상태에서 `top()`과 `pop()`을 수행한다. 나머지 동기화 원리는 같다.

## 실제 사용을 위해 고려할 점

### 종료 규칙

위 사용 예제는 무한 반복이며 `WaitPop()`에도 종료 조건이 없다. 대기 중인 소비자가 있는데 큐 객체를 파괴해서는 안 된다.

실제 서버에서는 큐를 닫는 상태를 두고, 종료 시 대기자를 모두 깨운 뒤 작업 스레드를 정리하는 규칙이 필요하다.

### 잠금 경합

하나의 뮤텍스로 모든 추가·제거를 보호하므로 접근이 많아지면 잠금 경합이 생길 수 있다. 동시에 호출해도 안전하게 동작하도록 만든 구조지만, 락프리 자료구조는 아니다.

### 타입별 예외 처리

일반적인 `T`의 이동·대입은 예외를 던질 수 있다. 예를 들어 꺼낼 값을 대입하다가 예외가 발생하면 내부 원소가 일부 변경된 상태일 수 있다.

`lock_guard`가 잠금을 해제해도 데이터 상태 복구까지 자동으로 해결하는 것은 아니다. 저장할 타입과 필요한 예외 보장 수준을 함께 고려해야 한다.

### 헤더 의존성

재사용할 자료구조 헤더는 필요한 표준 헤더를 직접 포함하는 것이 좋다. 다른 파일이 먼저 포함되어 있어야만 컴파일되는 구조를 피하면 독립적으로 사용하기 쉽다.

이번 구현의 핵심은 **자료구조를 잠그는 코드를 매번 작성하는 대신, 자료구조 자체가 안전한 연산을 제공하도록 만드는 것**이다. 특히 비어 있는지 확인하고 원소를 꺼내는 전체 과정을 하나의 연산으로 묶어야 한다.
