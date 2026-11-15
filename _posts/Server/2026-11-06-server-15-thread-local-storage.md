---
layout: post
title: '[Server Day 15] TLS로 스레드별 데이터 관리하기'
date: 2026-11-06
categories: [Dev, Server]
tags: [Server, C++, Thread, TLS, Thread Local Storage]
---

# 서버 Day 15 - TLS로 스레드별 데이터 관리하기

여러 스레드가 같은 데이터를 수정한다면 뮤텍스나 원자 연산 등으로 접근을 조정해야 한다. 하지만 모든 데이터를 공유해야 하는 것은 아니다.

스레드 번호나 임시 버퍼처럼 각 스레드가 따로 사용해도 되는 데이터는 **TLS(Thread Local Storage)**로 나눌 수 있다.

## TLS는 스레드별 저장 공간이다

C++에서는 `thread_local`로 스레드마다 따로 존재하는 변수를 선언한다.

```cpp
thread_local int LThreadId = 0;
```

선언은 하나지만 각 스레드는 서로 다른 `LThreadId` 객체를 사용한다.

```text
스레드 1 → 자신의 LThreadId
스레드 2 → 자신의 LThreadId
스레드 3 → 자신의 LThreadId
```

일반 전역 변수라면 여러 스레드가 같은 객체에 접근한다. 반면 `thread_local` 변수 이름은 현재 스레드에 해당하는 객체를 가리킨다. [C++ 스레드 저장 기간 규칙](https://eel.is/c++draft/basic.stc.thread)

각 스레드가 자기 TLS 객체만 사용한다면, 그 객체 때문에 다른 스레드와 잠금을 경쟁할 필요가 없다.

## 스레드별 번호를 저장하는 예제

다음은 스레드 10개에 각각 번호를 전달하고, 자신의 TLS 변수에 저장하는 코드다. 별도의 프로젝트 타입 없이 실행할 수 있도록 `int`와 표준 헤더를 사용한다.

```cpp
#include <chrono>
#include <iostream>
#include <thread>
#include <vector>

thread_local int LThreadId = 0;

void ThreadMain(int threadId)
{
    LThreadId = threadId;

    while (true)
    {
        std::cout << "Hi i am Thread " << LThreadId << "\n";

        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
}

int main()
{
    std::vector<std::thread> threads;

    for (int i = 0; i < 10; i++)
    {
        int threadId = i + 1;
        threads.push_back(std::thread(ThreadMain, threadId));
    }

    for (std::thread& t : threads)
    {
        t.join();
    }
}
```

각 스레드가 대입하는 대상은 서로 다르다.

```text
스레드 1: 자신의 LThreadId에 1 저장
스레드 2: 자신의 LThreadId에 2 저장
...
스레드 10: 자신의 LThreadId에 10 저장
```

다른 스레드가 자신의 번호를 덮어쓰지 않으므로 `LThreadId`를 읽고 쓰는 데 잠금이 필요하지 않다.

여기서 저장하는 번호는 프로그램이 직접 부여한 번호다. 운영체제나 `std::thread::id`가 자동으로 부여한 값과는 다르다.

또한 메인 스레드에서 `LThreadId`를 읽으면 작업 스레드의 값이 아니라 메인 스레드 자신의 값을 읽는다. 메인에서는 값을 변경하지 않았으므로 `0`이다.

### 출력과 종료는 별개의 문제다

`LThreadId`는 스레드별로 분리되지만 `std::cout`은 함께 사용한다. 따라서 출력 순서가 일정하지 않고, 여러 출력 조각이 섞일 수 있다. TLS가 출력 한 문장 전체를 보호해 주는 것은 아니다.

위 예제는 무한 반복으로 동작을 관찰하기 위한 코드다. 작업 함수가 끝나지 않으므로 정상 흐름에서는 `join()`도 반환하지 않는다. 실제 프로그램에는 별도의 종료 조건이 필요하다.

## 일반 지역 변수와 무엇이 다를까?

`ThreadMain()`의 매개변수 `threadId`도 호출마다 따로 존재한다. 단순히 그 함수 안에서 번호를 출력한다면 매개변수를 그대로 사용해도 충분하다.

TLS의 장점은 여러 함수에서 같은 스레드의 상태를 사용할 때 드러난다.

```cpp
thread_local int LThreadId = 0;

void PrintThreadId()
{
    std::cout << LThreadId << "\n";
}

void ThreadMain(int threadId)
{
    LThreadId = threadId;
    PrintThreadId();
}
```

`PrintThreadId()`에 번호를 인자로 전달하지 않아도 현재 스레드의 번호를 읽을 수 있다.

| 구분 | 객체와 수명 |
|---|---|
| 일반 전역 변수 | 여러 스레드가 같은 객체 사용 |
| 일반 자동 지역 변수 | 함수 호출·블록마다 따로 존재하고, 블록을 벗어나면 소멸 |
| thread_local 변수 | 스레드마다 별도 객체를 사용하며, 함수 호출을 넘어 상태 유지 가능 |

### 함수 안에서도 상태를 유지할 수 있다

```cpp
void CountCalls()
{
    thread_local int count = 0;

    count++;
    std::cout << count << "\n";
}
```

같은 스레드가 `CountCalls()`를 두 번 호출하면 자신의 `count`가 `1`, `2`로 증가한다. 다른 스레드가 처음 호출하면 그 스레드의 `count`는 `1`이 된다.

일반 자동 지역 변수와 달리, 함수가 반환할 때마다 해당 객체가 사라지고 다시 만들어지는 것이 아니다.

## 스택·공유 데이터와의 관계

같은 프로세스의 메모리를 개념적으로 나누면 다음과 같다.

```text
같은 프로세스
├─ 공유해서 사용할 수 있는 힙·일반 전역/정적 데이터
├─ 스레드 A: 스택 A + TLS A
├─ 스레드 B: 스택 B + TLS B
└─ 스레드 C: 스택 C + TLS C
```

이 그림은 데이터의 사용 관계를 설명하는 것이다. 모든 TLS 데이터가 스택 옆의 특정 물리적 영역에 놓인다는 의미는 아니다. 예를 들어 TLS에 둔 컨테이너가 동적으로 확보한 원소 저장 공간은 힙에 있을 수 있다.

TLS는 접근을 차단하는 보안 장치도 아니다. 주소나 참조를 다른 스레드에 전달하면 다른 스레드가 그 객체에 간접 접근할 수 있다. 이 경우 동기화와 객체 수명을 다시 관리해야 한다.

## 어떤 상황에서 유용할까?

### 스레드별 로그 정보

여러 함수에서 현재 작업 스레드의 번호를 로그에 넣을 때 사용할 수 있다. 매번 함수 인자로 번호를 전달하는 수고를 줄일 수 있다.

### 스레드별 임시 버퍼

데이터 변환이나 패킷 조립에 쓰는 임시 공간을 스레드마다 따로 두고 재사용할 수 있다.

하나의 버퍼를 공유하며 잠그는 대신, 각 스레드가 자신의 버퍼를 사용하도록 구성하는 것이다. 버퍼를 매번 새로 준비하는 비용을 줄일 여지도 있다.

### 스레드별 큐나 캐시

```cpp
thread_local std::queue<int> q;
```

이 선언은 공유 큐 하나가 아니라 스레드별 큐를 만든다. `<queue>` 헤더가 필요하다.

```text
스레드 A가 q.push(10) → A의 큐에 추가
스레드 B가 q.empty()  → B의 큐 확인
```

A가 데이터를 넣어도 B의 큐에는 들어가지 않는다. 자기 스레드의 임시 작업을 모으거나, 나중에 공유 작업 목록으로 한꺼번에 전달하는 용도로 응용할 수 있다.

다만 스레드 사이에서 작업을 전달하려는 공유 큐를 그대로 대체하는 것은 아니다. 공유 목록으로 옮기는 단계에는 별도의 동기화가 필요할 수 있다.

## 포인터를 나눠도 대상 객체까지 나뉘지는 않는다

다음처럼 포인터를 TLS에 둘 수도 있다.

```cpp
thread_local Player* currentPlayer = nullptr;
```

각 스레드는 자기 포인터 변수를 갖지만, 그 포인터들이 같은 `Player` 객체를 가리킬 수 있다.

```text
스레드 A의 포인터 ─┐
                  ├→ 같은 Player 객체
스레드 B의 포인터 ─┘
```

포인터가 따로 있다고 대상 객체까지 복제되는 것은 아니다. 대상 객체를 동시에 수정한다면 여전히 동기화가 필요하다.

## 비용과 수명도 고려해야 한다

### 메모리 사용량

큰 버퍼나 큐를 TLS에 두면 스레드 수만큼 메모리 사용량이 늘어날 수 있다. 공유를 줄이는 대신 데이터를 여러 벌 유지하는 비용이 생긴다.

### 객체 정리 시점

정상적인 스레드 종료 시 초기화된 TLS 객체도 정리된다. 큐처럼 소멸자가 있는 객체는 소멸자가 실행된다.

다른 스레드에 TLS 객체의 주소를 전달했다면, 소유 스레드가 종료된 뒤에도 그 주소를 사용하는 일이 없도록 해야 한다.

### 스레드별 상태와 요청별 상태의 차이

스레드 풀에서는 같은 스레드가 여러 요청을 처리한다. TLS 값은 요청 하나가 끝났다고 자동으로 초기화되지 않는다.

예를 들어 이전 요청의 사용자 정보를 TLS에 남겨 두면 다음 요청이 잘못된 정보를 사용할 수 있다. 요청별 상태를 저장한다면 시작과 종료 시 초기화·정리 규칙을 명확히 해야 한다.

TLS는 스레드를 따라가는 저장 공간이며, 작업이나 요청을 자동으로 따라가는 저장 공간은 아니다.

## __declspec(thread)와 thread_local

```cpp
__declspec(thread) int value;
```

`__declspec(thread)`는 Microsoft의 스레드별 저장 공간 지정 방식이다. [Microsoft TLS 설명](https://learn.microsoft.com/en-us/cpp/cpp/thread?view=msvc-170)

```cpp
thread_local int value = 0;
```

`thread_local`은 C++11부터 제공되는 표준 키워드다. 일반적인 C++ 코드에서는 이 표준 표현을 사용할 수 있다.

TLS를 활용할 때는 데이터가 정말 공유되어야 하는지부터 생각하는 것이 좋다. **공유해야 하는 데이터는 동기화하고, 스레드마다 따로 가져도 되는 데이터는 TLS로 나눌 수 있다.**
