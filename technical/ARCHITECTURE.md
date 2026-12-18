# 웹 프로토타입 아키텍처

## 실행 기준과 C02·C03

[실행 안내](../claude/source-code/README.md)에서 웹판 루트로 진입한다. `index.html` → `src/main.js` → Canvas 2D, ES 모듈과 Vite 조합이다. 버전은 `package.json`에서 `vite.config.js`가 주입한다. Phaser·Arcade Physics·`constants.js` 지시는 T01 상단의 과거 전제다. 현재 소스는 자체 물리와 JSON을 쓴다.

**C02 UNKNOWN** D03은 본 제작 때 웹 유지·Godot·Unity 등을 검토한다. GPT 16행의 Unity 2.5D는 목표 후보이며 엔진 선정·이식 착수 승인은 확인되지 않았다. **C03 DRAFT** 측면 도트와 점프·발판을 유지하는 방법, 쿼터뷰 선호와 이동축의 결합을 정해야 한다. 기존 좌표계와 충돌을 이식 규격으로 확정하지 않는다.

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
