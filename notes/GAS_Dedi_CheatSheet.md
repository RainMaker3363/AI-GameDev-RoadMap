# GAS · 데디 치트시트 (UE 5.8 · Lyra 5.8 기준)

> 0단계 입사 전 스프린트(D1~D9)에서 브레이크포인트 · 로그 · 소스로 확인한 것만 모았다. 근거는 `파일:줄`(Lyra · 엔진 5.8)이고, Lyra 코드는 옮기지 않고 위치만 적는다.
> 회사 프로젝트에서 찾은 답은 여기 적지 않는다. 4번은 질문과 검색어만 둔다.

## 1. 클래스 관계도

```mermaid
flowchart LR
    PC["PlayerController"] -->|"PS의 Owner (RPC 연결)"| PS
    PS["PlayerState<br/>NetUpdateFrequency 100"] --> ASC["AbilitySystemComponent<br/>Mixed"]
    PS --> AS["AttributeSet<br/>HealthSet · CombatSet"]
    ASC -.->|"OwnerActor"| PS
    ASC -.->|"AvatarActor"| Pawn["Pawn (Character)"]
    Pawn --> PawnExt["PawnExtensionComponent<br/>PawnData · Init State"]
    Pawn --> Hero["HeroComponent<br/>입력 바인딩"]
    ASC --> Spec["ActivatableAbilities<br/>(AbilitySpec 목록)"]
    Spec --> GA["GameplayAbility"]
    GA -->|"Apply"| GE["GameplayEffect"]
    GE -->|"Modifier / Execution"| AS
    GE -->|"Cue 태그"| Cue["GameplayCue"]
```

- **ASC는 PlayerState에 있다.** 폰이 죽어도 어빌리티 · 어트리뷰트가 남는다. AttributeSet은 PS 생성자의 서브오브젝트 (`LyraPlayerState.cpp:34-43`)
- **Owner = PS, Avatar = Pawn.** Owner는 복제와 RPC 연결, Avatar는 월드 속 몸. `InitAbilityActorInfo`는 컴포넌트 초기화 때 (Owner, Owner)로 한 번 (`AbilitySystemComponent_Abilities.cpp:84`), 폰 연결 때 다시 (`LyraPawnExtensionComponent.cpp:141-146`). 정확한 호출 횟수 · 순서는 미확정
- **Replication Mode** (`AbilitySystemComponent.h:81-89`): Minimal(최소 정보만, 플레이어용 아님) / Mixed(소유자에게 GE 전체, 남에게 최소) / Full(전부). 플레이어는 Mixed
- **시작 순서:** Experience 결정 · 로드 → 지연 스폰 + `SetPawnData` (`LyraGameMode.cpp:360`) → `FinishSpawning`(BeginPlay) → `PossessedBy` → Init State `Spawned → DataAvailable → DataInitialized → GameplayReady`. 서버는 Controller를, 클라는 PlayerState 복제를 기다린다

## 2. 실행 위치 판별

### 판별 도구

| 알고 싶은 것 | 확인 방법 |
| --- | --- |
| 서버인가 | `HasAuthority()`, `GetNetMode()`. PIE에서는 Outer 체인의 월드 이름 (`UEDPIE_0` = 서버) |
| 내 캐릭터인가 | `IsLocallyControlled()`, `GetLocalRole() == ROLE_AutonomousProxy` |
| 남의 캐릭터인가 | `GetLocalRole() == ROLE_SimulatedProxy` |
| 주의 | `bReplicates`면 어디서 스폰되든 RemoteRole은 SimulatedProxy다. RemoteRole만 보고 "복제 중"이라고 판단하지 않는다 |
| 디버거 | 엔진 코드는 함수 본문 첫 실행 줄에 건다 (런처 엔진은 최적화 빌드). watch는 지역 변수보다 멤버 변수 |

### 어디서 실행되나 (Lyra 기준)

