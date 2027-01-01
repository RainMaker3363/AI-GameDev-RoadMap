# 인계 문서 (HANDOFF)

> 새 Claude 대화나 Claude Code 세션이 이 자기계발 프로젝트를 이어받을 때 **가장 먼저 읽는 문서**.
> 진행 상황이 바뀌면 "4. 현재 상태"만 갱신한다. 나머지는 결정이 바뀔 때만 고친다.

마지막 갱신: 2027-01-01

## 1. 나는 누구인가

- 7년차 클라이언트 게임 프로그래머 (언리얼 4년, 유니티 3년)
- 이전 프로젝트 (UE 5.6, 4년, C++ 서버가 별도로 분리된 구조)
  - CommonUI 기반 공용 UI 프레임워크: 팀원(프로그래머, UI 디자이너)이 유지보수하기 쉽게, 파편화 방지, 게임패드 포커싱 기능 제공
  - 인게임 콘텐츠: 환경설정, 채팅, 친구, 파티, 염색, 코스튬, 메인 페이지 등
- **2026-12-07 새 언리얼 프로젝트 입사.** GAS와 데디케이티드 서버를 쓰는 프로젝트이고, 둘 다 실무 경험은 처음이다
- 지인 조언: "Lyra 프로젝트 구조를 보고 GAS와 데디 예시를 파악해 봐라"
- 실제 코드 작업은 Claude Code로 한다

## 2. 목표

- **24주 뒤:** "AI를 지휘해 UI · 전투 · 네트워크를 넘나드는 언리얼 제너럴리스트"임을 GitHub와 노션으로 증명할 수 있는 상태
- **입사 전(단기):** 입사 첫날 회사 코드의 GAS · 리플리케이션 코드를 읽고, 브레이크포인트와 디버그 명령으로 추적할 수 있는 상태
- **관심 분야:** MCP 서버 직접 만들기, LLM 기본 원리, 생성형 에셋 프로토타이핑

## 3. 확정된 결정

| 항목 | 결정 |
| --- | --- |
| 일정 | 시작 11/26, 입사 12/7(3주차 시작). 새 PC가 11/25에 도착해 준비 구간은 11/25~27. 3주차 이후는 주차 기준 |
| 시간 | 입사 전 하루 2~3시간 → 입사 후 주 3~4시간 → 2단계부터 주 6~8시간 |
| 엔진 | **UE 5.8** (회사 프로젝트 버전, 런처 엔진). 5.9 · 6 전환 가능성 있음 → 회사 버전을 따라간다 (SETUP_GUIDE.md 9번) |
| 작업 경로 | `C:/GameDev` (C: 단일 드라이브). 엔진은 `C:/GameDev/Engines/UE_<버전>` |
| 툴체인 | VS 2026 + MSVC 14.50 고정 (5.8에서 14.51 문제 회피). SETUP_GUIDE.md 1-3 |
| 0단계 | 입사 전 D1~D9는 Lyra **읽기 · 추적**만. 직접 만드는 미니 프로젝트(GasDediSample)는 입사 후 3~4주차 |
| 1단계 | LLM 원리만. 회사 온보딩 항목은 로드맵에서 뺐다 |
| 대표작 | 2단계 "AI가 따르는 CommonUI 프레임워크" + 커스텀 MCP 툴 + 규칙 준수율 수치 |
| 기록 | 세션마다 Claude Code가 `devlog/`에 세션 로그 → 주차 끝에 노션 주간 일지 1건. 세션마다 노션에 쓰지 않는다. 주간 정리는 Claude 프로젝트 채팅이 노션 커넥터로 "언리얼 × AI 개발 일지" DB에 초안(상태 = 초안)을 만든다 (NOTION_GUIDE.md 4번) |
| 개인 게임 | 필로티 · 소격처는 로드맵과 분리한다. 로컬 `C:/GameDev/Games/`, 비공개 레포, 노션 "개인 게임 프로젝트"(별도 비공개 페이지). 기획 원본은 로컬 md |
| 공개 | GitHub 공개 레포 + 노션 공개 페이지. 면접 답변 · 이력서는 노션 비공개 영역 |
| 회사 정보 | 회사 코드 · 에셋 · 내부 정보는 레포, 노션, 외부 AI 어디에도 넣지 않는다 |
| Lyra | 교재로만 쓴다. 공개 레포에는 Lyra 패턴을 참고해 직접 작성한 코드만 |
| 원본 | GitHub `RainMaker3363/AI-GameDev-RoadMap` 레포(로컬 `Roadmap/ai-gamedev-roadmap`)가 원본. Claude 프로젝트 지식 파일은 그 사본 |

