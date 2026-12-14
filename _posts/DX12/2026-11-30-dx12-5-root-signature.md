---
layout: post
title: '[DX12 05] Root Signature와 Descriptor Table로 상수 버퍼 연결하기'
date: 2026-11-30
categories: [Dev, DX12]
tags: [DX12, C++, RootSignature, DescriptorTable, DescriptorHeap, ConstantBuffer]
---

이전 프로젝트에서는 상수 버퍼에 이동량과 색상 변경 값을 넣고, 셰이더가 그 값을 읽도록 연결했다. 이번에도 같은 삼각형을 두 번 그리지만, **상수 버퍼를 셰이더에 연결하는 방식**을 바꾼다.

이전에는 버퍼 주소를 하나씩 지정했다. 이번에는 버퍼를 설명하는 정보인 CBV를 모아서 연결한다. 이 묶음을 읽는 규칙을 Root Signature에 정의하고, Descriptor Table로 사용한다.

분석 대상은 `5_RootSignature` 예제다. 먼저 데이터와 연결 정보를 구분하고, 실제 그리기까지 따라가 본다.

## 1. Root Signature는 무엇일까?

셰이더에는 상수 버퍼를 읽는 자리가 선언되어 있다.

```hlsl
cbuffer TEST_B0 : register(b0)
{
  float4 offset0;
};

cbuffer TEST_B1 : register(b1)
{
  float4 offset1;
};
```

`b0`, `b1`은 상수 버퍼를 연결하는 논리적인 자리다. 이것만 선언한다고 C++에서 만든 버퍼가 자동으로 연결되지는 않는다.

**Root Signature는 셰이더가 사용할 리소스를 어떤 방식으로 연결할지 정하는 규칙**이다.

이번에는 다음 규칙을 만든다.

```text
Root Parameter 0번은 Descriptor Table이다.
이 테이블에는 b0부터 b4까지 사용할 CBV 다섯 개가 들어간다.
```

Root Signature가 실제 이동량을 저장하거나 버퍼 데이터를 복사하는 것은 아니다. 실제 데이터와 테이블은 별도로 준비하고, 그릴 때 연결한다.

## 2. 이전 프로젝트에서 달라진 점

Root Signature 자체는 이전 프로젝트에도 있었다. 이번에는 그 안의 연결 규칙을 바꾼다.

| 항목 | 이전 프로젝트 | 이번 프로젝트 |
|---|---|---|
| Root Parameter 구성 | Root CBV 두 개 | Descriptor Table 한 개 |
| 연결하는 값 | 상수 버퍼의 GPU 주소 | 테이블 시작 위치의 GPU 핸들 |
| 연결 함수 | `SetGraphicsRootConstantBufferView()` | `SetGraphicsRootDescriptorTable()` |
| CBV 저장용 Heap | 별도로 만들지 않음 | CPU 작업용 Heap과 셰이더에서 사용할 Heap 준비 |
| 셰이더의 `b0`, `b1` | 위치와 색상 변경에 사용 | 동일 |

```text
이전 방식
  Root Parameter 0 → 상수 버퍼 A의 주소 → b0
  Root Parameter 1 → 상수 버퍼 B의 주소 → b1

이번 방식
  Root Parameter 0 → 테이블 시작 위치
                       ├─ CBV A → 상수 버퍼 A → b0
                       └─ CBV B → 상수 버퍼 B → b1
```

테이블 방식은 리소스를 여러 개 묶어 연결하는 구조를 만들 수 있다. 이전 방식이 잘못된 것은 아니며, 리소스와 사용 목적에 따라 연결 방식을 선택할 수 있다.

## 3. 버퍼, CBV, Heap, Table 구분하기

이름이 비슷하지만 역할은 다르다.

| 용어 | 쉽게 설명한 역할 |
|---|---|
| Constant Buffer | 이동량 같은 실제 데이터를 담는 공간 |
| CBV | 상수 버퍼의 주소와 크기 등을 설명하는 정보 |
| Descriptor Heap | CBV 같은 디스크립터를 저장하는 공간 |
| Descriptor Table | Heap 안에서 셰이더에 연결할 디스크립터 범위 |

이번 예제를 한 줄로 연결하면 다음과 같다.

```text
테이블의 CBV → 실제 상수 버퍼 → 이동량과 색상 변경 값
```

**CBV를 복사하는 것과 이동량 데이터를 복사하는 것은 다른 작업**이다. 이번 코드에서는 두 작업을 모두 수행하므로 구분해야 한다.