| 동작 | 서버 | 소유 클라 | 다른 클라 | 근거 |
| --- | --- | --- | --- | --- |
| 어빌리티 부여 `GiveAbility` | O | - | - | `AbilitySystemComponent_Abilities.cpp:301` (권한 없으면 거부) |
| `InitAbilityActorInfo` | O | O | O | `LyraPawnExtensionComponent.cpp:141-146` |
| 입력 바인딩 | - | O | - | `Pawn.cpp:512` (로컬 PC만 InputComponent 생성), `LyraHeroComponent.cpp:171` |
| 어빌리티 활성화 (LocalPredicted) | 확정 · 거부 | 먼저 실행 → `ServerTryActivateAbility` | - | 기본 정책 `LyraGameplayAbility.cpp:41`. 컴포넌트 RPC는 소유 액터(PS → PC) 연결 사용 (`ActorComponent.cpp:1261-1274`) |
| 어빌리티 목록 복제 | - | O | - | `COND_ReplayOrOwner` (`AbilitySystemComponent.cpp:1861-1862`) |
| Instant GE 실행 (데미지) | O | - | - | 예측 안 하는 Instant (`AbilitySystemComponent.cpp:1158-1161`) |
| Health 복제 | - | O | O | `COND_None` (`LyraHealthSet.cpp:34`) |
| 사망 | `GameplayEvent.Death` | `OnRep_DeathState` | `OnRep_DeathState` | `LyraHealthComponent.cpp:148-166`, `:190` |
| GameplayCue | 멀티캐스트 발송 (데디는 재생 억제) | 재생 (예측 Cue는 먼저) | 재생 | `GameplayCueManager.cpp:178-183` |
| 히트 판정 | TargetData 수신, 재판정 없음 | 트레이스 → `ServerSetReplicatedTargetData` | - | `LyraGameplayAbility_RangedWeapon.cpp:489`, `:495` (`bIsTargetDataValid = true`) |
| 탄약 차감 | O | - | - | `LyraAbilityCost_ItemTagStack.cpp:44` |
| 히트 마커 | `ClientConfirmTargetData` 전송 | 서버 확인 후 표시 | - | `LyraWeaponStateComponent.cpp:66-105` |
| 점프 이동 | `FLAG_JumpPressed`로 재현 | `Jump()` | 이동 복제 | GAS가 아니라 CMC (`CharacterMovementComponent.cpp:13411`) |

### 예측 요약

- **예측 키:** 클라가 만들고, 만든 연결에만 값이 실린다 (`GameplayPrediction.cpp:115-130`)
- **성공:** 복제 상태가 키를 따라잡으면(CaughtUp) 클라의 예측 GE를 지우고 서버 GE로 대체 (`GameplayEffect.cpp:4510-4532`)
- **실패:** `ClientActivateAbilityFailed` → 어빌리티 종료, 예측 GE 제거. 단발 Cue(총구 화염)는 롤백되지 않는다
- **예측하는 것:** 어빌리티 활성화, GE의 Modifier · 태그 변경, Cue, 몽타주, 이동(CMC). **안 하는 것:** Execution, GE 제거, 주기 효과 (`GameplayPrediction.h:35-49`)

## 3. 디버그 명령

| 명령 | 용도 | 메모 |
| --- | --- | --- |
| `showdebug abilitysystem` | 내 ASC의 태그 · 어빌리티 · GE · 어트리뷰트 | 페이지 넘김 `AbilitySystem.Debug.NextCategory` (`AbilitySystemComponent.cpp:2513`) |
| `'` (Gameplay Debugger) → Abilities 넘패드 번호 | 서버 값과 로컬 값 비교 | `Shift+1~4` = 태그 / 어빌리티 / 이펙트 / 어트리뷰트. 노랑 = 양쪽, 하늘 = 서버만, 초록 = 로컬만, 보라 = 분리 (`GameplayDebuggerCategory_Abilities.cpp:27-30`). 예측 GE는 초록으로 시작 |
| `Net PktLag=200`, `Net PktLoss=5` | 지연 · 손실 | 명령을 친 쪽이 **보내는** 패킷만 늦춘다 (`NetConnection.cpp:2666`). 끝나면 0으로 |
| `AbilitySystem.DenyClientActivations N` | 다음 N번의 클라 활성화를 서버가 거부 | 서버 로그 없음, 클라 `ClientActivateAbilityFailed` 로그만 (`AbilitySystemComponent_Abilities.cpp:2058-2063`, `:2295`). 모든 클라의 활성화가 카운트를 소비 |
| `AbilitySystem.DisplayGameplayCues 1` | Cue 이벤트를 월드에 텍스트로 | `GameplayCueManager.cpp:42` |
| `Log LogAbilitySystem Verbose` | 부여 · 활성화 · 거부 로그 | 거부 사유는 `Rejecting ClientActivation ... failed: <태그>` |
| `Log LogGameplayTasks VeryVerbose` | AbilityTask 시작 · 종료 | 소유 어빌리티가 먼저 끝나면 Ended 로그가 안 찍힌다 |
| `NetTrace.SetTraceVerbosity 1` → `Trace.File` → `Trace.Stop` | Networking Insights 트레이스 | `NetTraceInternal.cpp:936`, `TraceAuxiliary.cpp:1846`. 명령줄은 `-NetTrace=1` |