## 4. 현재 상태

- **단계 / 위치:** 1단계 6주차 (12/28~1/3, 생성 원리와 환각). 5주차(토큰과 컨텍스트)는 노션 학습 노트만 남음. 0단계 GasDediSample 완료(`v0.1-stage0`). LLMLab 세션 1 (12/21) 완료: 레포 세팅 · 실험 1(토큰 수) · 1-b(세션 시작 비용). 세션 2 (12/22) 완료: 컨텍스트 정리 · 실험 2(압축 전후 규칙 준수). 12/23 내 결론(컨텍스트) 작성, 12/27 API 키 · 레포 세팅, 12/28 실험 3(Claude 토큰 수 실측) · 내 결론(토큰), 12/29 6주차 실험 1(temperature 비교 · 환각), 12/30 실험 2(헤더 발췌를 함께 넣기) · 내 결론, 12/31 7주차 첫 항목(메시지 호출), 1/1 둘째 항목(스트리밍)을 앞당겨 완료. ROADMAP 6주차 체크 3개, 남은 것은 AI 실패 노트
- **0단계 기록:** GasDediSample 세션 1 (12/7) · 세션 2 (12/8) · 세션 3a (12/9, 3을 앞당겨 나눔) · 세션 3b (12/10) · 세션 3c (12/11) · 세션 4a (12/12) · 세션 4b 1부 (12/13, 머리 위 체력 바) · 세션 4b 2부 (12/14, README · 공개) 완료 → GasDediSample 미니 프로젝트 완료. 4주차 필수 3개 체크 완료 · `v0.1-stage0` 태그. 세션 4c (12/18, 선택: 마나 코스트 · REPNOTIFY 확인) 완료. 다음은 0단계 회고 · README 배운 점 · GIF (12/20까지). 2주차는 12/6 완료 (D8 건너뜀)
- **설치 완료 (11/26 Claude Code가 명령으로 점검):**
  - UE 5.8.4 런처 엔진 → `C:/GameDev/Engines/UE_5.8` (엔진 소스 · 디버깅 심볼 확인)
  - VS 2026 Community 18.12.1 + MSVC 14.50 (14.52도 설치돼 있지만 UBT는 14.50.35740 선택. 첫 빌드 로그로 확인). "Unreal Engine 설치 관리자" 구성 요소는 런처 실행 중 1603 오류로 빼고 설치
  - Git 2.56.1, Git LFS 3.8.1, Git 전역 설정 완료 (noreply 이메일, longpaths, defaultBranch main, lfs install), LongPathsEnabled 1
  - Python 3.13.17, VS Code 1.148
  - Rider (공식 설치 파일). RiderLink는 엔진이 아니라 프로젝트(`Plugins/Developer/RiderLink`)에 설치됨 → Lyra `.gitignore`로 제외
  - 노션 "언리얼 × AI 개발 일지"(메인 + DB 4개 + 1주차 일지 초안)와 "개인 게임 프로젝트" 페이지 생성 (비공개 초안, 사용자 보고)
- **확인 필요:**
  - Claude Code CLI가 PATH에 없음 (데스크톱 앱으로 사용 중). 필요하면 SETUP_GUIDE.md 1-5
  - 11/26 13:47에 Lyra rules DLL이 .NET 11을 참조하게 된 원인 미확인 (devlog W01)