Descriptor Table도 실제 데이터를 저장하는 별도 버퍼가 아니다. Heap 안의 디스크립터들을 Root Signature의 규칙에 맞춰 읽도록 연결하는 방식이다.

## 4. 이번에 추가하거나 변경한 코드

| 파일 | 주요 역할 |
|---|---|
| `RootSignature.cpp` | Root CBV 두 개를 Descriptor Table 한 개로 변경 |
| `ConstantBuffer.cpp` | 각 데이터 영역의 CBV 생성, `PushData()`에서 CPU 핸들 반환 |
| `TableDescriptorHeap.h / .cpp` | 그리기별 CBV 묶음 구성과 테이블 연결 |
| `Mesh.cpp` | CBV를 테이블에 복사하고 그리기 명령 기록 |
| `CommandQueue.cpp` | 프레임 시작 시 사용할 Descriptor Heap 설정 |
| `EnginePch.h` | `b0`부터 `b4`까지 구분하는 열거형 추가 |

`Client/Game.cpp`와 HLSL 코드는 이전 프로젝트와 같다. 위치와 색상을 계산하는 방법은 유지하고, C++에서 데이터를 연결하는 구조를 바꾼 것이다.

## 5. Root Signature에 테이블 규칙 만들기

`RootSignature::Init()`은 먼저 CBV 범위를 정의한다.

```cpp
CD3DX12_DESCRIPTOR_RANGE ranges[] =
{
  CD3DX12_DESCRIPTOR_RANGE(D3D12_DESCRIPTOR_RANGE_TYPE_CBV, CBV_REGISTER_COUNT, 0)
};
```

이번 코드에서 `CBV_REGISTER_COUNT`는 5다.

| 설정 | 의미 |
|---|---|
| `D3D12_DESCRIPTOR_RANGE_TYPE_CBV` | CBV를 사용하는 범위 |
| `CBV_REGISTER_COUNT` | 디스크립터 다섯 개 |
| 마지막 인수 `0` | 셰이더의 b0부터 시작 |

따라서 이 범위는 `b0~b4`에 대응한다.

그다음 Root Parameter 하나를 Descriptor Table로 설정한다.

```cpp
CD3DX12_ROOT_PARAMETER param[1];
param[0].InitAsDescriptorTable(_countof(ranges), ranges);
```

**Root Parameter는 한 개이고, 그 테이블 안에 CBV 자리 다섯 개가 있다.** Root Parameter 개수와 테이블 안의 디스크립터 개수는 다르다.

현재 HLSL에서 실제로 읽는 것은 `b0`, `b1`뿐이다. 테이블에 다섯 자리를 준비했다고 다섯 버퍼를 모두 사용하는 것은 아니다.

## 6. ConstantBuffer에서 데이터와 CBV 준비하기

`ConstantBuffer::Init()`에는 `CreateView()`가 추가되었다.

```cpp
CreateBuffer();
CreateView();
```

`CreateBuffer()`는 이전처럼 실제 상수 데이터를 저장할 버퍼를 만든다. `CreateView()`는 그 버퍼의 각 데이터 영역을 설명하는 CBV를 만든다.

```text
실제 버퍼
  영역 0: 시작 주소 + 0
  영역 1: 시작 주소 + 256
  영역 2: 시작 주소 + 512
  ...

CBV 저장용 Heap
  CBV 0 → 영역 0의 주소와 크기
  CBV 1 → 영역 1의 주소와 크기
  CBV 2 → 영역 2의 주소와 크기
  ...
```

각 CBV는 `CreateConstantBufferView()`로 생성한다. CBV가 설명하는 주소와 크기는 상수 버퍼 정렬 조건에 맞춰 준비한다.

이 Heap의 플래그는 `D3D12_DESCRIPTOR_HEAP_FLAG_NONE`이다. 셰이더가 테이블로 직접 읽을 Heap이 아니라, **나중에 복사할 원본 CBV를 저장하는 Heap**으로 사용한다.

### PushData()의 반환값도 달라졌다

이전에는 `PushData()` 안에서 Root CBV를 직접 설정했다. 이번에는 데이터를 복사한 후 해당 CBV의 CPU 핸들을 반환한다.

```cpp
::memcpy(&_mappedBuffer[_currentIndex * _elementSize], buffer, size);

D3D12_CPU_DESCRIPTOR_HANDLE cpuHandle = GetCpuHandle(_currentIndex);
_currentIndex++;

return cpuHandle;
```

CPU 핸들은 여기서 CBV가 저장된 위치를 가리킨다. 상수 버퍼 데이터의 주소와 같은 것은 아니다.

## 7. TableDescriptorHeap에서 그리기별 묶음 만들기