- **PIE 데디:** Net Mode = Play As Client, 플레이어 2명, 게임플레이 맵에서 실행 (Lyra 프론트엔드 맵은 Standalone 강제). Run Under One Process면 cvar는 서버 · 클라가 공유한다
- **로그 해석 전에:** 그 로그를 찍는 코드의 조건(`if`, 호출 경로)부터 확인한다

## 4. 새 프로젝트 코드에서 먼저 볼 곳

| # | 질문 | 검색어 | Lyra의 답 |
| --- | --- | --- | --- |
| 1 | ASC는 어디에 있나? Replication Mode는? | `AbilitySystemComponent>(`, `SetReplicationMode` | PS, Mixed |
| 2 | 어빌리티를 어떻게 부여하나? | `GiveAbility`, `AbilitySet` | PawnData의 AbilitySet (`LyraPlayerState.cpp:203`), GameFeature 액션 (`GameFeatureAction_AddAbilities.cpp:219`), 장비 (`LyraEquipmentManagerComponent.cpp:93`) |
| 3 | 태그 체계는? | `UE_DEFINE_GAMEPLAY_TAG`, `DefaultGameplayTags.ini`, `TagRelationship` | 네이티브 태그 (`LyraGameplayTags.cpp`), `InputTag.*` → 어빌리티, TagRelationshipMapping으로 Block · Cancel |
| 4 | 예측은 어디까지? | `NetExecutionPolicy`, `ServerOnly`, `ServerSetReplicatedTargetData` | 기본 LocalPredicted, 히트는 클라 신뢰 |
| 5 | 데미지는 어떤 경로로? | `UGameplayEffectExecutionCalculation`, `PostGameplayEffectExecute` | `LyraDamageExecution` → `LyraHealthSet`(Damage 메타 어트리뷰트) → `LyraHealthComponent` |
| 6 | 자주 쓰는 AbilityTask는? | `UAbilityTask_`, `PlayMontageAndWait`, `WaitGameplayEvent` | `WaitInputRelease`(점프), `WaitGameplayEvent`(상시 어빌리티) |
| 7 | GameplayCue 구성은? | `GameplayCueNotifyPaths`, `UGameplayCueNotify_`, `GameplayCueManager` | 경로 2개 (`DefaultGame.ini:20-21`), `LoadUpfront`, Burst(Static) · Looping(Actor) |
| + | 리플리케이션 방식은? | `ReplicationDriverClassName`, `ReplicationGraph`, `Iris` | RepGraph 꺼짐 (`DefaultGame.ini:237` `bDisableReplicationGraph=True`), Iris 0 |

## 5. 미확정 → GasDediSample에서 확인

- 세션 1 (ASC 초기화): `InitAbilityActorInfo` 호출 횟수 · 순서, `OnRep_ActivateAbilities`가 내 PS에서만 불리는지, 지연 스폰 시점의 BeginPlay · Controller 값
- 세션 2 (데미지 GE): Cue를 어빌리티에서 직접 쏘는 경로, GE 에셋 설정, 거부된 공격의 데미지 여부
- 세션 3 (스킬 · 지연): 입력 처리의 실행 위치, AbilityTask 종료 경로, 쿨다운 GE 색 변화, Insights 트레이스
