# KrossSync

**Roblox 서버의 영구 데이터와 실시간 상태를 하나의 Luau API로 동기화합니다.**

![Luau](https://img.shields.io/badge/language-Luau-00A2FF)
![release](https://img.shields.io/badge/release-v0.0.1--alpha-orange)
![license](https://img.shields.io/badge/license-MIT-blue)

[튜토리얼](Tutorial) · [API](API) · [문제 해결](Troubleshooting) · [GitHub 저장소](https://github.com/NoName-wks/KrossSync)

다음 버전 작업 내용은 [v0.0.2-alpha 미리보기](Preview-v0.0.2-alpha)에서 볼 수 있습니다.

KrossSync는 Roblox의 **DataStore**에 보존할 데이터와 **MemoryStore**에서 빠르게 공유할 임시 상태를 하나의 래퍼로 관리하는 서버 전용 모듈입니다. MemoryStore에 값이 있으면 먼저 사용하고, 없으면 DataStore에서 복구한 뒤 공유 상태를 다시 구성합니다.

> [!CAUTION]
> 현재 공개 버전은 [`v0.0.1-alpha`](https://github.com/NoName-wks/KrossSync/releases/tag/v0.0.1-alpha)입니다. 삭제 API와 동기화 안정성이 개선됐지만 아직 alpha이므로, 운영 데이터와 분리된 테스트 Experience에서 먼저 검증하세요.

## KrossSync가 해결하는 것

- 영구 `data`와 임시 `memory`를 명확히 분리합니다.
- 같은 키를 사용하는 서버의 `game.JobId`를 `onlineServers`로 추적합니다.
- MemoryStore가 비어 있으면 DataStore 값과 템플릿으로 래퍼를 복원합니다.
- 일반 저장은 MemoryStore를 우선 갱신하고, 필요한 시점에 DataStore에도 반영합니다.
- 마지막 서버가 `UnSync`할 때 최신 영구 데이터를 최종 저장합니다.
- `Remove`가 공유 tombstone을 먼저 기록해 오래된 서버가 삭제된 값을 되살리는 상황을 줄입니다.
- 저장소 오류에는 지수 백오프를 적용하고 상태와 신호를 제공합니다.

> [!IMPORTANT]
> `onlineServers`는 사용 서버 목록이며 배타적 세션 락이 아닙니다. MemoryStore 갱신은 `UpdateAsync`로 서버 목록을 병합하지만, table 기반 `SaveData`는 `SetAsync`를 사용하므로 여러 서버의 영구 데이터 동시 쓰기는 여전히 마지막 쓰기가 앞선 값을 덮을 수 있습니다.

## v0.0.1의 주요 변경

- `Remove`, `RemoveData`, `RemoveMemory`가 추가됐습니다.
- `Remove`는 MemoryStore tombstone을 먼저 기록한 뒤 DataStore 값을 삭제합니다.
- MemoryStore 저장과 서버 등록이 `UpdateAsync` 기반으로 동작합니다.
- MemoryStore 저장은 성공했지만 DataStore 저장만 실패한 경우 최신 값을 백그라운드에서 다시 저장합니다.
- 오래된 자동 폴링 작업이 `UnSync` 또는 `Remove` 이후 키를 복원하지 않도록 보강됐습니다.
- 기본 `MaxRetryTime`이 `5`회로 변경됐습니다. `nil`을 지정하면 무한 재시도합니다.

## 어떻게 동작하나요?

```mermaid
flowchart LR
    Game[Roblox 서버 코드] <--> KS[KrossSync]
    KS <--> Cache[(로컬 LastData)]
    KS <--> Memory[(MemoryStore<br/>전체 래퍼)]
    KS <--> Data[(DataStore<br/>data 필드)]
    Memory <--> Other[다른 KrossSync 서버]
```

- `Get`: MemoryStore → DataStore → 템플릿 순서로 값을 찾습니다.
- `Save`: 보통 MemoryStore를 갱신하고, `dataCreateTime`에서 60초 이상 지난 시점의 호출은 DataStore도 갱신합니다.
- `UnSync`: 현재 서버를 목록에서 제거하고, 마지막 서버로 판단되면 최신 `data`의 DataStore 저장을 시도합니다.
- `Remove`: MemoryStore에 삭제 tombstone을 기록한 뒤 DataStore 삭제를 시도하고, 실패하면 tombstone이 유효한 동안 백그라운드 정리를 계속합니다.

60초는 자동 저장 타이머가 아닙니다. 시간이 지난 뒤 `Save()`가 실제로 호출되어야 DataStore 저장 분기가 실행됩니다. 전체 흐름과 래퍼 구조는 [튜토리얼](Tutorial#데이터-수명-주기)에서 확인하세요.

## 어떤 프로젝트에 맞나요?

KrossSync는 별도의 테스트 Experience에서 DataStore와 MemoryStore를 결합한 캐시 흐름을 실험하거나, 단일 쓰기 주체가 분명한 비핵심 상태를 동기화할 때 살펴볼 수 있습니다.

현재 alpha는 다음 용도에 맞지 않습니다.

- 거래·경제처럼 중복이나 마지막 쓰기 손실이 치명적인 데이터
- 한 서버만 키를 소유해야 하는 배타적 세션 잠금
- DataStore와 MemoryStore 사이의 원자적 일관성
- 외부 도구와 활성 게임 서버가 같은 키를 동시에 수정하는 운영

설치부터 안전한 예제까지 이어서 보려면 [튜토리얼](Tutorial)로 이동하세요.

## 문서 둘러보기

| 문서 | 내용 |
| --- | --- |
| [튜토리얼](Tutorial) | 설치, Signal+ 연결, Studio 설정, 플레이어 수명 주기 |
| [API](API) | 서비스 상태, 필드, 신호, 읽기·저장·삭제 메서드 |
| [문제 해결](Troubleshooting) | 접근 오류, 무한 재시도, 템플릿 충돌, 부분 로드 진단 |

## 사용 전에 알아둘 점

- KrossSync는 `LocalScript`가 아닌 **서버 Script**에서 사용해야 합니다.
- 영구 삭제에는 저수준 `RemoveData`나 `RemoveMemory`가 아니라 tombstone을 사용하는 `Remove`를 우선 사용하세요.
- `force=true`는 서비스 상태와 Critical 검사를 일부 우회하지만 같은 키의 읽기·쓰기 잠금은 우회하지 않습니다. 일반 게임 코드에서는 사용하지 마세요.
- `Get` 없이 `Save`부터 호출하면 기대한 영구 저장이 이루어지지 않을 수 있습니다.
- 같은 `StoreName`을 다시 열 때는 최초의 템플릿 **table 객체**를 그대로 재사용해야 합니다.

소스: [English](https://github.com/NoName-wks/KrossSync/blob/main/source/KrossSync.lua) · [한국어](https://github.com/NoName-wks/KrossSync/blob/main/source/Korean/KrossSync_KR.lua) · [MIT License](https://github.com/NoName-wks/KrossSync/blob/main/LICENSE)