새 클래스인 `TableDescriptorHeap`은 셰이더에서 사용할 Heap을 만든다.

```cpp
desc.NumDescriptors = count * REGISTER_COUNT;
desc.Flags = D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE;
desc.Type = D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV;
```

`SHADER_VISIBLE`로 설정한 이 Heap을 명령 리스트에 연결하고, 그 안의 테이블을 셰이더에서 사용한다.

이번에는 그리기 한 번에 사용할 디스크립터 다섯 개를 하나의 그룹으로 관리한다.

```text
그룹 0: [b0][b1][b2][b3][b4] → 첫 번째 그리기
그룹 1: [b0][b1][b2][b3][b4] → 두 번째 그리기
그룹 2: [b0][b1][b2][b3][b4] → 다음 그리기
```

이 그룹 구분은 예제에서 구현한 관리 방식이다. `Init(256)`을 호출하므로 Heap에는 다섯 자리짜리 그룹 256개, 총 1,280개의 디스크립터 공간을 준비한다.

### SetCBV(): CBV를 복사하기

```cpp
GEngine->GetTableDescHeap()->SetCBV(handle, CBV_REGISTER::b0);
```

이 호출은 원본 CPU 핸들이 가리키는 CBV를 현재 그룹의 b0 자리에 복사한다. 내부적으로 `CopyDescriptors()`를 사용한다.

```text
원본 CBV 저장용 Heap
  CBV A ──────────────→ 현재 그룹의 b0 자리
  CBV B ──────────────→ 현재 그룹의 b1 자리
```

