# 본 제작 엔진과 웹 프로토타입

## 실행 기준과 C02·C03

[실행 안내](../claude/source-code/README.md)에서 웹판 루트로 진입한다. `index.html` → `src/main.js` → Canvas 2D, ES 모듈과 Vite 조합이다. 버전은 `package.json`에서 `vite.config.js`가 주입한다. Phaser·Arcade Physics·`constants.js` 지시는 T01 상단의 과거 전제다. 현재 소스는 자체 물리와 JSON을 쓴다.

**C02 APPROVED · [DEC-012](../history/decisions/DEC-012.md)** 본 제작은 MonoGame 프레임워크 위에 미스틸테인 전용 엔진을 구축한다. 브라우저 플레이는 사지방에서의 단기 테스트 용도로 한정한다. 아래 프레임·상태 및 모듈 설명은 기존 웹판에 해당한다.

### 전투 시점

**C03 APPROVED · [DEC-015](../history/decisions/DEC-015.md)** 벨트스크롤에 가까운 고정 방향 직교 카메라로 수평선에서 25~30° 내려다본다. 좌우와 깊이 방향으로 바닥을 이동하며 점프 높이는 독립적으로 처리한다. [이동과 조준](../design/COMBAT.md#본-제작-조작)은 서로 독립적이다.

### 그래픽 구현 후보

캐릭터의 공통 원본과 [출력 비교](../design/GRAPHICS.md#캐릭터-출력-비교)는 지형 선택과 독립적이다. 아래 도트는 화면에 보이는 표현을 뜻한다.

**DRAFT** 범위 안의 최종 각도와 지형 구현 방식은 비교 후 정한다. 세 후보 모두 같은 높이·깊이 정보를 전투 판정에 사용할 수 있다.

| 후보 | 감옥 한 방 제작 방식 | 검토할 비용 |
|---|---|---|
| A · 2D 투영 | 바닥·발판을 도트로 그린다. 월드 좌표를 화면에 투영해 캐릭터와 사슬 조각의 표시 순서를 정한다. | 철창 앞뒤로 사슬이 걸칠 때 이미지 분할과 가림 예외 |
| B · 단순 3D 지형과 도트 | 바닥·단상·벽만 단순한 입체로 만들고 픽셀 텍스처를 입힌다. 고정 직교 카메라에서 도트 캐릭터와 소품을 배치한다. | 발 위치와 지형 접점, 반투명 잔상 정렬, 카메라 이동 시 픽셀 떨림 |
| C · 상세 3D 배경과 도트 | 철창·계단·광맥까지 모델링하고 광원과 그림자를 적용한다. | 모델과 재질 제작, 조명 아래 도트 색상 유지, 전경 가림 처리 |

**비교 제안** 같은 카메라와 공격 데이터를 사용한다. 철창 옆에서 휘두른 철퇴의 끝과 실제 피격 위치, 단상에서 낮은 바닥 위로 [공중 순간이동](../design/COMBAT.md#혼합-도약과-공중-순간이동)한 직후의 발과 그림자, 회전 내려찍기의 착지점을 비교한다. 단상 높이를 바꿀 때 필요한 편집 작업도 기록한다.

## 프레임과 상태

[main.js](../claude/source-code/src/main.js)의 `frame`은 누적 시간에서 `GAME.fixedStep`(1/120초)을 소비하며 `update`를 반복한 뒤 렌더링한다. 화면 프레임, 시뮬레이션 틱, Aseprite 프레임 길이는 서로 다르다.

1. 히트스톱 중에는 남은 시간만 줄이고 입력을 지우지 않는다. [공유 상태 S](../claude/source-code/src/gameState.js)의 메뉴·배너·게임 오버·정보·트리·선택 모드는 각자 처리한 뒤 반환한다.
2. 플레이 중 `player.update` → 적 업데이트 → 결박 집결 → 태그 → 투사체 → `resolveCombat` 순서로 처리한다. F1 같은 도트 프레임 표기는 이 실행 순서와 별개다.
3. 상자와 방 클리어 확인 뒤 HP와 모드로 사망을 판단한다. 사망과 개봉·문 접촉이 겹치는 경우를 별도 시험한다. 연결선·효과·낙사·카메라 처리 후 입력을 비운다.

## 변경 경계

| 영역 | 진입점과 주의사항 |
|---|---|
| 입력 | `controls.js`가 키를 정의하고 `touch.js`가 가상 입력을 보낸다. `input.js`의 물리·가상 눌림, 최초 누름, 뗌과 `endFrame`을 구분한다. |
| 플레이어 | `player.js`의 Player에 `mixin.js`로 PlayerWeapon·PlayerDash·PlayerSlam·PlayerAir·PlayerInertia를 결합한다. Shift와 C는 별도 Chain 인스턴스다. 이동 교체가 당기기·투척까지 바꾸지 않게 한다. |
| 판정 | `playerWeapon.attackHitTest`가 궤적과 끝부분을 판단한다. `combat.resolveCombat`은 직접 적중과 충격파 등을 나눈다. `Enemy.takeHit`의 공격 ID·방패와 `takeShare`의 차이를 확인한다. |
| 제어 | `bindChains`의 전이 훅, `bindPull`의 선·집결, `yoyo`와 `flailStorm`의 비행·그룹이 적의 상태를 공유한다. |
| 적 | `enemy.js`의 AI_TYPES가 charger·ranged·melee·exploder·executioner를 연결한다. 철갑 간수는 근접 AI와 `shield.js` 조합이다. 상태는 `status.js`, 공명은 `tags.js` 이벤트와 `tagEffects.js` 훅을 확인한다. |
| 월드 | `world.js`가 문자와 스폰을 읽고 `physics.js`가 축별 타일·일방향 충돌을 처리한다. `run.loadMap`은 적 배열의 참조를 유지한다. `random.stageRoomPlan`은 난수 함수를 주입할 수 있다. |
| 진행과 UI | `screens`·`run`이 모드를 전환한다. `chest`·`skills`가 후보와 효과를 계산한다. `menuUI`·`skillUI`·`tagUI`·`statusUI`·`hud`·`hudSlots`가 표시하고 `effects`·`audio`가 피드백을 담당한다. |

## 데이터와 단위

[데이터 진입점](../claude/source-code/src/data/index.js)은 JSON 7개와 맵 텍스트 10개를 연결한다. `game.json`의 단계 구성, 맵 문자, UI 경로도 함께 살핀다. 밸런스 값은 해당 JSON에서 관리한다. 그리기 오프셋·논리 상수는 구분한다.

- 스킬·증강의 `stat` 경로와 `set/add/mul` 연산을 기본값에 적용한다. `SkillTree.computeStats` → `applySkills` → `player.stats` 순서다. 능력 적용 후 원시 PLAYER만 읽으면 보정이 누락된다.
- 스킬 피해의 기준 단위는 `chainWeapon.combo[0].damage`를 바탕으로 한 `player.chainDamage`다. 배수 필드와 직접 타격 수치, 최대 체력 비율, 처형 문턱을 섞지 않는다. 소수 피해는 표시와 계산을 구분한다.
- 테스트 전용 `window.__game`은 개발 서버에서만 노출된다. [검사표](../claude/source-code/docs/TESTING.md)를 따른다. 원본의 배포 경로나 PR 버전 관례는 자동 실행 지시가 아니다.
