# S1 — Unreal Engine · IOCP 멀티플레이 프로젝트

외부 **Windows C++ IOCP 게임 서버**와 통신하는 **Unreal Engine 5.8 C++ 클라이언트**입니다.

서버 권위 기반 Terra A–D 기본 공격·Q 스킬, Dusk 몬스터, 포션 드랍·획득·사용, 인벤토리와 4개 퀵슬롯을 연결한 포트폴리오 프로젝트입니다. 전투·아이템 결과는 외부 서버가 결정하며, 클라이언트는 입력·예측 모션·결과 표현을 담당합니다.

## 관련 프로젝트

- [GameOpsAgent — 게임 서버 이상 대응 AI Agent](https://github.com/Gilssom/GameOpsAgent): 확정 이벤트 기반 이상 탐지, LangGraph 역할별 조사, 규칙 PDF 검색, VLM 화면 분석, 관리자 대응, Airflow ETL
- [GameServer — C++ IOCP 게임 서버](https://github.com/Gilssom/GameServer)

게임 클라이언트, 게임 서버, Agent는 별도 저장소입니다. 이 저장소를 복제하면 다른 구성 요소까지 함께 설치되는 것은 아닙니다.

## 소스 전용 저장소

2026-10-08 결정에 따라 **Content 폴더는 GitHub에 업로드하지 않습니다.** 외부에서 가져온 에셋뿐 아니라 프로젝트에서 제작·수정한 Blueprint, AnimBP, 몽타주, 맵, 입력 에셋, 위젯도 제외합니다.

| 포함 | 제외 |
|---|---|
| C++ 소스, Config, 프로젝트 플러그인 소스, 스크립트, 문서, `S1.uproject` | Content, 빌드 결과물, 캐시, 로그, SaveGame, 로컬 자격 증명, DB 백업 |

로컬 에셋을 삭제하는 정책은 아닙니다. 게임 서버와 DB는 별도이며 서브모듈로 포함하지 않습니다.

**Git 복제만으로 플레이 가능한 프로젝트가 복원되지는 않습니다.** 대응하는 로컬 Content를 별도로 복원하고 `/Game` 경로를 유지해야 합니다. 원본 에셋 팩을 다시 가져오는 것만으로 수정한 S1 Blueprint·맵·위젯이 복구되지는 않습니다. 이 저장소는 전체 에셋 백업이 아닙니다.

## 로컬에서 사용하는 콘텐츠 — 재배포하지 않음

| 콘텐츠 / 로컬 경로 | 용도 |
|---|---|
| Paragon Terra — `/Game/ParagonTerra` | 전사 캐릭터, 이동, A–D/Q 모션, 타격 표현 |
| Paragon Minions — `/Game/ParagonMinions` | Dusk 근접 미니언 |
| SwordTrailVFX — `/Game/SwordTrailVFX/VFX/NS_Trail_14` | A–D/Q Niagara Trail, 포트폴리오 사용 가능 여부 사용자 확인 |
| LootSet — `/Game/LootSet/Meshes/Potions/potion_large02` | 포션 드랍 메시 |
| DrapEffet — `/Game/DrapEffet/VFX/NE_drop_effects01` | 드랍 이펙트 |
| VFX_StatusEffect01 — `/Game/VFX_StatusEffect01/FXS/FXS_healing000` | 회복 이펙트 |
| `/Game/_Resources/Rair_Potion` | 인벤토리·퀵슬롯 아이콘 |
| ARPG_Halberd — `/Game/ARPG_Halberd` | 가져온 후보 에셋, 현재 장착 무기는 아님 |
| Elderboom Village — `/Game/ElderboomVillage` | 마을 환경, 원본 맵을 유지하고 VillageMap을 플레이용 사본으로 사용 |
| `/Game/Blueprints`, `/Game/S1`, `/Game/Maps` | 게임플레이·애니메이션·입력·UI, Lobby/Loading/Main/Village 맵 |

그 밖에 MedievalClassicUI, MaterialFunctionCollection, Characters, LevelPrototyping 등이 로컬에 있습니다. 폴더가 존재한다는 사실만으로 실제 플레이에서 사용 중이라고 판단하지 않습니다.

정확한 의존성, 사용 중·후보 구분, 출처·라이선스 관련 기록은 [에셋 목록](Docs/CurrentAssetRegistry.md)을 확인하세요. 목록 기재는 에셋 재배포 권한을 뜻하지 않습니다. 각 원본 배포처에서 해당 라이선스에 따라 확보해야 합니다. UE5_RPG는 읽기 전용 참조 프로젝트이며 이 저장소로 복사하지 않습니다.

## 빌드 준비

- Unreal Engine **5.8**, Win64, C++20
- `BuildSettingsVersion.V7`
- `S1.uproject`에서 프로젝트 파일을 생성한 뒤 **S1Editor / Win64 / Development** 빌드
- 실제 플레이·쿠킹 전 대응하는 Content 복원

Protobuf 헤더와 필요한 Win64 `libprotobuf.lib` 약 16.3MiB가 포함돼 있습니다. 이 라이브러리는 일반 Git 바이너리이며 Content용 LFS 에셋이 아닙니다.

`S1NavigationTools` 소스가 포함돼 있으므로 해당 DLL/PDB도 다시 빌드해야 합니다. `S1.uproject`에 등록된 엔진 플러그인은 일치하는 엔진 설치에 존재해야 합니다.

서버의 정본 프로토콜, DB, 내비게이션 Export 데이터는 별도로 관리합니다. **생성된 Protobuf 파일은 직접 수정하지 않습니다.**

## 버전별 검증 기록

아래는 기록된 버전의 검증 결과입니다. GitHub 문서 수정이나 저장소 등록이 최신 빌드의 재검증을 뜻하지는 않습니다.

### 인벤토리 선행 버전

게임·에디터 빌드, 자동 검사 20개, Windows 패키징을 통과했습니다. 사용자가 PIE 화면·조작을 확인했으며 당시 UI 스타일링은 후속 작업으로 남겼습니다.

이 결과만으로 전체 복원, DB 복구, 패키지 2계정 인수를 검증했다고 주장하지 않습니다.

### 마을 입장 버전 — 2026-10-21

최초 로그인과 재접속은 서버 지역 계약 버전 1에 따라 **Lobby → Loading → Village**로 진행합니다. 대응하는 외부 서버·프로토콜과 신뢰할 수 있는 마을 Export를 별도로 배포해야 하며, 지원하지 않는 구버전 클라이언트·서버 조합은 입장을 거부합니다.

**이 날짜의 버전에서는** MainMap 전투를 보존하되 지역 이동 포털과 마지막 위치 재접속 복원을 구현하지 않았습니다. 이 설명은 해당 시점의 기록이며 이후 로컬 개발 상태와 구분합니다.

해당 버전은 게임·에디터 빌드, 자동 검사 40개, Windows Development 패키징을 통과했습니다. 기존 GameplayCue 경로 경고 1개가 남아 있었습니다.

사용자는 2인 PIE 마을 체크리스트를 확인했습니다. 이후 패키지에서 Main HUD 누락이 발견됐고, 수정 패키지는 MainHUD·Minimap·Currency·QuestTracker·Journal을 명시적으로 쿠킹했습니다. 사용자는 수정본의 HUD·퀘스트 표시 및 대화 중 숨김·복귀도 별도로 확인했습니다.

## 관련 문서

- [마을 입장 구현·검증 기록](Docs/VillageEntryContract_2026-10-21.md)
- [Git 관리 안내](Docs/GitManagement.md)
- [인벤토리 Widget Blueprint](Docs/InventoryWidgetBlueprint.md)
- [복구·운영 로드맵](Docs/RecoveryAndOperationsRoadmap_2026-10-07.md)

개발 과정에서 AI 코딩 도구를 활용했습니다. 교육·참조 기반 코드와 본인이 확장한 구현 범위는 개별 문서와 변경 이력에 맞춰 설명합니다.

