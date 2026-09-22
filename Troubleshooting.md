# 문제 해결 및 알려진 제한

현재 공개된 `v0.0.1-alpha`를 기준으로 합니다. 먼저 아래 제한을 확인한 뒤 증상별 항목을 따라가세요.

## 알려진 제한

- 삭제는 MemoryStore tombstone과 DataStore 삭제를 순서대로 수행하므로 하나의 원자적 작업은 아닙니다.
- `onlineServers`는 배타적 세션 락이 아닙니다.
- DataStore와 MemoryStore를 하나의 원자적 트랜잭션으로 갱신하지 않습니다.
- 60초는 자동 저장 주기가 아니라 `Save()` 호출 시 검사되는 조건입니다.
- table 기반 `SaveData`는 `SetAsync`이므로 여러 서버의 영구 데이터 동시 쓰기에서 마지막 쓰기가 이전 값을 덮을 수 있습니다.
- 자동 폴링은 전체 래퍼가 아니라 다른 서버가 기록한 `memory` 필드의 변화만 이벤트로 감지합니다.
- 단순 MemoryStore 조회는 TTL을 갱신하지 않습니다. 활성 로컬 캐시가 있으면 자동 폴러가 만료된 래퍼 복원을 시도합니다.
- 함수형 저장 콜백은 `UpdateAsync` 충돌 처리 중 여러 번 실행될 수 있습니다.
- `RemoveData`와 `RemoveMemory`는 다른 저장 계층과 동기화하지 않는 저수준 API입니다.
- `BindToClose`는 최대 25초 동안 정리를 시도하지만 최종 저장을 보장하지 않습니다.
- 공개 저장소에 자동 테스트가 없습니다.

## Signal 모듈을 찾지 못함

**가능한 원인:** 공개 소스의 `require` 경로와 프로젝트의 Signal+ 위치가 다릅니다.

**해결:** Signal+를 `ReplicatedStorage.scr.Library.Signal`에 배치하거나 KrossSync 소스의 `require` 경로를 수정하세요.

## `State.Total`이 `NotReady`에서 바뀌지 않음

**확인:**

1. Experience가 게시되어 있는지 확인합니다.
2. Studio의 **Enable Studio Access to API Services**를 확인합니다.
3. 서버 Output의 DataStore 또는 MemoryStore 오류를 확인합니다.

