# 분야별 목차

[핵심](CORE.md) · [상태](STATE.md) · [진행 중](../tasks/ACTIVE.md) · [후속 후보](../tasks/BACKLOG.md)

아래 경로는 [웹판 src](../claude/source-code/src/) 기준이다. 파일명은 확장자 `.js`를 생략했다. C 번호는 1차 감사의 쟁점 ID다. 제목과 심볼로 필요한 절만 읽는다.

| 찾는 것 | 담당 문서와 검색어 | 구현 진입점 |
|---|---|---|
| 우클릭, Space, 요요 투척, 띄우기, 내리찍기, 철퇴 폭풍 | [사슬 연계](../design/COMBAT.md#사슬-연계) · [DEC-017](../history/decisions/DEC-017.md) · [폭풍 중 이동](../design/COMBAT.md#철퇴-폭풍-중-이동) · [슈퍼아머·마무리·재사용 대기시간](../design/COMBAT.md#철퇴-폭풍-피격과-마무리) | 본 제작 전 · 웹 비교 player, chain, flailStorm |
| WASD, 좌클릭, 360° 조준, 웹 X, Shift, C, 버퍼, 경직, 캔슬 | [본 제작 조작](../design/COMBAT.md#본-제작-조작) · [DEC-015](../history/decisions/DEC-015.md) · C07·13·15 | input, controls, touch, player.update, playerWeapon.updateAttack |
| 순간이동, 반동, 강타, 콤보 | [전투](../design/COMBAT.md) 이동과 도착 C04·06·09 | playerDash, chain.updateZip, playerSlam.onChainArrive, airMoves |
| 공중, 강화, 판정, 히트스톱 | [전투](../design/COMBAT.md) 관성·공중 C08·10–13·16 | inertia, attackTiming, combat, data/player.json |
| 브레이브 슬릿, 감기, 팽팽한 줄, 요요, 폭풍 | [스킬](../design/SKILLS.md) C01·05·26 | bindChains, bindPull, yoyo, flailStorm, data/skills.json |
| 공명, 고유, 흡혈, 저주, 포획자 | [증강](../design/AUGMENTS.md) C17–20·27 | skills.computeStats, tags, tagEffects, status, data/augments.json |
| 갈래, 보상, 해금, 진화, 별가루 | [성장](../design/PROGRESSION.md) C22·24 | run, chest, skills.branchChoices, data/difficulty.json |
| 감옥, 방, 엘리트, 그로기, 보스 | [스테이지](../design/STAGES.md) C21·23·25·28 | random, world, enemy, *AI, shield, data/levels/, data/enemies.json |
| 성흔, 모루, 엔딩과 공개 순서 | [세계관·스포일러](../design/WORLD.md) C29–33 | 서사 구현 미확인 |
| B안, C안, 조명, 감옥 콘셉트 | [미술 기준](../design/GRAPHICS.md#전투-화면의-미술-방향) · [DEC-014](../history/decisions/DEC-014.md) | 본 제작 전 |
| 3D 베이스, 리깅, 픽셀화, 조명, 가림 | [그래픽 설계](../design/GRAPHICS.md) · [DEC-013](../history/decisions/DEC-013.md) | 본 제작 전 |
| 도트, Aseprite, F21, HUD, 음향 | [표현](../design/PRESENTATION.md) C14 | playerWeapon, effects, hudSlots, audio, data/game.json |
| MonoGame, 자체 엔진, Canvas, 카메라, 그래픽 구현 | [아키텍처](../technical/ARCHITECTURE.md) C02·03 | main, gameState, data/index |

## 주요 기획과 웹 구현 대조

기획 열은 담당 명세의 승인 범위, 웹 열은 [0.9.1 구현표의 사용 경로](../claude/source-code/docs/IMPLEMENTED.md#사용-경로) 기준이다. 표와 다른 동작을 발견하면 해당 명세와 실제 코드를 먼저 대조한다.

| 대상 | 기획 | 웹 | 확인 심볼 |
|---|---|---|---|
| [C04 플레이어 갈고리 이동](../design/COMBAT.md#이동과-도착) | DEPRECATED | IMPLEMENTED · 시험 트리 | `chain.updateZip` |
| [C04 순간이동](../design/COMBAT.md#이동과-도착) | APPROVED · [C06 혼합 도약과 높이 유지](../design/COMBAT.md#혼합-도약과-공중-순간이동) [DEC-011](../history/decisions/DEC-011.md) · [Shift 방향 DEC-016](../design/COMBAT.md#순간이동-방향) · 나머지 조건 DRAFT | NOT_STARTED | 교체 대상 `playerDash.useDash` |
| [C04 도착 후 선택 강타](../design/COMBAT.md#이동과-도착) | APPROVED · 연계 우선순위 C09 UNKNOWN | IMPLEMENTED · 사슬 대시 도착 시 | `playerSlam.onChainArrive` → `airMoves.pickSpecialStep` |
| [C11 강화 소비 단계](../design/COMBAT.md#관성-및-강화) | UNKNOWN | IMPLEMENTED · 분동 1단계부터 | `inertia.updateBurstInput` |
| [C05 마법진 소환](../design/SKILLS.md#사슬꾼) | APPROVED | NOT_STARTED | 기존 그리기 `playerWeapon.drawChainWhip` |
| [C14 신규 도트와 판정 연동](../design/PRESENTATION.md#에셋-확인-상태) | DRAFT | NOT_STARTED | 기존 판정 `playerWeapon.attackHitTest` |
| [C24 정식 이동 해금](../design/PROGRESSION.md#c24-이동-해금-unknown) | UNKNOWN | NOT_STARTED | `skills.branchChoices` |

## 검증과 과거 기록

- [구현표](../claude/source-code/docs/IMPLEMENTED.md)에서 영향을 받는 심볼을 찾고 [검사표](../claude/source-code/docs/TESTING.md)에서 해당 절을 확인한다.
- [관찰 항목 추적](../claude/source-code/docs/TESTING.md#관찰-항목-추적)에서 B 번호별 처리 상태를 확인한다. 1차 보고의 선택지 B1–B10과 관찰 ID B01–B30은 별개다.

과거 자료는 아래 질문이 남을 때만 해당 항목을 연다.

| 확인할 질문 | 찾아갈 기록 |
|---|---|
| 무엇을 왜 승인했는가? | [결정 근거](../history/decisions/BASELINE.md) · [DEC-012 본 제작 엔진](../history/decisions/DEC-012.md) |
| 어떤 조건에서 재현했는가? | [최초 관찰 기록](../history/sessions/AUDIT.md) B 번호 |
| 원문은 어디에 있는가? | [원문 대응표](../history/sessions/IMPORT.md) D01–D13, T01–T06, G01–G63 |
| 구안 중 무엇이 유지되는가? | [폐기·대체 범위](../history/deprecated/README.md) |
| 어느 웹 버전에서 바뀌었는가? | [웹판 변경 이력](../claude/source-code/CHANGELOG.md) |
