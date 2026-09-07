# KrossSync

KrossSync는 Roblox 서버에서 **DataStore의 영구 데이터**와 **MemoryStore의 빠른 임시 상태**를 하나의 Luau API로 관리하는 동기화 모듈입니다.

[영문 소스](https://github.com/NoName-wks/KrossSync/blob/main/source/KrossSync.lua) · [한국어 소스](https://github.com/NoName-wks/KrossSync/blob/main/source/Korean/KrossSync_KR.lua) · [MIT License](https://github.com/NoName-wks/KrossSync/blob/main/LICENSE)

> [!CAUTION]
> 현재 GitHub `main`과 최신 태그는 `v0.0.0-alpha`입니다. 공개된 소스 자체가 **NoRemove 시험판**이며 `v0.0.1` 사용을 안내하지만, `v0.0.1` 파일이나 태그는 아직 이 저장소에 게시되지 않았습니다. 이 문서는 현재 공개된 alpha를 설명하며, 운영 환경 도입은 안정 버전 게시 후를 권장합니다.

## 주요 특징

- MemoryStore를 먼저 조회하고 값이 없으면 DataStore에서 복구
- 영구 `data`와 임시 `memory`를 분리한 템플릿
- 누락된 문자열 키를 템플릿에서 재귀적으로 보완
- 기본 15초 간격으로 다른 서버의 MemoryStore 변경 감지
- `onlineServers`에 현재 서버의 `game.JobId` 등록
- 일반 저장은 MemoryStore를 우선 갱신하고, 60초 조건이 지나면 DataStore에도 저장
- 마지막 서버가 `UnSync`할 때 최신 영구 데이터를 DataStore에 반영
- 지수 백오프 재시도와 저장소 상태·오류 신호
- 서버 종료 시 `BindToClose`에서 활성 키 자동 정리

## 동작 구조

```mermaid
flowchart LR
    Game[Roblox 서버 코드] --> KS[KrossSync]
    KS --> Cache[(로컬 LastData)]
    KS --> Memory[(MemoryStore<br/>전체 래퍼)]
    KS --> Data[(DataStore<br/>data 필드)]
    Memory --> Other[다른 게임 서버]
```

`Get`이 반환하는 래퍼의 형태는 다음과 같습니다.

```luau
type Data<MemoryTemplate, DataTemplate> = {
    lastUpdate: number,
    dataCreateTime: number,
    memory: MemoryTemplate,
    data: DataTemplate,
    onlineServers: {string},
}
```

- `data`: DataStore에 영구 저장되는 값
- `memory`: MemoryStore에서 서버 간 공유하는 임시 값
- `onlineServers`: 현재 키를 사용 중인 서버의 `JobId` 목록
- `lastUpdate`, `dataCreateTime`: 동기화와 저장 시점을 판단하는 내부 시각

DataStore에는 `data`만 저장되고, MemoryStore에는 전체 래퍼가 저장됩니다. 템플릿 보완은 문자열 키만 대상으로 하므로 배열의 숫자 인덱스는 자동으로 추가되지 않습니다.

## 설치

1. [`source/KrossSync.lua`](https://github.com/NoName-wks/KrossSync/blob/main/source/KrossSync.lua) 또는 한국어 주석 버전을 서버 전용 `ModuleScript`로 추가하고 이름을 `KrossSync`로 지정합니다.
2. [Signal+](https://github.com/AlexanderLindholt/SignalPlus)를 설치합니다.
3. Signal ModuleScript를 `ReplicatedStorage.scr.Library.Signal`에 배치하거나 KrossSync 소스의 `require` 경로를 프로젝트에 맞게 수정합니다.
4. Studio 테스트 시 **Game Settings → Security → Enable Studio Access to API Services**를 켭니다.

KrossSync는 `DataStoreService`, `MemoryStoreService`, `BindToClose`를 사용하므로 `LocalScript`가 아닌 서버에서 실행해야 합니다.

## 안전한 빠른 시작

```luau
-- 서버 Script와 KrossSync ModuleScript가 같은 부모에 있는 예시
local KrossSyncService = require(script.Parent:WaitForChild("KrossSync"))

-- 같은 StoreName으로 get을 다시 호출할 때도 이 table 참조를 재사용하세요.
local DATA_TEMPLATE = {
    coins = 0,
    inventory = { items = {} },
}

local MEMORY_TEMPLATE = {
    status = "offline",
}

local profiles = KrossSyncService.get(
    "PlayerData",       -- DataStore와 MemoryStoreHashMap 이름
    DATA_TEMPLATE,      -- 영구 데이터 템플릿
    MEMORY_TEMPLATE,    -- 임시 데이터 템플릿
    600                 -- MemoryStore TTL(초)
)

if profiles == false then
    error("PlayerData가 다른 템플릿 table로 이미 열려 있습니다.")
end

-- 공개 alpha의 기본 nil은 무한 재시도를 뜻하므로 2 이상의 값을 지정합니다.
profiles.MaxRetryTime = 5

local deadline = os.clock() + 30
while KrossSyncService.State.Total == "NotReady" and os.clock() < deadline do
    task.wait(0.25)
end

if KrossSyncService.State.Total ~= "Access" then
    error(`KrossSync storage unavailable: {KrossSyncService.State.Total}`)
end

local key = "example:12345"
local record, status = profiles:Get(key, false)

if record == false then
    error(`KrossSync Get failed: {key}`)
end

-- 일부 저장 계층만 성공한 경우 data 또는 memory가 nil일 수 있습니다.
if record.data == nil or record.memory == nil then
    profiles:UnSync(key)
    error(
        `KrossSync partial load: {key}; Data={tostring(status and status.Data)}, ` ..
        `Memory={tostring(status and status.Memory)}`
    )
end

record.data.coins += 1
record.memory.status = "online"

-- Get이 반환한 전체 래퍼를 table로 저장합니다.
if not profiles:Save(key, record, profiles.ExpirationTime, false) then
    warn(`KrossSync Save failed: {key}`)
end

-- 실제 게임에서는 PlayerRemoving 등 이 키의 사용이 끝나는 시점에 호출합니다.
if not profiles:UnSync(key) then
    warn(`KrossSync UnSync did not complete: {key}`)
end
```

### 안전 사용 원칙

- 항상 `Get`으로 키를 연 뒤 `Save`하세요. `LastData`가 없는 키의 `Save`는 DataStore까지 영구 저장하지 않습니다.
- `Save`에는 `Get`이 반환한 전체 래퍼 table을 전달하는 방식을 권장합니다.
- 공개 alpha에서 `Save(key, callback, ...)`은 60초 경계에 같은 callback이 서로 다른 입력 형태로 호출될 수 있으므로 피하세요.
- `force=true`는 상태, 치명 오류, 읽기·쓰기 잠금 검사를 우회하므로 일반 게임 코드에서는 사용하지 마세요.
- 키 사용을 마치기 전에 새 쓰기를 중단하고 `UnSync`를 호출하세요.
- 같은 `StoreName`으로 `get`을 다시 호출할 때는 내용만 같은 새 table이 아니라 최초의 템플릿 table 객체를 재사용해야 합니다.

## 핵심 API

| API | 반환값 | 설명 |
| --- | --- | --- |
| `KrossSyncService.get(StoreName, DataTemplate, MemoryTemplate, TTL?)` | 동기화 객체 또는 `false` | StoreName별 객체를 만들고 캐시합니다. TTL 기본값은 600초입니다. |
| `Get(key, force)` | 래퍼 또는 `false`, 선택 상태 | MemoryStore 우선 조회 후 DataStore 복구 또는 템플릿 생성을 수행합니다. |
| `GetData(key, force)` | 래퍼, `nil`, `false` | DataStore를 읽고 로컬·MemoryStore 상태와 결합합니다. |
| `GetMemory(key, force)` | 래퍼, `nil`, `false` | MemoryStore를 읽고 현재 서버 JobId를 등록합니다. |
| `Save(key, wrapper, expiration, force)` | `boolean` | 일반 저장 진입점입니다. MemoryStore를 우선 저장합니다. |
| `SaveData(key, wrapperOrUpdater, force)` | `boolean` | 영구 `data`를 DataStore에 저장합니다. |
| `SaveMemory(key, wrapperOrUpdater, expiration, force)` | `boolean` | 전체 래퍼를 MemoryStore에 저장합니다. |
| `UnSync(key)` | `boolean` | 현재 서버 JobId를 제거하고 마지막 서버라면 DataStore에 최종 저장합니다. |

`GetData`와 `GetMemory`에서 `nil`은 해당 계층에 키가 없음을, `false`는 실패했거나 현재 상태에서 요청이 차단되었음을 뜻합니다. 두 메서드는 MemoryStore 복구나 JobId 등록을 수행할 수 있으므로 순수 읽기 함수가 아닙니다.

`SaveData`에 table을 전달할 때는 raw 데이터가 아니라 `data` 필드를 가진 전체 래퍼여야 합니다. 함수형 입력은 기존 raw DataStore 값을 받습니다. `SaveMemory`의 함수형 입력은 전체 MemoryStore 래퍼를 받습니다.

> [!WARNING]
> 현재 공개 alpha에는 `Remove`, `RemoveData`, `RemoveMemory`가 없습니다. 키 삭제가 필요하다면 안정 버전의 삭제 보호 정책이 공개될 때까지 원시 Store/Map을 임의로 함께 수정하지 마세요.

## 상태와 신호

```luau
KrossSyncService.State = {
    Total = "NotReady",
    Data = "NotReady",
    Memory = "NotReady",
}
```

| 상태 | 의미 |
| --- | --- |
| `NotReady` | 초기 접근 확인 중 |
| `Access` | DataStore와 MemoryStore를 사용할 수 있음 |
| `NoInternet` | 시작 시 저장소 접근 확인 실패 |
| `NoAccess` | DataStore 요청 예산이 부족하다고 판단됨 |
| `Error` | 반복 오류로 치명 상태가 활성화됨 |

서비스 전역 신호:

- `OnCriticalToggle(totalCritical, criticalDetail)`
- `OnError(position, errorValue, storeName, key, input)` — `position`은 `1`이면 DataStore, `2`이면 MemoryStore

동기화 객체별 신호:

- `OnNewData(latestWrapper)` — 자동 조회에서 다른 MemoryStore 상태를 발견했을 때
- `OnGettingToggle(isGetting)`
- `OnSavingToggle(isSaving)`

현재 신호들은 변경된 `key`를 전달하지 않으므로 하나의 객체에서 여러 키를 사용할 때 callback만으로 변경 키를 식별할 수 없습니다.

## 저장과 동기화 수명 주기

```text
Get
 ├─ MemoryStore hit → JobId 등록 → 래퍼 반환
 └─ MemoryStore miss
     ├─ DataStore hit → MemoryStore 복구 → 래퍼 반환
     └─ DataStore miss → 두 템플릿으로 새 값 생성

Save
 ├─ 일반 시점 → MemoryStore 갱신
 └─ dataCreateTime 기준 60초 경과 → MemoryStore + DataStore 갱신

UnSync
 ├─ 현재 JobId 제거
 ├─ 다른 서버가 남음 → MemoryStore 유지
 └─ 마지막 서버 → 최신 data를 DataStore에 저장
```

모듈은 `BindToClose`에서도 활성 키의 `UnSync`를 최대 25초간 시도하지만, 플레이어나 세션 종료 시 명시적으로 호출하는 편이 안전합니다.

## 테스트와 문제 해결

현재 공개 저장소에는 자동 테스트가 포함되어 있지 않습니다. 운영 데이터와 분리된 테스트 Experience에서 검증하세요. Studio DataStore 접근은 운영 데이터에 영향을 줄 수 있으므로 별도의 테스트 StoreName을 권장합니다.

- **State가 `NotReady`에서 바뀌지 않음**: API Services 옵션과 서버 Output의 저장소 오류를 확인합니다.
- **Studio 403 오류**: Experience가 게시되어 있는지와 Studio API 접근 허용을 확인합니다.
- **Signal을 찾지 못함**: Signal+ 설치 위치와 `require` 경로를 확인합니다.
- **호출이 끝나지 않음**: `MaxRetryTime`이 `nil` 또는 2 미만인지 확인합니다. 공개 alpha에서는 이 값이 무한 재시도를 뜻합니다.
- **`get`이 `false`를 반환함**: 같은 StoreName을 다른 템플릿 table 객체로 이미 열었는지 확인합니다.
- **`Get`/`Save`가 `false`를 반환함**: `State`, `IsCritical`, 해당 키의 읽기·쓰기 진행 상태와 요청 예산을 확인합니다.
- **외부 DataStore 변경이 즉시 보이지 않음**: 활성 키는 MemoryStore 값을 우선 사용합니다. 외부 도구와 동시에 같은 키를 수정하지 마세요.

## 버전과 라이선스

- 현재 공개 태그: [`v0.0.0-alpha`](https://github.com/NoName-wks/KrossSync/tree/v0.0.0-alpha)
- 라이선스: [MIT License](https://github.com/NoName-wks/KrossSync/blob/main/LICENSE)
- 저작권: `Copyright (c) 2026 NoName-wks`

MIT 라이선스 고지를 유지하는 조건으로 사용, 복사, 수정, 병합, 게시, 배포, 재라이선스 및 판매할 수 있습니다. 소프트웨어는 명시적 또는 묵시적 보증 없이 제공됩니다.
