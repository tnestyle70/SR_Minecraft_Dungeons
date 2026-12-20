# 마인크래프트 던전스 모작 | 반복 지형을 한 번에 편집하고 그렸습니다

**C++ · DirectX 9 · Winsock**　|　2026.03–04　|　4인 팀 프로젝트　|　**홍건보** · 팀장

블록을 하나씩 놓고 그리면 넓은 지형을 만들수록 편집 횟수와 그리기 호출이 늘어납니다. 에디터에서는 영역을 통째로 복제하고, 네트워크 스테이지에서는 외부로 드러난 면을 한 버퍼에 모아 그렸습니다. 4인 레이드 서버와 보스 전투, 맵 에디터와 블록 렌더링을 담당했습니다. 팀장으로서 일정을 조율하고 팀원들의 변경 사항을 검토·병합했습니다.

[프로젝트 영상](https://geonbo-game-client.kind-bead-3249.chatgpt.site/#minecraft) · [노션 포트폴리오](https://shy-scorpio-3d0.notion.site/43bb8c3c75e281b8b791cdfcb9bf6da3) · [기술소개서 PDF](https://geonbo-game-client.kind-bead-3249.chatgpt.site/media/presentation.pdf) · [코드리뷰서 PDF](https://geonbo-game-client.kind-bead-3249.chatgpt.site/media/code-review.pdf)

**목차**　[보스 동기화](#네-화면에서-보스가-같은-대상을-추적합니다) · [미션 보상](#보스-처치와-미션-보상) · [맵 편집과 렌더링](#맵-에디터와-블록-렌더링) · [빌드와 실행](#빌드와-실행)

**노션 코드 리뷰**　[08 최적화와 프로파일링](https://shy-scorpio-3d0.notion.site/43cb8c3c75e28177b247dea9c3e149d7)

[**4인 팀 시연 영상**](https://www.youtube.com/watch?v=_jZ2N-c03jY)

[![네 플레이어의 화면으로 보는 엔더 드래곤 레이드](https://raw.githubusercontent.com/tnestyle70/Winters_Engine/main/docs/media/dungeons_dragon_4split.gif)](https://www.youtube.com/watch?v=_jZ2N-c03jY)

## 네 화면에서 보스가 같은 대상을 추적합니다

보스가 가장 가까운 플레이어를 추적할 때 각 클라이언트가 받은 위치의 시점이 다르면 서로 다른 대상을 고를 수 있습니다. 서버가 공격 대상을 한 번 정하고 대상 ID와 보스의 이동 방향, 행동 상태를 함께 전송해 네 화면에 같은 판단을 반영했습니다.

| 단계 | 처리 내용 | 코드 |
| --- | --- | --- |
| 접속 | Winsock을 초기화하고 TCP 소켓을 연결 대기 상태로 설정합니다. | [서버 초기화](Server/CServer.cpp#L33-L77) |
| 대상 선정 | 드래곤의 위치를 기준으로 추적할 플레이어를 정하고 행동 상태를 전환합니다. | [서버 게임 루프](Server/CGameLoop.cpp#L142-L216) |
| 상태 전송 | 위치와 방향, 체력, 대상 ID, 현재 동작과 경과 시간을 한 패킷에 담아 전송합니다. | [드래곤 상태 패킷](Server/CGameLoop.cpp#L218-L238) |
| 화면 반영 | 클라이언트가 수신한 상태를 적용하고 같은 갱신을 두 번 처리하지 않도록 표시합니다. | [클라이언트 상태 반영](Client/Code/CEnderDragon.cpp#L1544-L1570) |

## 보스 처치와 미션 보상

플레이어가 보스를 처치하면 미션 완료를 알리고 보상을 지급해야 합니다. 보상 종류가 늘 때마다 보스 코드를 고치는 일을 줄이기 위해 완료 판정과 후속 처리를 분리했습니다.

드래곤의 사망 처리가 시작되면 `MISSION_COMPLETE` 이벤트를 한 번 발행합니다. HUD와 인벤토리가 같은 이벤트를 각각 구독합니다. HUD는 처치 수와 미션 완료 표시를 갱신하고, 인벤토리는 아티팩트 수를 하나 늘립니다.

[처치 이벤트 발행](Client/Code/CEnderDragon.cpp#L131-L151)　·　[HUD 갱신](Client/Code/CHUD.cpp#L77-L90)　·　[보상 지급](Client/Code/CInventoryMgr.cpp#L108-L115)

## 맵 에디터와 블록 렌더링

**영역 복제**　반복되는 지형을 한 번에 옮길 수 있도록 두 꼭짓점으로 영역을 선택하고 블록 위치를 상대 좌표로 복사합니다. 붙여넣을 때 기존 블록이 있는 칸은 건너뛰고, 새로 배치한 블록은 한 번에 실행 취소할 수 있도록 묶습니다.

[블록 배치와 영역 선택](Client/Code/CEditor.cpp#L953-L1051)　·　[복사와 붙여넣기](Client/Code/CEditor.cpp#L1103-L1174)

### 맞닿은 블록의 내부 면을 제외하고 한 번에 그리기

블록으로 채운 지형에서 이웃한 두 블록이 맞닿은 면은 플레이어에게 보이지 않습니다. 네트워크 스테이지에서는 이 면을 제외한 뒤 남은 면을 한 버퍼에 모읍니다. 각 블록에서 여섯 방향으로 이웃을 찾고, 해당 위치가 비었을 때만 면을 남깁니다. 블록 두 개가 맞닿으면 양쪽에서 한 면씩 빠집니다.

~~~cpp
for (int f = 0; f < CBatchBuffer::FACE_END; ++f)
{
    BlockPos neighbor = {
        pos.x + s_NeighborDir[f].x,
        pos.y + s_NeighborDir[f].y,
        pos.z + s_NeighborDir[f].z
    };
    vecFaceVisible.push_back(!HasBlock(neighbor));
}
~~~

로컬 맵 Stage3.dat의 서로 다른 좌표 2,211개에 모두 블록이 있고 추가 편집이 없다고 가정했습니다. 이웃한 블록이 4,289쌍이므로 지형에 필요한 면은 2,211 × 6 − 4,289 × 2 = 4,688개입니다. 맵 좌표에서 계산한 수치입니다. 정점과 인덱스 버퍼가 준비되면 이 지형을 그리는 데 한 번의 호출이 필요합니다.

[렌더링 방식 선택](Client/Code/CBlockMgr.cpp#L61-L70)　·　[가려진 면 제외](Client/Code/CBlockMgr.cpp#L301-L350)　·　[배치 그리기](Client/Code/CBatchBuffer.cpp#L272-L280)　·　[스테이지 적용](Client/Code/CNetworkStage.cpp#L571-L589)

### 쿼드트리의 구역 분할 검증

카메라 밖의 지형을 구역 단위로 건너뛰려면 블록이 실제 위치에 맞는 구역에 들어가야 합니다. [레드스톤 스테이지](Client/Code/CRedStone.cpp#L226-L228)는 같은 맵에서 쿼드트리를 선택합니다. [구역을 나누는 코드](Client/Code/CBlockMgr.cpp#L140-L178)는 블록의 [Get_Pos()](Client/Header/CBlock.h#L20-L39)가 돌려주는 좌표를 사용합니다.

[시야 검사](Client/Code/CBlockMgr.cpp#L275-L289)는 구역을 감싼 상자의 꼭짓점 여덟 개가 모두 같은 평면 바깥에 있을 때만 그 구역을 제외합니다. 경계에 걸친 구역은 일부 불필요한 블록까지 그릴 수 있지만, 화면에 보이는 블록이 통째로 빠지지 않습니다.

[일반 블록 생성 코드](Client/Code/CBlock.cpp#L42-L53)는 그릴 위치를 Transform에 전달하지만 Get_Pos()가 읽는 m_vPos에는 대입하지 않습니다. 이 맵의 일반 블록은 분할할 때 모두 원점으로 읽혀 같은 구역에 모입니다.

기존 테스트 맵에서는 프레임률을 비교해 네트워크 스테이지에 배치 방식을 택했지만, 블록이 한 구역에 모인 상태에서는 구역별로 시야 밖 블록을 거르는 효과를 검증할 수 없습니다. 이번 소스와 맵 검토에서는 프레임 시간을 측정하지 않았습니다.

## 빌드와 실행

1. Windows에서 Visual Studio 2022로 [Frame161.sln](Frame161.sln)을 열고 NuGet 패키지를 복원합니다.
2. `Debug | x64` 구성으로 서버와 클라이언트를 빌드합니다.
3. 별도 게임 리소스를 준비한 뒤 [RunLocal.bat](RunLocal.bat)을 실행합니다. 스크립트는 빌드된 서버와 클라이언트를 차례로 시작합니다.

저장소에는 실행에 필요한 모델과 텍스처가 모두 포함되어 있지 않습니다. 위 시연 영상에서 네 플레이어의 전투 화면을 확인할 수 있습니다.