- **다음 할 일:**
  1. 6주차 (LLMLab, devlog W06): 노션에 5주차 학습 노트 · 6주차 AI 실패 노트 올리기 → ROADMAP 체크. (선택) 정답이 든 발췌에 "없음" 문장을 넣어도 맞히는지 확인(유료 5회, 최대 $0.0091). (선택) 5주차 실험 2 반복(규칙 여러 개 · 압축 여러 번). 다음은 7주차: 토큰 사용량으로 비용 계산 · 프롬프트 캐싱 (사용자가 코드를 직접 쓰고 Claude Code는 뼈대와 가이드를 준비). ROADMAP 7주차 "Python으로 메시지 호출" · "스트리밍 응답 받아보기"는 확인 완료를 받은 뒤 체크
  2. (남은 0단계 정리) README 배운 점 · GIF, 0단계 회고. 나머지 선택 항목은 devlog W04 "다음" 참고
  3. 미확정 항목:
     - 세션 1에서 확인됨 (GasDediSample 기준, devlog W03): D3 P1 (비지연 스폰이라 BeginPlay 시점 Controller · PS가 None), D4 P1 (같은 PS의 Init 순서. 서버: InitializeComponent → PossessedBy / 클라: InitializeComponent → OnRep_OwningActor → OnRep_PlayerState)
     - 세션 2에서 확인됨 (devlog W03): D4 P5 (`OnRep_ActivateAbilities`가 클라마다 1번, 펼친 건은 자기 PS. 남의 PS에서 안 걸린 것은 횟수로 추정)
     - 세션 3a에서 확인됨 (devlog W03): ServerOnly여도 클라가 `CanActivateAbility`(AbilitySystemComponent_Abilities.cpp:1663)로 쿨다운 태그를 먼저 검사해 RPC 없이 실패(:1673). Duration GE의 Modifier는 CurrentValue만 바꾸고 `PostGameplayEffectExecute`를 부르지 않음
     - 세션 3b에서 확인됨 (devlog W03): AttributeBased Magnitude는 Backing Attribute가 비면 캡처 실패로 크기 0(경고만), Stack Limit 0 = 무제한, 한계에서 재적용은 Deny Overflow가 꺼져 있으면 스택 유지 · 받아들임(GameplayEffect.cpp:3704, :4254), `COND_OwnerOnly` 어트리뷰트는 소유 클라에만 OnRep
     - 세션 3c에서 확인됨 (devlog W03): LocalPredicted는 클라 · 서버가 같은 예측 키(`[N/0]`, ServerOnly는 `[Srv: N]`). PktLag 200에서 클라 실행 +0ms · 서버 실행 약 +210ms, 데미지는 예측 키를 안 넘겨 체력은 왕복 후 반영. 예측 쿨다운 GE가 클라 연타를 막고, 서버 거절(`DenyClientActivations`) 시 롤백. `NetEmulation.*`은 프로세스 전역에 남아 이후 생성되는 모든 넷 드라이버에 적용
     - 세션 4a에서 확인됨 (devlog W03): 클라에서 `CreateHUD` 시점에 PS가 None이라 순서 B(`OnRep_PlayerState` → `InitAbilityActorInfoFromPlayerState`)로 HUD 연결. 어트리뷰트 델리게이트는 `GAMEPLAYATTRIBUTE_REPNOTIFY` 안에서 브로드캐스트(GameplayEffect.cpp:3791)되어 HUD 로그가 OnRep 로그보다 먼저 찍힘. 예측 쿨다운 GE 태그로 HUD `Count=1`이 서버 실행보다 먼저 뜸. CommonUI 활성 위젯이 `GetDesiredInputConfig`를 비워 두면 Menu · NoCapture가 적용되어 카메라 입력이 막힘(UIActionRouterTypes.cpp:1708-1716, :684-688). 에디터에서는 포커스를 가진 뷰포트에만 적용(:1687-1691)
     - 세션 4a 새 미확인: Menu 모드였는데 커서가 안 보인 원인, HUD의 Not Hit-Testable 설정이 필요한지, 순서 A(PC `CreateHUD`)로 연결되는 경우가 있는지, PktLag 200 · `DenyClientActivations` 조건에서 HUD 확인
     - 세션 4b 1부에서 확인됨 (devlog W03): 머리 위 바는 4건 모두 위젯이 먼저 · ASC가 나중이라 OnRep_PlayerState 경로로 연결. `InitWidget`은 `IsRunningDedicatedServer()`만 보는데 PIE 단일 프로세스에서는 false(CoreMisc.h:146-152) → 연결은 `GetNetMode()`로 거름. 액터 이름은 월드마다 다름(서버 C_1 = 클라 2의 C_0)
     - 세션 4b 1부 새 미확인: PIE 서버 월드에서 위젯이 실제로 만들어지는지(WidgetComponent.cpp:1761), BeginPlay 경로로 연결되는 경우(PS가 먼저 도착), 내 머리 위 바 숨김 여부, 클라 1에서 남의 캐릭터 연결이 95ms 늦은 이유
     - 세션 4b 2부에서 확인됨 (devlog W04): 공개 전 점검에서 커밋 작성자 · 이력 전체에 개인 정보 0건, 절대 경로는 `CLAUDE.md` 3곳만 있어 일반화. GitHub Mermaid는 LR 배치면 README 기본 폭에서 글자를 읽을 수 없어 TB로 변경
     - 세션 4c에서 확인됨 (devlog W04): 예측 Instant GE는 클라에서 Current만 바꾸고(`GameplayPrediction.h:119-126`), 서버 확인 시 예측 제거 → OnRep → `SetBaseAttributeValueFromReplication` 되감기 → 재집계 순서(1ms 안). OnRep 안에서 읽은 Current는 예측 제거 후 재집계 값이라 서버가 보낸 값과 다를 수 있음. OnChanged의 비교 대상은 받기 직전 로컬 값(`RepLayout.cpp:3374-3387`)이라 마나 코스트에서는 Base가 달라 OnChanged여도 OnRep이 옴. `REPNOTIFY_Always`의 근거는 `GameplayPrediction.h:127`. `Net.LogSkippedRepNotifies`는 `FAutoConsoleVariable`이 전역 int와 연결되지 않아 로그가 찍히지 않음(`RepLayout.cpp:71-72`)
     - 세션 4c 새 미확인: Duration GE 예측처럼 로컬 값이 서버 값과 완전히 같아질 때 OnChanged면 OnRep이 빠지는지(실행 C), 예측 제거가 OnRep보다 먼저 도는 콜스택, 실행 B 바이너리가 OnChanged였는지 직접 확인(`RepLayout.cpp:3385`의 `Parent.RepNotifyCondition`)
     - 세션 1 새 미확인: 클라에 있는 남의 PS ASC도 같은 순서인지, Network Emulation으로 PS · 캐릭터 도착 순서를 뒤집는 실험
     - 세션 2 새 미확인: `showdebug abilitysystem`이 NextDebugTarget을 따라가는지, overlaps 14가 컴포넌트 수인지 (둘 다 추측)
     - 세션 3c 이후: D5 Q1 · 점프 종료 · D6 Cue 경로 · D8 쿨다운 GE 색 · Insights · 쿨다운 중 서버 측 재검사 경로 · 스택 지속 시간 갱신을 시간으로 확인 · Stack Refresh · Expiration 기본값(동작으로만 추정) · 첫 예측 실행 12ms 원인 · 예측 키 번호가 PIE 재실행에도 이어지는 이유
  4. 입사 첫 주 확인 항목 메모: 회사 프로젝트의 리플리케이션 방식 (기본 NetDriver / ReplicationGraph / Iris) — Lyra는 RepGraph 꺼짐, Iris 0. 히트 판정 서버 검증 방식 — Lyra는 클라 신뢰 (`bIsTargetDataValid = true`). 치트시트 4번 "먼저 볼 곳" 참고 (`notes/GAS_Dedi_CheatSheet.md`)
