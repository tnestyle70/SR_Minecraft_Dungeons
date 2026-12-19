# 마인크래프트 던전스 모작 | 4인 레이드와 맵 에디터

**C++ · DirectX 9 · Winsock**　|　2026.03–04　|　4인 팀 프로젝트　|　**홍건보** · 팀장

네 명의 플레이어가 한 전장에서 엔더 드래곤을 상대하는 레이드를 구현했습니다. 서버와 보스 전투, 맵 에디터와 블록 렌더링을 담당했고, 팀장으로서 작업 일정을 조율하고 팀원들의 변경 사항을 검토·병합했습니다.

[**4인 팀 시연 영상**](https://www.youtube.com/watch?v=_jZ2N-c03jY)　·　[프로젝트 영상 모음](https://geonbo-game-portfolio.easy-myna-1956.chatgpt.site/#minecraft)　·　[홍건보 포트폴리오](https://shy-scorpio-3d0.notion.site/43bb8c3c75e281b8b791cdfcb9bf6da3)

[![네 플레이어의 화면으로 보는 엔더 드래곤 레이드](https://raw.githubusercontent.com/tnestyle70/Winters_Engine/main/docs/media/dungeons_dragon_4split.gif)](https://www.youtube.com/watch?v=_jZ2N-c03jY)

## 엔더 드래곤의 공격 대상 동기화

파티원이 서로 다른 방향으로 흩어졌을 때도 네 화면에서 드래곤이 같은 플레이어를 바라보도록 서버가 공격 대상을 정합니다. 서버는 가장 가까운 플레이어의 ID와 위치를 구하고, 드래곤의 이동 방향과 행동 상태를 갱신합니다.

| 단계 | 처리 내용 | 코드 |
| --- | --- | --- |
| 접속 | Winsock을 초기화하고 TCP 소켓을 연결 대기 상태로 설정합니다. | [서버 초기화](Server/CServer.cpp#L33-L77) |
| 대상 선정 | 드래곤의 위치를 기준으로 추적할 플레이어를 정하고 행동 상태를 전환합니다. | [서버 게임 루프](Server/CGameLoop.cpp#L142-L216) |
| 상태 전송 | 위치와 방향, 체력, 대상 ID, 현재 동작과 경과 시간을 한 패킷에 담아 전송합니다. | [드래곤 상태 패킷](Server/CGameLoop.cpp#L218-L238) |
| 화면 반영 | 클라이언트가 수신한 상태를 적용하고 같은 갱신을 두 번 처리하지 않도록 표시합니다. | [클라이언트 상태 반영](Client/Code/CEnderDragon.cpp#L1544-L1570) |

## 보스 처치와 미션 보상

드래곤의 사망 처리가 시작되면 `MISSION_COMPLETE` 이벤트를 한 번 발행합니다. HUD와 인벤토리가 같은 이벤트를 각각 구독합니다. HUD는 처치 수와 미션 완료 표시를 갱신하고, 인벤토리는 아티팩트 수를 하나 늘립니다.

[처치 이벤트 발행](Client/Code/CEnderDragon.cpp#L131-L151)　·　[HUD 갱신](Client/Code/CHUD.cpp#L77-L90)　·　[보상 지급](Client/Code/CInventoryMgr.cpp#L108-L115)

## 맵 에디터와 블록 렌더링

**영역 복제**　반복되는 지형을 한 번에 옮길 수 있도록 두 꼭짓점으로 영역을 선택하고 블록 위치를 상대 좌표로 복사합니다. 붙여넣을 때 기존 블록이 있는 칸은 건너뛰고, 새로 배치한 블록은 한 번에 실행 취소할 수 있도록 묶습니다.

[블록 배치와 영역 선택](Client/Code/CEditor.cpp#L953-L1051)　·　[복사와 붙여넣기](Client/Code/CEditor.cpp#L1103-L1174)

**배치 렌더링**　블록마다 이웃한 여섯 칸을 검사해 다른 블록에 가려진 면을 제외하고, 노출된 면을 한데 모아 그립니다. 쿼드 트리 방식과 비교한 뒤 테스트 맵에서 프레임률이 더 높았던 배치 렌더링을 네트워크 스테이지에 적용했습니다.

[렌더링 방식 선택](Client/Code/CBlockMgr.cpp#L61-L70)　·　[가려진 면 제외](Client/Code/CBlockMgr.cpp#L301-L350)　·　[배치 그리기](Client/Code/CBatchBuffer.cpp#L272-L280)　·　[스테이지 적용](Client/Code/CNetworkStage.cpp#L571-L589)

## 빌드와 실행

1. Windows에서 Visual Studio 2022로 [Frame161.sln](Frame161.sln)을 열고 NuGet 패키지를 복원합니다.
2. `Debug | x64` 구성으로 서버와 클라이언트를 빌드합니다.
3. 별도 게임 리소스를 준비한 뒤 [RunLocal.bat](RunLocal.bat)을 실행합니다. 스크립트는 빌드된 서버와 클라이언트를 차례로 시작합니다.

저장소에는 실행에 필요한 모델과 텍스처가 모두 포함되어 있지 않습니다. 위 시연 영상에서 네 플레이어의 전투 화면을 확인할 수 있습니다.
