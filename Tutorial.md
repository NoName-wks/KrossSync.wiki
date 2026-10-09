# 튜토리얼

KrossSync를 Roblox 서버에 설치하고, 플레이어 데이터를 열고 저장한 뒤 해제하는 기본 흐름을 설명합니다.

**이 페이지에서**

- [요구 사항](#요구-사항)
- [설치](#설치)
- [저장소 만들기](#저장소-만들기)
- [저장소 준비 기다리기](#저장소-준비-기다리기)
- [플레이어 수명 주기](#플레이어-수명-주기)
- [데이터 수명 주기](#데이터-수명-주기)
- [데이터 삭제](#데이터-삭제)
- [운영 전 체크리스트](#운영-전-체크리스트)

> [!CAUTION]
> 이 튜토리얼은 v0.0.2 기준입니다. 실제 릴리즈 태그는 `v0.0.2-alpha`입니다. 운영 데이터와 분리된 Experience와 StoreName으로 먼저 검증하세요.

## 요구 사항

- 서버에서 실행되는 `Script` 또는 서버 전용 `ModuleScript`
- Roblox `DataStoreService`와 `MemoryStoreService`
- [Signal+](https://github.com/AlexanderLindholt/SignalPlus)
- 게시된 테스트 Experience

## 설치

1. [`source/KrossSync.luau`](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/source/KrossSync.luau) 또는 [한국어 주석 버전](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/source/KR/KrossSync_KR.luau)을 서버 전용 `ModuleScript`로 추가합니다.
2. ModuleScript 이름을 `KrossSync`로 지정합니다.
3. Signal+ ModuleScript를 `ReplicatedStorage.scr.Library.Signal`에 배치합니다. 다른 위치를 사용한다면 KrossSync 소스의 `require` 경로를 수정합니다.
4. Studio에서는 **Game Settings → Security → Enable Studio Access to API Services**를 켭니다.

> [!WARNING]
> Studio의 API Services를 활성화하면 실제 DataStore에 접근할 수 있습니다. 테스트 전용 Experience와 StoreName을 권장합니다.

## 저장소 만들기

```luau
local KrossSyncService = require(script.Parent:WaitForChild("KrossSync"))

local DATA_TEMPLATE = {
    coins = 0,
    inventory = {
        items = {},
    },
}

local MEMORY_TEMPLATE = {
    status = "offline",
}

local PlayerStore = KrossSyncService.get(
    "PlayerData",
    DATA_TEMPLATE,
    MEMORY_TEMPLATE,
    600
)

assert(PlayerStore, "PlayerData store already uses different template tables")

-- 기본값은 5회입니다. 무한 재시도가 필요할 때만 nil을 사용하세요.
PlayerStore.MaxRetryTime = 5
```

KrossSync는 `StoreName`별 객체를 캐시합니다. 같은 이름으로 `get`을 다시 호출할 때는 내용만 같은 새 table이 아니라 `DATA_TEMPLATE`과 `MEMORY_TEMPLATE`의 기존 참조를 재사용해야 합니다.

`MaxRetryTime`은 이름과 달리 시간이 아니라 최대 시도 횟수로 사용됩니다. 기본값은 `5`이며 `nil`은 성공할 때까지 재시도합니다. 숫자는 내림한 뒤 최소 1회로 보정됩니다.

## 저장소 준비 기다리기

```luau
local deadline = os.clock() + 30

while KrossSyncService.State.Total == "NotReady" and os.clock() < deadline do
    task.wait(0.25)
end

if KrossSyncService.State.Total ~= "Access" then
    error(`KrossSync storage unavailable: {KrossSyncService.State.Total}`)
end
```

`State.Total`이 `Access`가 되기 전에 일반 `Get`이나 `Save`를 호출하면 `false`가 반환될 수 있습니다.

## 플레이어 수명 주기

아래 예제는 중복 로드, 부분 로드, 로드 중 이탈과 마지막 해제를 처리합니다.

```luau
local Players = game:GetService("Players")

local profiles: {[Player]: any} = {}
local loading: {[Player]: boolean} = {}

local function getKey(player: Player): string
    return `player:{player.UserId}`
end

local function loadPlayer(player: Player)
    if profiles[player] ~= nil or loading[player] then
        return
    end

    loading[player] = true

    local key = getKey(player)
    local profile, status = PlayerStore:Get(key, false)

    loading[player] = nil

    if profile == false or profile.data == nil or profile.memory == nil then
        if profile ~= false then
            PlayerStore:UnSync(key)
        end

        if player.Parent == Players then
            player:Kick(
                `Data load failed (Data={tostring(status and status.Data)}, ` ..
                `Memory={tostring(status and status.Memory)})`
            )
        end
        return
    end

    if player.Parent ~= Players then
        PlayerStore:UnSync(key)
        return
    end

    if not PlayerStore:SetMemory(key, function(current)
        current.memory.status = "online"
        return current
    end) then
        PlayerStore:UnSync(key)
        if player.Parent == Players then
            player:Kick("Data synchronization failed")
        end
        return
    end

    if player.Parent ~= Players then
        PlayerStore:UnSync(key)
        return
    end
    profiles[player] = profile
end

local function releasePlayer(player: Player)
    local profile = profiles[player]
    if profile == nil then
        return
    end

    profiles[player] = nil
    local key = getKey(player)
    if not PlayerStore:SetMemory(key, function(current)
        current.memory.status = "offline"
        return current
    end) then
        warn(`KrossSync SetMemory failed: {key}`)
    end

    if not PlayerStore:UnSync(key) then
        warn(`KrossSync UnSync did not complete: {key}`)
    end
end

Players.PlayerAdded:Connect(loadPlayer)
Players.PlayerRemoving:Connect(releasePlayer)

for _, player in Players:GetPlayers() do
    task.spawn(loadPlayer, player)
end
```

중요한 변경은 `Set`으로 즉시 영구 저장합니다. 콜백은 전체 래퍼가 아니라 현재 영구 `data`를 받습니다.

```luau
local profile = profiles[player]
if profile ~= nil then
    local dataSaved, memorySaved = PlayerStore:Set(getKey(player), function(current)
        current.coins += 10
        return current
    end)
    if not dataSaved then
        warn("Save result uncertain; inspect current state before retrying")
    elseif not memorySaved then
        warn("Durable save succeeded; cache publication is pending")
    end
end
```

## 데이터 수명 주기

```luau
type Data<MemoryTemplate, DataTemplate> = {
    lastUpdate: number,
    dataCreateTime: number,
    memory: MemoryTemplate,
    data: DataTemplate,
    onlineServers: { string },
    dataRevision: number?,
    dataSequence: number?,
}
```

DataStore에는 `data`만 저장되고 MemoryStore에는 전체 래퍼가 저장됩니다.

```text
Get
 ├─ MemoryStore hit → 현재 JobId 등록 → 래퍼 반환
 └─ MemoryStore miss
     ├─ DataStore hit → MemoryStore 복구 → 래퍼 반환
     └─ DataStore miss → 템플릿으로 공유 래퍼 생성

Set
 ├─ DataStore에 data와 버전 확정
 └─ 확정된 버전을 MemoryStore에 게시
     └─ 게시만 실패 → 제한된 기간 동안 재전달

SetMemory
 └─ 최신 전체 래퍼를 MemoryStore에 갱신

Save
 ├─ dataCreateTime 기준 60초 미만 → MemoryStore 갱신
 └─ 60초 이상 → MemoryStore 갱신 후 DataStore 저장
     └─ DataStore만 실패 → 최신 값을 백그라운드에서 재시도

UnSync
 ├─ 현재 JobId 제거
 ├─ 다른 서버가 남음 → MemoryStore 유지
 └─ 마지막 서버 → 최신 data를 DataStore에 최종 저장

Remove
 ├─ DataStore에 영구 삭제 표식 확정
 └─ MemoryStore에 공유 삭제 표식 게시
     └─ 게시만 실패 → 제한된 기간 동안 재게시
```

60초 조건은 `Save()` 호출 시에만 검사됩니다. 활성 키는 기본 15초 간격으로 MemoryStore를 확인하고 `data` 또는 `memory` 변경을 발견하면 `OnNewData`에 전체 래퍼를 전달합니다. 중간 변경은 생략될 수 있습니다. 키별 300초 간격의 공유 검증 예약으로 영구 값·삭제 표식도 확인하지만 정확한 복구 시간은 보장하지 않습니다.

> [!IMPORTANT]
> `onlineServers`는 배타적 세션 락이 아닙니다. 오래된 `SaveData` 래퍼는 거부되며 자동 병합하지 않습니다. 실패한 증가·지급을 새 호출로 즉시 반복하지 마세요. `profiles`의 오래된 래퍼를 수정해 다시 저장하기보다 함수형 갱신을 사용하세요.

## 데이터 삭제

영구 삭제에는 `Remove`를 사용합니다. DataStore에 만료되지 않는 삭제 표식을 먼저 기록한 뒤 MemoryStore에도 표식을 게시합니다.

```luau
local dataRemoved, memoryRemoved = PlayerStore:Remove(key)

if not dataRemoved then
    warn(`Durable removal did not complete: {key}`)
elseif not memoryRemoved then
    warn(`Removal cache publication is pending: {key}`)
end
```

`Remove`가 `(false, false)`를 반환하면 같은 키에서 읽기나 쓰기가 진행 중일 수 있습니다. 진행 중인 작업이 끝난 뒤 다시 호출하세요.

> [!WARNING]
> `RemoveData`도 영구 삭제 표식을 남기지만 공유 캐시를 즉시 삭제 상태로 바꾸지는 않습니다. `RemoveMemory`는 공유 캐시만 지우므로 영구 값이 남으면 복구됩니다. 삭제된 키는 일반 `Get`·`Set`으로 재생성되지 않습니다. 최상위 `data.__krossSyncRemoved`는 예약 필드입니다.

## 운영 전 체크리스트

1. `State.Total == "Access"`인지 확인합니다.
2. 항상 `Get`으로 키를 연 뒤 값을 변경합니다.
3. `Get`의 부분 성공 가능성을 고려해 `data`와 `memory`를 모두 검사합니다.
4. 중요한 변경은 `Set`, 임시 상태는 `SetMemory`를 사용하고 반환값을 확인합니다.
5. 키 사용이 끝나면 새 쓰기를 멈추고 `UnSync`를 호출합니다.
6. 키를 영구 삭제할 때는 `Remove`의 두 반환값을 모두 확인합니다.
7. 일반 코드에서는 `force=true`를 사용하지 않습니다.
8. 함수형 저장 콜백은 `UpdateAsync`에서 여러 번 실행될 수 있으므로 외부 상태를 변경하지 않게 작성합니다.
9. v0.0.1과 같은 저장소·키를 혼합 운영하지 않습니다. 테스트 Script는 `RunTests=false`로 둡니다.

다음: [API](API) · [문제 해결](Troubleshooting)