- **완료한 산출물:** 로드맵 레포 https://github.com/RainMaker3363/AI-GameDev-RoadMap (첫 커밋 0ea4584), Lyra 로컬 Git (0412ca7), Lyra 빌드(Development · DebugGame Editor), PIE 데디(서버 1 + 클라 2) 확인, GitHub 프로필 README, Claude 프로젝트 컨텍스트를 GitHub 연동으로 교체 (11/27), D1 복제 · RPC 실험 (Lyra `exp/replication-basics` 2a2788f, 11/28), D2 역할 실험 (3623c13, 11/29), D3 Lyra 시작 흐름 추적 (11/30, 코드 변경 없음), D4 ASC 소유 구조 · AbilitySet 부여 경로 추적 (12/1, 코드 변경 없음), D5 입력 → 어빌리티 · AbilityTask · TagRelationshipMapping 추적 (12/2, 코드 변경 없음), D6 데미지 경로 · GameplayCue 추적 (12/3, 코드 변경 없음), D7 예측 키 · TargetData 흐름 실험 (12/4, 코드 변경 없음), D9 GAS · 데디 치트시트 `notes/GAS_Dedi_CheatSheet.md` · W02 AI 실패 6건 정리 (12/6), GasDediSample 레포 https://github.com/RainMaker3363/GasDediSample (main · w03/asc-setup push 완료. main 44d1a96: Third Person 템플릿 · Variant 제거 · GAS 모듈 / `w03/asc-setup` 73b6f7c: PS에 ASC · AttributeSet 뼈대), 로드맵 bf3cae6 (SETUP_GUIDE 5번 · CLAUDE_GasDediSample 갱신) (12/6), GasDediSample 세션 1 (12/7): `w03/asc-setup` ff034dd ASC InitAbilityActorInfo 연결 · 8381e7e 로그 접두어 `GetDebugStringForWorld` (push 완료), 로드맵 fa5be98 (devlog W03), GasDediSample 세션 2 (12/8): `w03/basic-attack` 13ff6c1 기본 공격 어빌리티(ServerOnly) · AbilitySet · 데미지 GE, PIE 데디에서 서버 Health 100 → 90 → 80과 양쪽 클라 OnRep_Health 일치 확인. main에 `w03/asc-setup` · `w03/basic-attack` fast-forward 머지 후 push 완료 (main 13ff6c1), 로드맵 b432edc (devlog W03), GasDediSample 세션 3a (12/9): `w03/input-cooldown` 4bed0c5 InputConfig · InputTag 입력 연결(LMB 기본 공격 · Q 강타) · 강타(GE_Damage_Slam -30, GE_Cooldown_Slam 3초). PIE 데디에서 쿨다운 중 클라 차단(FailureTags = Cooldown.Attack.Slam)과 양쪽 클라 Health 일치 확인. main fast-forward 머지 후 push 완료 (main 4bed0c5), 로드맵 969ccf2 (devlog W03), GasDediSample 세션 3b (12/10): `w03/battle-cry` 0679430 AttackPower(COND_OwnerOnly) · 전투 함성(SelfBuff, GE_Buff_BattleCry 5초 +20 · 스택 한계 2, E키) · 강타 데미지 AttributeBased -(AttackPower + 30). PIE 데디에서 -30 → -50 → -70, 만료 시 복귀, AttackPower OnRep은 소유 클라만 확인. main fast-forward 머지 후 push 완료 (main 0679430), 로드맵 7d72e62 (devlog W03), GasDediSample 세션 3c (12/11): `w03/local-predicted` 44e950a 강타 LocalPredicted · 예측 키 · 시각 로그. PIE 데디에서 예측 키 일치, 지연 200ms 반응 비교, 예측 쿨다운 · 거절 롤백 확인. main fast-forward 머지 후 push 완료 (main 44e950a), 로드맵 7b379cc (devlog W03), GasDediSample 세션 4a (12/12): `w03/hud` ee534cc CommonUI HUD (레이어 스택 · 체력 바 · 강타 쿨다운, HUD 입력 모드 Game). PIE 데디에서 피격 클라 체력 바 감소, 예측 쿨다운 표시 · Ready 복귀, 두 클라 카메라 회전 확인. main fast-forward 머지 후 push 완료 (main ee534cc), 로드맵 3942060 (devlog W03), GasDediSample 세션 4b 1부 (12/13): `w03/overhead-health` 6d80ea4 머리 위 체력 바 (WidgetComponent Screen, 모든 캐릭터 ASC 연결, 데디는 NetMode로 제외). PIE 데디에서 A 화면의 B 바 감소 확인 → 완성 장면 1. main fast-forward 머지 후 push 완료 (main 6d80ea4), 로드맵 d076c50 (devlog W03), GasDediSample 세션 4b 2부 (12/14): `w04/readme` eef8140 README (완성 장면 · 구조도 · 실행 위치 표 · AI 활용 방식) · CLAUDE.md 절대 경로 일반화, 1f307d3 구조도 TB. main fast-forward 머지 후 push, 레포 공개 전환 (사용자, API visibility public 확인). 로드맵 1956ef6 (CLAUDE_GasDediSample 사본) · 174f2ba (devlog W04), 12/15: README 점프 추가 c13f1c1, 태그 v0.1-stage0, 머지된 작업 브랜치 9개 로컬 · 원격 삭제, 로드맵 e395fc2 (ROADMAP 4주차 체크) · 3f5d16c (HANDOFF), GasDediSample 세션 4c (12/18): `w04/mana-cost` b3b3efc 강타 마나 코스트(GE_Cost_Slam Mana -10) · Mana 예측 확인 로그 · 복제 주석 정리. PIE 데디에서 Always · OnChanged 모두 클라 1 · 2 OnRep 수신과 최종값 서버 일치 확인. main fast-forward 머지 후 push 완료 (main b3b3efc), 로드맵 355f2ff (devlog W04 12/15 · 12/18), LLMLab 레포 https://github.com/RainMaker3363/LLMLab (12/21): 29c337b `[Init] LLMLab` 레포 세팅 · w05 실험 1 · 1-b, 3b30144 컨텍스트 정리 · 실험 2 (12/22), 87de334 내 결론 · 압축 절약량 (12/23), c6009b5 API 키 설정 · 공용 클라이언트 (12/27 작업, 12/28 커밋), e9c6a70 실험 3 Claude 토큰 수 (12/28), 1fbfaf4 6주차 실험 1 temperature 비교 (12/29), 8f79ddb 6주차 실험 2 헤더 발췌 비교 (12/30), 2d290a1 7주차 메시지 호출 (12/31), 5df71d1 7주차 스트리밍 (1/1), push 완료
- **막힌 점 / 결정 대기:** IDE 주력(Rider 추천)은 아직 확정 전
- **최근 AI 실패에서 생긴 규칙:** Lyra `CLAUDE.md`에 4줄 (엔진 브레이크포인트는 본문 줄, watch는 멤버 변수 · UEDPIE 구분, RemoteRole만으로 복제 판단 금지, 엔진 표준 호출 순서 먼저 확인), 공통 `CLAUDE.md`에 2줄 (출력 의미는 조건 먼저 확인, 추측 전 확인 값 제시). 12/7: Lyra 규칙 4줄 중 "UEDPIE 구분"을 "패키지 이름 기준 + 로그는 GetDebugStringForWorld"로 수정 (W03 AI 실패 2건)

