# 튜토리얼

KrossSync를 Roblox 서버에 설치하고, 플레이어 데이터를 열고 저장한 뒤 해제하는 기본 흐름을 설명합니다.

**이 페이지에서**

- [요구 사항](#요구-사항)
- [설치](#설치)
- [저장소 만들기](#저장소-만들기)
- [저장소 준비 기다리기](#저장소-준비-기다리기)
- [플레이어 수명 주기](#플레이어-수명-주기)
- [데이터 수명 주기](#데이터-수명-주기)
- [운영 전 체크리스트](#운영-전-체크리스트)

> [!CAUTION]
> 현재 공개 버전은 `v0.0.0-alpha` NoRemove 시험판입니다. 운영 데이터와 분리된 Experience와 StoreName으로 먼저 검증하세요.

## 요구 사항

- 서버에서 실행되는 `Script` 또는 서버 전용 `ModuleScript`
- Roblox `DataStoreService`와 `MemoryStoreService`
- [Signal+](https://github.com/AlexanderLindholt/SignalPlus)
- 게시된 테스트 Experience

## 설치

1. [`source/KrossSync.lua`](https://github.com/NoName-wks/KrossSync/blob/main/source/KrossSync.lua) 또는 [한국어 주석 버전](https://github.com/NoName-wks/KrossSync/blob/main/source/Korean/KrossSync_KR.lua)을 서버 전용 `ModuleScript`로 추가합니다.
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

-- nil 또는 2 미만은 공개 alpha에서 무한 재시도를 뜻합니다.
PlayerStore.MaxRetryTime = 5
```

KrossSync는 `StoreName`별 객체를 캐시합니다. 같은 이름으로 `get`을 다시 호출할 때는 내용만 같은 새 table이 아니라 `DATA_TEMPLATE`과 `MEMORY_TEMPLATE`의 기존 참조를 재사용해야 합니다.

`MaxRetryTime`은 이름과 달리 시간이 아니라 최대 시도 횟수로 사용됩니다.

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

    profile.memory.status = "online"
    profiles[player] = profile
end

local function releasePlayer(player: Player)
    local profile = profiles[player]
    if profile == nil then
        return
    end

    profiles[player] = nil
    profile.memory.status = "offline"

    local key = getKey(player)
    if not PlayerStore:Save(key, profile, PlayerStore.ExpirationTime, false) then
        warn(`KrossSync Save failed: {key}`)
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

게임 로직에서 영구 데이터를 변경할 때는 현재 profile이 존재하는지 먼저 확인합니다.

```luau
local profile = profiles[player]
if profile ~= nil then
    profile.data.coins += 10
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
}
```

DataStore에는 `data`만 저장되고 MemoryStore에는 전체 래퍼가 저장됩니다.

```text
Get
 ├─ MemoryStore hit → 현재 JobId 등록 → 래퍼 반환
 └─ MemoryStore miss
     ├─ DataStore hit → MemoryStore 복구 → 래퍼 반환
     └─ DataStore miss → 템플릿으로 두 저장소 초기화

Save
 ├─ dataCreateTime 기준 60초 미만 → MemoryStore 갱신
 └─ 60초 이상 → MemoryStore + DataStore 갱신

UnSync
 ├─ 현재 JobId 제거
 ├─ 다른 서버가 남음 → MemoryStore 유지
 └─ 마지막 서버 → 최신 data를 DataStore에 최종 저장
```

60초 조건은 자동 타이머가 아니라 `Save()` 호출 시에만 검사됩니다. 활성 키는 기본 15초 간격으로 MemoryStore를 확인하지만, `OnNewData`는 전체 래퍼가 아니라 `memory` 필드의 차이를 감지했을 때 발생합니다.

> [!IMPORTANT]
> `onlineServers`는 배타적 세션 락이 아닙니다. 여러 서버에서 같은 키를 동시에 table로 저장하면 `SetAsync`의 마지막 쓰기가 이전 쓰기를 덮을 수 있습니다.

## 운영 전 체크리스트

1. `State.Total == "Access"`인지 확인합니다.
2. 항상 `Get`으로 키를 연 뒤 값을 변경합니다.
3. `Get`의 부분 성공 가능성을 고려해 `data`와 `memory`를 모두 검사합니다.
4. `Get`이 반환한 전체 래퍼를 `Save`에 전달합니다.
5. 키 사용이 끝나면 새 쓰기를 멈추고 `UnSync`를 호출합니다.
6. 일반 코드에서는 `force=true`와 함수형 `Save`를 사용하지 않습니다.
7. 같은 키를 여러 서버에서 동시에 수정하는 설계를 피합니다.

다음: [API](API) · [문제 해결](Troubleshooting)
