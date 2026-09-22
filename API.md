# API 레퍼런스

현재 공개된 [`v0.0.1-alpha`](https://github.com/NoName-wks/KrossSync/releases/tag/v0.0.1-alpha) 소스를 기준으로 합니다.

> [!NOTE]
> 메서드 이름에 `Async`가 없어도 DataStore·MemoryStore I/O와 백오프 재시도 중 yield할 수 있습니다.

**이 페이지에서**

- [반환값 규칙](#반환값-규칙)
- [Data 래퍼](#data-래퍼)
- [KrossSyncService](#krosssyncservice)
- [KrossSync 객체](#krosssync-객체)
- [읽기](#읽기)
- [저장](#저장)
- [삭제](#삭제)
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

DataStore에는 `data`만 저장되고 MemoryStore에는 전체 래퍼가 저장됩니다. `lastUpdate`는 최근 MemoryStore 동기화 시각이며, `dataCreateTime`은 최근 DataStore 저장 시각입니다.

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
| `MaxRetryTime` | `number?` | 최대 시도 횟수. 기본값은 `5`이고 `nil`이면 무한 시도합니다. 숫자는 내림 후 최소 1회입니다. |
| `ExpirationTime` | `number` | MemoryStore TTL. 기본값은 600초입니다. |
| `LastData` | `{[string]: Data}` | 키별 로컬 래퍼 캐시입니다. |
| `RemovedKeys` | `{[string]: number}` | 로컬에서 확인한 tombstone 만료 시각입니다. |
| `PendingDataSave` | `{[string]: boolean}` | 백그라운드 DataStore 저장 재시도 상태입니다. |
| `PendingRemovalCleanup` | `{[string]: boolean}` | 백그라운드 삭제 정리 상태입니다. |
| `PendingRemovalVerification` | `{[string]: boolean}` | 저장 후 tombstone 재확인 상태입니다. |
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

`force=true`는 서비스 상태와 Critical 검사를 우회하지만 같은 키의 `IsGetting`·`IsSaving` 잠금은 우회하지 않습니다.

### `GetData()`

```luau
KrossSync:GetData(key: string, force: boolean)
    -> Data | nil | false
```

DataStore의 raw data를 읽고 템플릿과 조정한 뒤 래퍼로 결합합니다. 삭제된 키의 부활을 막기 위해 DataStore 접근 뒤 MemoryStore tombstone도 확인합니다. 로컬 캐시를 갱신하고 MemoryStore를 복구할 수 있으므로 순수 읽기 함수가 아닙니다.

### `GetMemory()`

```luau
KrossSync:GetMemory(key: string, force: boolean)
    -> Data | nil | false
```

MemoryStore의 전체 래퍼를 읽습니다. 현재 `game.JobId`가 없거나 서버 목록 정규화가 필요하면 `UpdateAsync`로 최신 값을 다시 읽어 현재 서버를 한 번만 등록합니다. 활성 tombstone을 발견하면 로컬 캐시를 폐기하고 `false`를 반환합니다.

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

일반 저장 진입점입니다. `dataCreateTime` 기준 60초 미만이면 MemoryStore만 갱신하고, 60초 이상이면 MemoryStore를 먼저 갱신한 뒤 확정된 `data`를 DataStore에 저장합니다. 이 조건은 `Save()`가 호출될 때만 검사되며 백그라운드 자동 저장 타이머가 아닙니다.

MemoryStore는 저장됐지만 DataStore 저장만 실패하면 `Save`는 함수형 콜백의 중복 실행을 피하기 위해 논리적 성공인 `true`를 반환하고, 최신 로컬 값을 백그라운드에서 다시 저장합니다. 따라서 `true`가 즉시 영구 저장 완료를 항상 의미하지는 않습니다.

함수형 입력은 항상 최신 전체 래퍼를 받습니다. 콜백은 `UpdateAsync` 충돌 처리 중 여러 번 실행될 수 있으므로 외부 상태를 변경하지 않는 순수 함수로 작성하세요.

### `SaveData()`

```luau
KrossSync:SaveData(
    key: string,
    data: Data | ((old: DataTemplate?) -> DataTemplate?),
    force: boolean
) -> boolean
```

table 입력은 `.data`가 있는 전체 래퍼여야 하며 내부적으로 raw `data`만 DataStore에 `SetAsync`합니다. 함수 입력은 `UpdateAsync`의 기존 raw DataStore 값을 받고, `nil`을 반환하면 쓰기를 취소합니다. 삭제와 쓰기가 교차해 키가 되살아나는 일을 줄이기 위해 쓰기 전후로 MemoryStore tombstone을 확인합니다.

### `SaveMemory()`

```luau
KrossSync:SaveMemory(
    key: string,
    data: Data | ((old: Data?) -> Data?),
    expiration: number,
    force: boolean
) -> boolean
```

MemoryStore에는 전체 래퍼를 저장하며 table·함수 입력 모두 `UpdateAsync`를 사용합니다. table 입력은 깊은 복사 후 최신 `onlineServers` 목록과 병합되고, 함수 입력은 최신 전체 래퍼를 받습니다. 활성 tombstone은 일반 저장으로 덮어쓸 수 없습니다.

`onlineServers`는 배타적 세션 락을 제공하지 않습니다. 여러 서버가 같은 영구 데이터를 동시에 수정하는 경우에는 table 기반 `SaveData`의 마지막 쓰기가 이전 값을 덮을 수 있습니다.

## 삭제

### `Remove()`

```luau
KrossSync:Remove(key: string) -> (dataRemoved: boolean, removalMarked: boolean)
```

권장 영구 삭제 메서드입니다. MemoryStore에 공유 tombstone을 먼저 기록해 일반 읽기·쓰기를 차단하고 로컬 캐시를 폐기한 뒤 DataStore 값을 삭제합니다. tombstone TTL은 `ExpirationTime`과 60초 중 큰 값입니다.

첫 번째 반환값은 즉시 DataStore 삭제 성공 여부이고, 두 번째 반환값은 공유 tombstone 기록 성공 여부입니다. `(false, true)`이면 tombstone이 유효한 동안 5초 간격의 백그라운드 정리를 계속합니다. 같은 키가 로컬에서 읽기·쓰기 중이면 `(false, false)`를 반환합니다.

### `RemoveData()`

```luau
KrossSync:RemoveData(key: string) -> boolean
```

DataStore 값만 즉시 삭제하는 저수준 메서드입니다. tombstone을 만들지 않으므로 다른 서버가 아직 동기화 중이면 마지막 `UnSync`에서 데이터가 다시 저장될 수 있습니다. 일반적인 영구 삭제에는 `Remove`를 사용하세요.

### `RemoveMemory()`

```luau
KrossSync:RemoveMemory(key: string) -> boolean
```

MemoryStore 항목과 로컬 캐시만 제거하는 저수준 메서드입니다. DataStore 값이 남아 있으면 다음 `Get`이 전체 래퍼를 다시 만들 수 있습니다.

## 해제

### `UnSync()`

```luau
KrossSync:UnSync(key: string) -> boolean
```

현재 서버의 모든 중복 JobId를 정규화된 `onlineServers`에서 제거합니다. 다른 서버가 남아 있으면 MemoryStore 래퍼를 유지하고, 마지막 서버로 판단되면 최신 `data`를 DataStore에 저장합니다.

로컬에 동기화된 래퍼가 없거나 MemoryStore 갱신·마지막 DataStore 저장이 실패하면 `false`를 반환합니다. 삭제 tombstone이 이미 확인된 키는 로컬 캐시를 정리하고 `true`를 반환할 수 있습니다.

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

`OnError`는 최종 재시도 후 실패한 읽기, 저장, 삭제와 tombstone 확인에서 발생합니다. `position`은 `1`이면 DataStore, `2`이면 MemoryStore입니다. 일부 내부 확인 오류에서는 마지막 `input` 인수가 생략될 수 있습니다.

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
> `RemoveData`와 `RemoveMemory`는 다른 저장 계층과 동기화하지 않는 저수준 API입니다. 사용자 데이터의 영구 삭제에는 `Remove`를 우선 사용하세요.

다음: [튜토리얼](Tutorial) · [문제 해결](Troubleshooting)