Roblox도 Studio가 기본적으로 DataStore에 접근하지 못하며, 운영 데이터를 덮어쓰지 않도록 [별도의 테스트 버전에서 Studio 접근을 활성화](https://create.roblox.com/docs/cloud-services/data-stores#enable-studio-access)할 것을 권장합니다.

## Studio에서 403 오류 발생

게시된 테스트 Experience인지, Studio API 접근이 활성화되어 있는지 확인하세요. KrossSync는 Studio 시작 시 DataStore 쓰기 접근을 검사합니다.

## 호출이 끝나지 않음

`MaxRetryTime`을 확인하세요. `v0.0.1-alpha`의 기본값은 `5`회이며 `nil`만 무한 시도를 뜻합니다.

```luau
PlayerStore.MaxRetryTime = 5
```

이 값은 시간이 아니라 최초 시도를 포함한 최대 시도 횟수입니다. 숫자는 내림한 뒤 최소 1회로 보정되므로 `0`과 `1`은 모두 한 번만 시도합니다.

## `KrossSyncService.get()`이 `false` 반환

같은 StoreName을 이미 다른 템플릿 table 객체로 열었을 가능성이 큽니다. 내용이 같은 새 table도 다른 참조입니다. 최초의 `DATA_TEMPLATE`과 `MEMORY_TEMPLATE` 객체를 재사용하세요.

## `Get()` 또는 `Save()`가 `false` 반환

다음을 순서대로 확인합니다.

1. `KrossSyncService.State.Total == "Access"`인지 확인합니다.
2. `KrossSyncService.IsCritical.Total`이 `false`인지 확인합니다.
3. 같은 키의 `IsGetting[key]` 또는 `IsSaving[key]`이 활성 상태인지 확인합니다.
4. `Save` 입력이 `Get`에서 받은 전체 래퍼 table인지 확인합니다.
5. `RemovedKeys[key]`에 활성 tombstone이 기록됐는지 확인합니다.
6. `OnError`에 전달된 위치, StoreName, key와 메시지를 기록합니다.

`OnError`는 읽기, 저장, 삭제와 tombstone 확인의 최종 실패에서 발생합니다. 서버 Output 경고도 함께 확인하세요.

## `Get()` 결과의 `data` 또는 `memory`가 `nil`

한 저장 계층만 성공한 부분 로드입니다. 해당 래퍼로 게임을 진행하지 말고 등록을 정리한 뒤 사용자에게 재시도를 안내하세요.

```luau
local record, status = PlayerStore:Get(key, false)

if record == false or record.data == nil or record.memory == nil then
    if record ~= false then
        PlayerStore:UnSync(key)
    end

    warn(
        "Partial load",
        status and status.Data,
        status and status.Memory
    )
    return
end
```

## 60초가 지났는데 DataStore가 갱신되지 않음

60초는 백그라운드 타이머가 아닙니다. `dataCreateTime`에서 60초가 지난 뒤 `Save()`를 호출해야 DataStore 저장 분기가 실행됩니다.

`v0.0.1-alpha`는 MemoryStore 갱신 후 DataStore 저장만 실패하면 `Save()`에서 `true`를 반환하고 최신 로컬 값을 백그라운드에서 다시 저장할 수 있습니다. `PendingDataSave[key]`와 서버 Output의 `SaveData failed` 경고를 확인하세요.

## 다른 서버의 변경 이벤트가 발생하지 않음

`OnNewData`는 다른 서버가 저장한 래퍼의 `memory` 필드가 달라졌을 때만 발생합니다. `data`만 바꾸거나 MemoryStore 값이 만료된 경우에는 같은 방식으로 알림을 기대할 수 없습니다.

## 외부 DataStore 변경이 바로 보이지 않음

활성 키는 MemoryStore 값을 우선 사용하며 외부 변경 무효화 기능이 없습니다. 유지보수 창을 정하고 모든 서버가 해당 키를 해제한 상태에서 외부 도구를 사용하세요.

## `UnSync()`가 `false` 반환

로컬 `LastData[key]`가 없거나 MemoryStore 갱신 또는 마지막 DataStore 저장이 실패했을 수 있습니다. 같은 키에서 `UnSync`를 중복 호출했는지, 이전 부분 로드나 `Remove`로 캐시가 정리됐는지 확인하세요.

## `Remove()`가 `(false, false)` 반환

같은 키의 `Get`, `Save`, `UnSync` 또는 다른 삭제가 진행 중일 수 있습니다. `IsGetting[key]`와 `IsSaving[key]`이 해제된 뒤 다시 호출하세요. 두 번째 반환값이 `false`이면 tombstone이 기록되지 않았으므로 DataStore 삭제도 시작되지 않습니다.

## `Remove()`가 `(false, true)` 반환

공유 tombstone은 기록됐지만 즉시 DataStore 삭제가 실패한 상태입니다. tombstone이 유효한 동안 KrossSync가 5초 간격으로 백그라운드 삭제를 재시도합니다. `PendingRemovalCleanup[key]`, `OnError`, 서버 Output을 확인하세요.

## 삭제한 키가 다시 생김

- 영구 삭제에 `RemoveData`만 사용했다면 다른 서버의 마지막 `UnSync`가 값을 다시 저장할 수 있습니다.
- `RemoveMemory`만 사용했다면 다음 `Get`이 남아 있는 DataStore 값으로 MemoryStore 래퍼를 다시 만듭니다.
- 일반적인 영구 삭제에는 `Remove`를 사용하고, tombstone 기록 성공을 뜻하는 두 번째 반환값을 반드시 확인하세요.
- tombstone은 영구 표식이 아니라 `ExpirationTime`과 60초 중 큰 시간 동안 유지됩니다. 삭제 정리가 끝나고 표식이 만료된 뒤 같은 키를 `Get`하면 템플릿으로 새 데이터가 만들어질 수 있습니다.

## 테스트 데이터가 남음

`v0.0.1-alpha`에서는 `Remove`로 테스트 키를 지울 수 있습니다.

```luau
local dataRemoved, removalMarked = PlayerStore:Remove("test-key")
print("DataStore removed:", dataRemoved, "Tombstone written:", removalMarked)
```

두 번째 값이 `true`이고 첫 번째 값이 `false`라면 백그라운드 삭제가 진행될 수 있습니다. Output과 `PendingRemovalCleanup["test-key"]`를 확인하세요.

- 운영 Experience가 아닌 별도 테스트 Experience를 사용합니다.
- `TutorialDataV001`처럼 목적이 분명한 전용 StoreName을 사용합니다.
- 기본 유한 재시도 횟수 `5`를 유지하거나 환경에 맞게 조정합니다.
- 두 서버에서 `memory` 변경 전파와 `UnSync`를 확인합니다.
- 60초 전후에 각각 `Save`를 직접 호출해 동작을 확인합니다.

문제가 계속되면 재현 조건, 서버 Output, State 값, 호출 메서드와 key를 정리해 [Issues](https://github.com/NoName-wks/KrossSync/issues)에 보고하세요. 비밀 값이나 실제 플레이어 데이터는 첨부하지 마세요.

다음: [튜토리얼](Tutorial) · [API](API)