## 5. 파일 지도

| 파일 | 역할 | 주로 쓰는 곳 |
| --- | --- | --- |
| HANDOFF.md | 이 문서. 맥락 + 현재 상태 | 둘 다 (가장 먼저) |
| PROJECT_INSTRUCTIONS.md | Claude 프로젝트 "지침"에 붙여 넣을 내용 | Claude 프로젝트 |
| ROADMAP.md | 24주 계획, 주차 · D 라벨별 체크리스트, 코스 설명 | 둘 다 (필요한 주차만) |
| SETUP_GUIDE.md | 설치 가이드, 폴더 구조, Git, Lyra · 미니 프로젝트 세팅, 엔진 업그레이드 대응 | Claude Code |
| NOTION_GUIDE.md | 노션 구조, DB 속성, 주간 일지 템플릿 | 둘 다 (주간 정리 때) |
| CLAUDE_Lyra.md | Lyra 폴더에 `CLAUDE.md`로 넣는 규칙 (0단계 1~2주차) | Claude Code |
| CLAUDE_GasDediSample.md | 미니 프로젝트에 `CLAUDE.md`로 넣는 규칙 (0단계 3주차~) | Claude Code |
| CLAUDE.md (레포 루트) | 로드맵 레포에서 Claude Code가 따르는 규칙 | Claude Code |
| CLAUDE_GameDev.md | `C:/GameDev/CLAUDE.md`(공통 규칙)의 원본 | Claude Code |
| devlog/W01.md ... | 세션 로그 (레포에만 존재) | Claude Code가 작성 |
| notes/GAS_Dedi_CheatSheet.md | 0단계 산출물. GAS · 데디 치트시트 (Lyra 기준, 회사 정보 없음) | 둘 다 |