**여기서는 이동량 데이터를 다시 복사하지 않는다.** 버퍼를 설명하는 디스크립터를 복사한다. `CopyDescriptors()`는 CPU에서 수행하는 작업이며, GPU 명령 리스트에 복사 명령을 기록하는 함수가 아니다. [Microsoft의 디스크립터 복사 설명](https://learn.microsoft.com/en-us/windows/win32/direct3d12/copying-descriptors)

### CommitTable(): 이번에 사용할 그룹 연결하기

`CommitTable()`은 현재 그룹의 시작 GPU 핸들을 계산해서 연결한다.

```cpp
CMD_LIST->SetGraphicsRootDescriptorTable(0, handle);
_currentGroupIndex++;
```

첫 번째 인수 `0`은 Root Parameter 인덱스다. 여기서 b0 하나만 설정하는 것이 아니라, **현재 그룹 전체를 읽을 테이블 시작 위치**를 지정한다.

다음 그리기에는 다음 그룹을 사용한다. 이 함수 자체가 그리기 명령을 제출하거나 GPU 완료를 기다리는 것은 아니다.

## 8. Mesh::Render() 따라가기

정점 버퍼와 삼각형을 구성하는 방식은 이전과 같다. 상수 버퍼를 연결하는 부분이 다음 순서로 바뀌었다.

```text
위치 계산용 데이터를 상수 버퍼에 복사
  → 반환받은 CBV를 현재 그룹의 b0에 복사

색상 계산용 데이터를 상수 버퍼에 복사
  → 반환받은 CBV를 현재 그룹의 b1에 복사

현재 그룹을 Descriptor Table로 연결
  → DrawInstanced 기록
```

실제 코드의 핵심은 다음과 같다.

```cpp
{
  D3D12_CPU_DESCRIPTOR_HANDLE handle = GEngine->GetCB()->PushData(0, &_transform, sizeof(_transform));
  GEngine->GetTableDescHeap()->SetCBV(handle, CBV_REGISTER::b0);
}

{
  D3D12_CPU_DESCRIPTOR_HANDLE handle = GEngine->GetCB()->PushData(0, &_transform, sizeof(_transform));
  GEngine->GetTableDescHeap()->SetCBV(handle, CBV_REGISTER::b1);
}

GEngine->GetTableDescHeap()->CommitTable();
CMD_LIST->DrawInstanced(_vertexCount, 1, 0, 0);
```

이번 `PushData()`는 첫 번째 인수인 `rootParamIndex`를 내부에서 사용하지 않는다. 두 호출에 모두 0을 전달해도 b0만 연결되는 것이 아니다. 실제 테이블의 목적지는 `SetCBV()`에 전달하는 `CBV_REGISTER`로 선택한다.

## 9. 두 삼각형의 데이터가 섞이지 않는 이유

`Game::Update()`는 같은 Mesh를 서로 다른 값으로 두 번 그린다.

| 그리기 | 상수 버퍼 데이터 영역 | 사용하는 테이블 그룹 |
|---|---|---|
| 첫 번째 | 영역 0과 1 | 그룹 0의 b0, b1 |
| 두 번째 | 영역 2와 3 | 그룹 1의 b0, b1 |

```text
그룹 0의 b0 → 영역 0 → 첫 번째 위치 변경 값
그룹 0의 b1 → 영역 1 → 첫 번째 색상 변경 값

그룹 1의 b0 → 영역 2 → 두 번째 위치 변경 값
그룹 1의 b1 → 영역 3 → 두 번째 색상 변경 값
```

CPU가 명령을 기록하는 동안 GPU가 아직 해당 데이터를 읽지 않았을 수 있다. 따라서 **실제 데이터 영역뿐 아니라, 테이블의 디스크립터 자리도 그리기마다 따로 유지한다.**

같은 테이블 자리를 계속 덮어쓰면 이전 그리기가 나중에 바뀐 디스크립터를 읽을 수 있다. 테이블 시작 위치를 명령에 설정하는 것과 테이블 내용 전체를 복사해 보관하는 것은 다르다.

## 10. 프레임 시작과 끝에서 하는 일

`CommandQueue::RenderBegin()`에서 Root Signature와 사용할 Heap을 설정한다.

```cpp
_cmdList->SetGraphicsRootSignature(ROOT_SIGNATURE.Get());
GEngine->GetCB()->Clear();
GEngine->GetTableDescHeap()->Clear();

ID3D12DescriptorHeap* descHeap = GEngine->GetTableDescHeap()->GetDescriptorHeap().Get();
_cmdList->SetDescriptorHeaps(1, &descHeap);
```

각 설정의 역할은 다르다.

| 호출 | 역할 |
|---|---|
| `SetGraphicsRootSignature()` | 리소스 연결 규칙 선택 |
| `SetDescriptorHeaps()` | 테이블이 들어 있는 Heap 선택 |
| `SetGraphicsRootDescriptorTable()` | 그 Heap 안에서 이번 그리기에 쓸 시작 위치 선택 |

두 `Clear()`는 메모리 내용을 지우는 함수가 아니다. 상수 버퍼의 데이터 인덱스와 테이블의 그룹 인덱스를 각각 0으로 돌린다.

현재 코드는 프레임 끝에서 Fence로 GPU 완료를 기다린다. 따라서 다음 프레임에 같은 데이터 영역과 디스크립터 그룹을 다시 사용할 수 있다.

전체 흐름은 다음과 같다.

```text
Root Signature와 Descriptor Heap 설정
  → 사용할 데이터 영역과 그룹 인덱스 초기화
  → PSO 설정
  → 상수 데이터 복사
  → 현재 그룹에 CBV 복사
  → Descriptor Table 시작 위치 설정
  → 삼각형 그리기 명령 기록
  → 다음 삼각형은 새 데이터 영역과 새 그룹 사용
  → 명령 제출과 Present
  → GPU 완료 대기
```

## 예제에서 확인할 점

이 글은 소스 비교를 기준으로 작성했으며 빌드와 실행은 확인하지 않았다. 현재 코드에서는 다음 부분도 확인할 필요가 있다.

- `ConstantBuffer::PushData()`의 범위 검사는 `_elementSize` 대신 영역 개수인 `_elementCount`와 비교해야 한다. 두 값이 현재 모두 256이라 차이가 드러나지 않는다.
- `TableDescriptorHeap`에는 그룹 개수 초과를 검사하는 코드가 없다. 실제 확장 시 데이터 영역 개수와 그룹 개수를 함께 관리해야 한다.
- 상수 버퍼 영역은 256개이고 그리기마다 두 영역을 사용한다. 현재 사용 방식에서는 한 프레임에 128번 그리면 상수 버퍼 공간을 모두 사용한다. 테이블 그룹 256개가 있다고 256번을 모두 그릴 수 있는 것은 아니다.

이번 단계에서 가장 먼저 구분할 것은 **실제 값은 상수 버퍼에 있고, CBV는 그 버퍼를 설명하며, Descriptor Table은 CBV들을 묶어 셰이더에 연결한다**는 관계다.

## 참고 자료

- [Microsoft Learn — Descriptor Table 개요](https://learn.microsoft.com/en-us/windows/win32/direct3d12/descriptor-tables-overview)
- [Microsoft Learn — Root Signature 사용](https://learn.microsoft.com/en-us/windows/win32/direct3d12/using-a-root-signature)
- [Microsoft Learn — 디스크립터 복사](https://learn.microsoft.com/en-us/windows/win32/direct3d12/copying-descriptors)
