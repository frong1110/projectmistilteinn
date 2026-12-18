# 분야별 목차

[핵심](CORE.md) · [상태](STATE.md) · [진행 중](../tasks/ACTIVE.md) · [후속 후보](../tasks/BACKLOG.md)

아래 경로는 [웹판 src](../claude/source-code/src/) 기준이다. 파일명은 확장자 `.js`를 생략했다. C 번호는 1차 감사의 쟁점 ID다. 제목과 심볼로 필요한 절만 읽는다.

| 찾는 것 | 담당 문서와 검색어 | 구현 진입점 |
|---|---|---|
| X, Shift, C, 버퍼, 경직, 캔슬 | [전투](../design/COMBAT.md) 입력과 전환 C07·15 | input, controls, touch, player.update, playerWeapon.updateAttack |
| 순간이동, 반동, 강타, 콤보 | [전투](../design/COMBAT.md) 이동과 도착 C04·06·09 | playerDash, chain.updateZip, playerSlam.onChainArrive, airMoves |
| 공중, 강화, 판정, 히트스톱 | [전투](../design/COMBAT.md) 관성·공중 C08·10–13·16 | inertia, attackTiming, combat, data/player.json |
| 브레이브 슬릿, 감기, 팽팽한 줄, 요요, 폭풍 | [스킬](../design/SKILLS.md) C01·05·26 | bindChains, bindPull, yoyo, flailStorm, data/skills.json |
| 공명, 고유, 흡혈, 저주, 포획자 | [증강](../design/AUGMENTS.md) C17–20·27 | skills.computeStats, tags, tagEffects, status, data/augments.json |
| 갈래, 보상, 해금, 진화, 별가루 | [성장](../design/PROGRESSION.md) C22·24 | run, chest, skills.branchChoices, data/difficulty.json |
| 감옥, 방, 엘리트, 그로기, 보스 | [스테이지](../design/STAGES.md) C21·23·25·28 | random, world, enemy, *AI, shield, data/levels/, data/enemies.json |
| 성흔, 모루, 엔딩과 공개 순서 | [세계관·스포일러](../design/WORLD.md) C29–33 | 서사 구현 미확인 |
| 도트, Aseprite, F21, HUD, 음향 | [표현](../design/PRESENTATION.md) C14 | playerWeapon, effects, hudSlots, audio, data/game.json |
| Canvas, Unity, 카메라, 모듈, 빌드 | [아키텍처](../technical/ARCHITECTURE.md) C02·03 | main, gameState, data/index |

## 검증과 과거 기록

- [구현표](../claude/source-code/docs/IMPLEMENTED.md)에서 영향을 받는 심볼을 찾고 [검사표](../claude/source-code/docs/TESTING.md)에서 해당 절을 확인한다.
- D01–D13, T01–T06, G01–G63은 [원문 대응표](../history/sessions/IMPORT.md), B01–B30은 [관찰 기록](../history/sessions/AUDIT.md)에 있다. 1차 보고의 선택지 B1–B10과 관찰 ID는 다르다.
- [결정 근거](../history/decisions/BASELINE.md) · [폐기·대체 범위](../history/deprecated/README.md) · [웹판 변경 이력](../claude/source-code/CHANGELOG.md). 조사할 때만 연다.