- 같은 내용의 Claude 문서 "AI 활용 제너럴리스트 로드맵"(https://claude.ai/artifact/98AcLan6u1ZeUGA7S1uy5D)은 보기용이다. 내용이 다르면 **ROADMAP.md가 기준**이다.

## 6. 동기화 규칙 (Claude 프로젝트 ↔ Claude Code)

같은 파일을 두 곳에서 보되, 고치는 곳은 하나(레포)로 둔다.

```
Claude Code (로컬 레포 수정) ── push ──▶ GitHub AI-GameDev-RoadMap ── Sync ──▶ Claude 프로젝트 '개인 개발'
Claude 프로젝트 (계획 변경)  ── 바뀐 md 받기 ──▶ 로컬 레포에 반영 ── push ──▶ (위와 동일)
```

1. **레포 생성 전:** 이 파일들을 Claude 프로젝트에 직접 업로드해서 쓴다.
2. **레포 생성 후:** 프로젝트 지식에서 직접 올린 파일을 지우고, "+" → GitHub로 `AI-GameDev-RoadMap` 레포의 md 파일과 `devlog/`를 추가한다. 이후 푸시할 때마다 프로젝트에서 **Sync**를 누른다 (자동 동기화 아님).
3. Claude Code는 레포 파일을 직접 고친다: 체크박스, `devlog/`, 이 문서의 "4. 현재 상태".
4. Claude 프로젝트 대화에서 계획을 바꾸면, 바뀐 md 파일 전체를 받아 레포에 덮어쓰고 커밋한다.
5. 주차 끝 주간 정리 때 "4. 현재 상태"를 갱신한다. 이 문서가 최신이면 어느 쪽에서 새 대화를 열어도 바로 이어진다.

## 7. 새 대화 시작 문구

**Claude 프로젝트에서:**
```
HANDOFF.md 기준으로 이어서 하자. 지금 <주차/D 라벨>이고, <오늘 하고 싶은 것>.
```

**Claude Code에서 (Lyra 폴더 또는 미니 프로젝트):**
```
@HANDOFF.md 와 @ROADMAP.md 의 <D 라벨 또는 주차> 보고 오늘 할 일 계획부터 보여줘.
```
