# API 레퍼런스

현재 공개된 `v0.0.0-alpha` 소스를 기준으로 합니다.

> [!NOTE]
> 메서드 이름에 `Async`가 없어도 DataStore·MemoryStore I/O와 백오프 재시도 중 yield할 수 있습니다.

**이 페이지에서**

- [반환값 규칙](#반환값-규칙)
- [Data 래퍼](#data-래퍼)
- [KrossSyncService](#krosssyncservice)
- [KrossSync 객체](#krosssync-객체)
- [읽기](#읽기)
- [저장](#저장)
- [해제](#해제)
- [신호](#신호)

## 반환값 규칙

- `nil`: 요청한 저장 계층에 키가 없습니다.
- `false`: 요청 실패, 서비스 상태, 치명 오류 또는 키별 진행 잠금 때문에 작업이 완료되지 않았습니다.
- `true`: 해당 작업이 완료되었습니다. 이후의 별도 저장소 요청 성공까지 보장하는 값은 아닙니다.

## Data 래퍼

```luau
type Data<MemoryTemplate, DataTemplate> = {
    lastUpdate: number,
    dataCreateTime: number,
    memory: MemoryTemplate,
    data: DataTemplate,
    onlineServers: { string },
}
```

DataStore에는 `data`만 저장되고 MemoryStore에는 전체 래퍼가 저장됩니다. 공개 타입 선언에는 제네릭 순서가 일관되지 않은 부분이 있으므로 실제 런타임 필드인 `memory`와 `data`의 의미를 기준으로 사용하세요.

## KrossSyncService

### `get()`

```luau
KrossSyncService.get(
    StoreName: string,
    DataTemplate: DataTemplate,
    MemoryTemplate: MemoryTemplate,
    NormalExpirationTime: number?
) -> KrossSync | false
```

같은 이름의 DataStore와 MemoryStoreHashMap을 열고 StoreName별 KrossSync 객체를 캐시합니다. `NormalExpirationTime`의 기본값은 600초입니다.

같은 StoreName으로 다시 호출하면 기존 객체를 반환하지만, 템플릿 table의 **참조**가 최초 호출과 다르면 `false`를 반환합니다.

### `KrossSyncs`

```luau
KrossSyncService.KrossSyncs: {[string]: KrossSync}
```

StoreName별로 캐시된 객체입니다. 직접 수정하지 마세요.

### `State`

```luau
KrossSyncService.State = {
    Total: "NotReady" | "NoInternet" | "NoAccess" | "Access" | "Error",
    Data: "NotReady" | "NoInternet" | "NoAccess" | "Access" | "Error",
    Memory: "NotReady" | "NoInternet" | "NoAccess" | "Access" | "Error",
}
```

| 상태 | 의미 |
| --- | --- |
| `NotReady` | 초기 저장소 접근 확인 중 |
| `Access` | 내부 요청을 허용하는 상태 |
| `NoInternet` | 시작 시 저장소 접근 확인 실패 |
| `NoAccess` | DataStore 요청 예산 부족으로 판단됨 |
| `Error` | 반복 오류로 치명 상태가 활성화됨 |

`Access`는 이후의 개별 저장소 요청 성공을 보장하지 않습니다.

### `IsCritical`

```luau
KrossSyncService.IsCritical = {
    Total: boolean,
    Data: boolean,
    Memory: boolean,
}
```

반복 저장 오류로 활성화된 치명 상태를 나타냅니다.

## KrossSync 객체

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `MaxRetryTime` | `number?` | 최대 시도 횟수. `nil` 또는 2 미만이면 무한 시도입니다. |
| `ExpirationTime` | `number` | MemoryStore TTL. 기본값은 600초입니다. |
| `LastData` | `{[string]: Data}` | 키별 로컬 래퍼 캐시입니다. |
| `IsGetting` | `{[string]: boolean}` | 키별 읽기 진행 상태입니다. |
| `IsSaving` | `{[string]: boolean}` | 키별 쓰기 진행 상태입니다. |
| `DataTemplate` | `table` | 영구 데이터 기본 템플릿입니다. |
| `MemoryTemplate` | `table` | 임시 상태 기본 템플릿입니다. |

`Store`, `Map`, `MapName`도 노출되지만 KrossSync와 동시에 원시 저장소를 수정하면 캐시와 서버 간 상태가 어긋날 수 있습니다.

## 읽기

### `Get()`

```luau
KrossSync:Get(key: string, force: boolean)
    -> Data | false, { Data: boolean, Memory: boolean }?
```

MemoryStore를 먼저 조회합니다. 값이 없으면 DataStore에서 복구하고, 두 저장소 모두 비어 있으면 템플릿으로 새 키를 만듭니다. 이 메서드는 읽기뿐 아니라 저장소 생성과 MemoryStore 복구도 수행할 수 있습니다.

두 저장 계층 중 하나만 성공하면 `data` 또는 `memory`가 `nil`인 부분 래퍼와 상태 table을 반환할 수 있습니다.

### `GetData()`

```luau
KrossSync:GetData(key: string, force: boolean)
    -> Data | nil | false
```

DataStore의 raw data를 읽고 템플릿과 조정한 뒤 래퍼로 결합합니다. 로컬 캐시를 갱신하고 MemoryStore를 복구할 수 있으므로 순수 읽기 함수가 아닙니다.

### `GetMemory()`

```luau
KrossSync:GetMemory(key: string, force: boolean)
    -> Data | nil | false
```

MemoryStore의 전체 래퍼를 읽습니다. 현재 `game.JobId`가 없으면 `onlineServers`에 추가하고 MemoryStore에 다시 저장합니다.

## 저장

### `Save()`

```luau
KrossSync:Save(
    key: string,
    data: Data | ((old: Data?) -> Data?),
    expiration: number,
    force: boolean
) -> boolean
```

일반 저장 진입점입니다. `dataCreateTime` 기준 60초 미만이면 MemoryStore만 갱신하고, 60초 이상이면 MemoryStore와 DataStore를 모두 갱신합니다. 이 조건은 `Save()`가 호출될 때만 검사되며 백그라운드 자동 저장 타이머가 아닙니다.

> [!WARNING]
> 공개 alpha에서 `Save(key, callback, ...)`은 60초 분기에서 같은 callback에 전체 래퍼와 raw DataStore 값이라는 서로 다른 입력을 전달할 수 있습니다. 함수형 입력 대신 `Get`이 반환한 전체 래퍼 table을 전달하세요.

### `SaveData()`

```luau
KrossSync:SaveData(
    key: string,
    data: Data | ((old: DataTemplate?) -> DataTemplate?),
    force: boolean
) -> boolean
```

table 입력은 `.data`가 있는 전체 래퍼여야 하며 내부적으로 raw `data`만 DataStore에 `SetAsync`합니다. 함수 입력은 `UpdateAsync`의 기존 raw DataStore 값을 받고, `nil`을 반환하면 쓰기를 취소합니다.

### `SaveMemory()`

```luau
KrossSync:SaveMemory(
    key: string,
    data: Data | ((old: Data?) -> Data?),
    expiration: number,
    force: boolean
) -> boolean
```

MemoryStore에는 전체 래퍼를 저장합니다. table 입력은 `SetAsync`, 함수 입력은 `UpdateAsync`를 사용하며 함수는 기존 전체 래퍼를 받습니다.

table 기반 저장은 마지막 쓰기가 이전 쓰기를 덮을 수 있습니다. `onlineServers`는 배타적 세션 락을 제공하지 않습니다.

## 해제

### `UnSync()`

```luau
KrossSync:UnSync(key: string) -> boolean
```

현재 서버의 JobId 하나를 `onlineServers`에서 제거합니다. 다른 서버가 남아 있으면 MemoryStore 래퍼를 유지하고, 마지막 서버로 판단되면 최신 `data`를 DataStore에 저장합니다.

`false`는 저장 요청 실패뿐 아니라 현재 JobId를 찾지 못한 경우에도 반환될 수 있습니다.

## 신호

### 서비스 신호

```luau
KrossSyncService.OnCriticalToggle:Connect(function(totalCritical, detail)
    -- detail.Total, detail.Data, detail.Memory
end)

KrossSyncService.OnError:Connect(function(position, message, storeName, key, input)
    -- position: 1 = DataStore, 2 = MemoryStore
end)
```

현재 구현에서 `OnError`는 일반 읽기 실패가 아니라 `SaveData`와 `SaveMemory`의 실패에서 발생합니다.

### 객체별 신호

```luau
KrossSync.OnNewData:Connect(function(latestWrapper)
end)

KrossSync.OnGettingToggle:Connect(function(isGetting)
end)

KrossSync.OnSavingToggle:Connect(function(isSaving)
end)
```

`OnNewData`는 자동 조회에서 다른 `memory` 필드 값이 감지되었을 때 발생합니다. 세 신호 모두 변경된 `key`를 전달하지 않습니다.

> [!WARNING]
> 현재 공개 alpha에는 `Remove`, `RemoveData`, `RemoveMemory`가 없습니다.

다음: [튜토리얼](Tutorial) · [문제 해결](Troubleshooting)
