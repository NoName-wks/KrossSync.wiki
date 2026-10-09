# KrossSync

**Roblox 서버의 영구 데이터와 공유 상태를 하나의 Luau API로 관리합니다.**

![Luau](https://img.shields.io/badge/language-Luau-00A2FF)
![release](https://img.shields.io/badge/version-v0.0.2-orange)
![license](https://img.shields.io/badge/license-MIT-blue)

[튜토리얼](Tutorial) · [API](API) · [문제 해결](Troubleshooting) · [릴리즈](https://github.com/NoName-wks/KrossSync/releases/tag/v0.0.2-alpha)

이 위키는 **v0.0.2** 기준입니다. 실제 릴리즈 태그는 `v0.0.2-alpha`이며 알파 릴리즈입니다.

KrossSync는 DataStore에 영구 `data`를 저장하고 MemoryStore에 임시 `memory`, 서버 목록, 저장 버전을 포함한 전체 래퍼를 공유하는 서버 전용 모듈입니다.

## 시작하기

1. [영어 소스](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/source/KrossSync.luau) 또는 [한국어 소스](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/source/KR/KrossSync_KR.luau)를 서버 전용 ModuleScript로 설치합니다.
2. [Signal+](https://github.com/AlexanderLindholt/SignalPlus)(v3.?.?)(Made by AlexanderLindholt)를 `signal`변수에 `require()`합니다
3. [튜토리얼](Tutorial)에서 저장소 생성과 키 조회·저장·해제를 확인합니다.

## 저장 방법 선택

| 목적 | API | 성공의 의미 |
| --- | --- | --- |
| 중요한 `data` 변경을 즉시 영구 저장하고 공유 | `Set` | `(dataSaved, memorySaved)`로 두 저장소의 결과를 확인 |
| 임시 상태만 공유 | `SetMemory` | MemoryStore 쓰기 성공 |
| 공유 상태를 갱신하고 조건부 영구 저장 | `Save` | 영구 저장 완료를 항상 뜻하지 않음 |
| 영구 삭제 | `Remove` | 두 저장소에 삭제 표식 기록 성공 |
| 현재 서버의 키 사용 종료 | `UnSync` | 서버 해제 및 필요한 최종 저장 성공 |

`Set`과 `SetMemory`는 최종 최신 상태를 공유합니다. 수신 서버가 늦게 조회하면 중간 변경은 생략될 수 있으며, 반환값은 모든 서버의 적용 완료를 뜻하지 않습니다.

## v0.0.2 주요 변경

- `Set`은 DataStore에 먼저 확정한 버전을 MemoryStore에 게시합니다. 게시만 실패하면 정해진 재시도 기간 동안 재전달합니다.
- 저장 버전과 변경 순서로 오래된 래퍼가 최신 영구 값을 덮어쓰는 것을 방어합니다.
- 요청별 작업 식별자로 내부 재시도 중 중복 적용을 방어하고 충돌 시 실패를 반환합니다.
- 키별 300초 간격의 공유 예약을 통해 영구 값과 삭제 표식을 검증합니다. 검증 주체가 중단되면 60초 예약 만료 뒤 인계를 시도합니다.
- `Remove`와 `RemoveData`가 만료되지 않는 영구 삭제 표식을 남깁니다.
- 자동 조회에서 `data` 또는 `memory` 변경을 발견하면 `OnNewData`에 전체 래퍼를 전달합니다.

## 검증과 제한

[릴리즈 노트](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/RELEASE_NOTES.md)에 따르면 2026-10-09 실제 라이브 서버 두 대의 `Live_1005_02` 테스트가 통과했습니다. 동시 저장, 삭제 경쟁, 정상 종료, 영구 값 복구, 삭제 전파, 예약 인계를 검사했으며 양쪽 부하 쓰기 총 206회에서 쓰기 실패 0회를 기록했습니다.

실제 서버 강제 중단, 실제 서비스의 커밋 후 응답 손실, 운영 규모 부하와 장시간 안정성은 아직 미검증입니다. 두 저장소의 갱신은 원자적이지 않으며 MemoryStore 전용 변경은 만료·서버 중단으로 손실될 수 있습니다. 자동 검증도 정확히 300초 이내 복구를 보장하지 않습니다.

`onlineServers`는 배타적 세션 락이 아닙니다. 실패한 재화 증가 같은 작업을 새 호출로 즉시 반복하면 중복 적용될 수 있습니다. v0.0.1과 같은 저장소·키를 혼합 운영하지 마세요.

[GitHub 저장소](https://github.com/NoName-wks/KrossSync) · [MIT License](https://github.com/NoName-wks/KrossSync/blob/v0.0.2-alpha/LICENSE)
