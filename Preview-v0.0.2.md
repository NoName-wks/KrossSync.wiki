# v0.0.2 변경점

> [!CAUTION]
> v0.0.2가 [알파 릴리즈](https://github.com/NoName-wks/KrossSync/releases/tag/v0.0.2-alpha)로 공개됐습니다. 이 페이지는 릴리즈 기준으로 갱신했으며 전체 사용법은 [튜토리얼](Tutorial)과 [API](API)를 확인하세요.

## 이번 버전의 방향

`data`는 DataStore에 영구 저장하고 `memory`와 서버 목록을 포함한 전체 래퍼는 MemoryStore에 공유합니다. 이번 버전은 영구 저장과 공유 캐시의 순서, 삭제 후 재생성, 응답을 받지 못한 쓰기의 중복 적용을 다룹니다. `Set`과 `SetMemory`는 **조회 시점의 최신 상태**를 공유합니다.

## 주요 변경

| 항목 | v0.0.2 |
| --- | --- |
| `Set(key, update)` | DataStore에 먼저 확정한 뒤 같은 버전을 MemoryStore에 게시합니다. `(dataSaved, memorySaved)`를 반환합니다. |
| `SetMemory(key, update)` | MemoryStore의 최신 래퍼만 갱신합니다. 영구 저장이나 모든 서버의 수신 완료를 뜻하지 않습니다. |
| `SaveData(key, update)` | 래퍼 저장 시 버전·변경 순서를 확인해 오래된 스냅샷을 거부합니다. 함수형 변경은 현재 DataStore `data`를 받습니다. |
| `Remove(key)` | DataStore에 만료되지 않는 삭제 표식을 먼저 기록한 뒤 MemoryStore에 삭제 표식을 게시합니다. 반환 순서는 `(dataRemoved, memoryRemoved)`입니다. |
| 자동 조회 | 다른 서버의 `data` 또는 `memory` 변경을 발견하면 `OnNewData`에 전체 래퍼를 전달합니다. 공유 캐시의 영구 값은 키별로 약 5분 간격의 예약 검증을 거칩니다. |

### 중요한 값을 영구 저장하고 공유하기

아래 길드 가입·공지 예시는 [튜토리얼의 `GuildStore`, `key`, `memberUserId`](Tutorial#길드-생성과-가입)를 사용합니다.

```luau
local dataSaved, memorySaved = GuildStore:Set(key, function(current)
    if not current or current.ownerUserId == 0 then
        return nil
    end
    local userKey = tostring(memberUserId)
    if current.members[userKey] == nil then
        current.members[userKey] = "member"
    end
    return current
end)

if not dataSaved then
    -- 결과가 불확실할 수 있습니다. 같은 변경을 즉시 반복하지 마세요.
    return
end

if not memorySaved then
    -- 영구 저장은 성공했고 공유 캐시 게시를 백그라운드에서 재시도합니다.
    return
end
```

함수 입력은 현재 DataStore의 `data`를 받습니다. 함수는 저장소 충돌 처리 중 여러 번 실행될 수 있으므로 외부 상태를 바꾸지 않아야 합니다. `dataSaved=false`라면 쓰기가 이미 반영됐는지 불확실할 수 있습니다. `GetData(key)`는 더 새로운 MemoryStore의 미저장 변경을 반환 래퍼에 보존할 수 있으므로, 그 값만으로 특정 요청의 영구 반영 여부를 확정할 수 없습니다.

길드 가입 예시처럼 이미 등록된 멤버를 다시 추가해도 결과가 같도록 작성하세요. `+1`이나 재화 지급처럼 반복하면 효과가 누적되는 변경을 새 호출로 즉시 재시도하지 마세요. 안전한 재시도가 필요하면 호출 코드가 고유 요청 ID와 처리 결과를 영구 `data`에 함께 기록하고 같은 ID의 중복 적용을 막아야 합니다.

### 임시 상태만 공유하기

```luau
local delivered = GuildStore:SetMemory(key, function(current)
    current.memory.notice = "길드 레이드는 20시에 시작합니다."
    return current
end)

if not delivered then
    -- 상태를 확인한 뒤 재시도 여부를 결정하세요.
    return
end
```

`true`는 MemoryStore 쓰기 성공을 뜻합니다. 다른 서버는 다음 조회 때 최신 상태를 볼 수 있으며 중간 변경은 건너뛸 수 있습니다. `false`는 응답 손실로 이미 반영됐을 가능성도 포함합니다. MemoryStore에만 둔 상태는 만료되거나 관련 서버가 모두 갑자기 종료되면 손실될 수 있습니다.

### 삭제하기

```luau
local dataRemoved, memoryRemoved = GuildStore:Remove(key)
if dataRemoved and memoryRemoved then
    -- 두 저장소에 삭제 상태가 반영됐습니다.
end
```

`(true, false)`이면 영구 삭제 표식은 확정됐고 MemoryStore 게시가 남았습니다. 살아 있는 서버가 게시를 재시도하고, 자동 영구 검증도 표식을 전파할 수 있습니다. `RemoveData`도 영구 삭제 표식을 남기지만 공유 캐시를 즉시 삭제 상태로 전환하려면 `Remove`를 사용하세요. `RemoveMemory`는 공유 캐시만 제거합니다. `data` 최상위 필드 이름 `__krossSyncRemoved`는 내부 삭제 표식용으로 예약됩니다.

## 기존 API와 주의할 점

- `KrossSyncService.get(StoreName, DataTemplate, MemoryTemplate, NormalExpirationTime?)`의 기본 만료 시간은 600초이며, `MaxRetryTime` 기본값은 5회입니다.
- `Get`은 MemoryStore를 우선 조회하고 없으면 DataStore를 확인해 복구합니다. 두 저장소에 키가 없으면 템플릿 `data`를 영구 저장한 뒤 공유 래퍼를 만듭니다. `GetData`의 반환 래퍼에는 MemoryStore의 미저장 `data` 변경도 보존될 수 있습니다.
- `Save`는 MemoryStore를 갱신하고 마지막 영구 저장 시점에서 60초가 지난 **호출 시점**에 DataStore도 저장합니다. `true`만으로 영구 저장 완료를 판단하지 마세요.
- 오래된 래퍼를 넘긴 `SaveData`는 `(false, "stale")`, 함수형 저장이 다른 영구 쓰기와 충돌하면 `(false, "uncertain")`을 반환할 수 있습니다. 자동 병합은 하지 않습니다.
- 마지막 서버의 `UnSync`는 최신 `data`의 영구 저장을 시도합니다. `onlineServers`는 사용 서버 목록이며 배타적 잠금이 아닙니다.
- `OnNewData`는 자동 조회로 발견한 `data`/`memory` 변경을 알립니다. 삭제만을 알리는 전용 신호는 없습니다.
- `v0.0.1-alpha` 서버는 새 저장 순서와 영구 삭제 표식을 해석하지 못하므로 같은 키를 혼합 운영하지 마세요.

## 검증 상태

릴리즈 노트에 따르면 2026-10-09 서로 다른 JobId의 두 라이브 서버에서 `Live_1005_02` 정상 종료 검사가 통과했습니다. 동시 저장, 삭제 경쟁, 복구, 삭제 전파와 예약 인계를 확인했으며 양쪽 부하 쓰기 총 206회에서 실패 0회였습니다. **실제 서비스 응답 손실, 서버 강제 중단, 운영 규모 부하와 장시간 안정성**은 아직 미검증입니다. 자동 영구 검증은 약 5분 간격으로 예약하지만 그 시간 안의 복구를 보장하지 않습니다.

검증용 `MultiServerTest.server.luau`는 기본 `RunTests=false`입니다. 검증 절차와 결과는 [릴리즈 README](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/README.md)에 기록돼 있습니다.

[Home](Home) · [API 레퍼런스](API)
