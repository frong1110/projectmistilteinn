# 현재 상태

## 기준과 범위

- 2026-12-18 인계 자료를 통합했다. 웹판 0.9.1의 기준은 `projectmistilteinn@f10b439`다. 가져온 시점의 `claude/source-code` 트리는 `newgame@5f376df`와 동일했다. 이후 문서 변경과 실행 파일 변경을 구분한다.
- [웹 구현표](../claude/source-code/docs/IMPLEMENTED.md)에서 일반 런, 시험 전용 기능, 미구현 영역을 구별한다. 사슬 대시 도착으로 전방 강타가 발동한다. 승인된 플레이어 순간이동과 새 소환 연출은 이 웹판에 없다.
- Unity 프로젝트·플레이 빌드, 새 도트 원본·임포트, 외부 작업 보드 동기화는 확인되지 않았다. 루트 `src/`와 `assets/`는 현재 실행 경로가 아니다.
- 첫 감사에서 모듈 단위로 재시작 후 관성 잔존, 경직 중 공격·점프 예약, 회귀 비교기의 길이 오류를 재현했다. [검증 기록](../history/sessions/AUDIT.md) 참조. 수정 및 전체 플레이 검증은 하지 않았다.

- 2026-12-19 · [DEC-011](../history/decisions/DEC-011.md)의 이동 기획을 반영했다. 웹판 구현 및 도약 에셋 제작은 이번 변경에 포함되지 않는다.

- 2026-12-19 · [본 제작 엔진 선정](../history/decisions/DEC-012.md) 완료. 자체 엔진 구현은 NOT_STARTED. [지형 구현 후보](../technical/ARCHITECTURE.md#그래픽-구현-후보)는 검토 중이다.

- 2026-12-19 · [DEC-013](../history/decisions/DEC-013.md) 공통 인간형 베이스 채택. 모델 제작과 [출력 비교](../design/GRAPHICS.md#첫-비교-장면)는 NOT_STARTED.

- 2026-12-19 · [DEC-014](../history/decisions/DEC-014.md) 미술 방향 확정. B·C 참조 이미지 보존. 엔진 적용은 NOT_STARTED.

## 작업 경계

문서 체계를 구축했다. 게임 구현에 착수한 작업은 없다. [후속 후보](../tasks/BACKLOG.md)의 결정 대기 항목은 승인 전까지 유지한다.
