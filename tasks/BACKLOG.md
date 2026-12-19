# 후속 후보

착수·우선순위·게임 변경을 승인한 목록이 아니다. C는 담당 문서에서 다룬 쟁점, B는 [관찰 항목 추적](../claude/source-code/docs/TESTING.md#관찰-항목-추적)의 번호다. 실행 요청을 받으면 해당 범위만 ACTIVE로 옮긴다.

| 작업 | 상태와 선행 조건 | 완료 기준 후보 |
|---|---|---|
| 공통 인간형 베이스 | APPROVED 방향 / NOT_STARTED · [DEC-013](../history/decisions/DEC-013.md) | [첫 비교 장면](../design/GRAPHICS.md#첫-비교-장면)에서 사슬꾼과 간수 복장의 동작 공유, 소환점과 관절 변형 확인 |
| 독립 조준과 공격 | [DEC-015](../history/decisions/DEC-015.md) / NOT_STARTED | 제자리 및 후퇴 중 반대편 조준, 좌클릭당 한 타, 길게 누를 때 자동 연타 없음, 도착 강타 선택 확인 |
| 그래픽 비교 시험 | DRAFT · [구현 후보](../technical/ARCHITECTURE.md#그래픽-구현-후보) | [미술 기준](../design/GRAPHICS.md#전투-화면의-미술-방향)에 따라 조명 전후 타격점과 적 전조를 확인하고 감옥에서 철퇴 가림, 발판 높이와 착지 가독성, 지형 수정 비용을 비교해 최종 각도와 렌더링 방식을 결정함 |
| [폭풍 피격과 마무리](../design/COMBAT.md#철퇴-폭풍-피격과-마무리) | DEC-019·[020](../history/decisions/DEC-020.md) APPROVED / NOT_STARTED | 일반 피격 시 피해 적용과 회전 유지, 세 마무리의 단일 발동, 후속 우클릭 해제 중복 방지, 조기 종료와 최대 회전 시간 경계, 대기 만료 전후 재발동과 당기기 영향 확인 |
| [폭풍 중 이동](../design/COMBAT.md#철퇴-폭풍-중-이동) | DEC-018 APPROVED / NOT_STARTED | 직선·대각선에서 회전 중 미세 조정이 가능한지, 종료·취소 시 감속이 남지 않는지 확인 |
| [사슬 연계](../design/COMBAT.md#사슬-연계) | DEC-017 APPROVED / NOT_STARTED | 첫 홀드, 두 번째 탭·홀드 경계와 해제, 대상 소실, 이동 중 네 갈래 입력에서 오발·중복 발동 검사 |
| [승인된 순간이동](#순간이동-결정-순서) | APPROVED 방향 / NOT_STARTED · [C06·09](../design/COMBAT.md)와 [C24](../design/PROGRESSION.md) 대기 | 조준 반대 방향 이동 및 이동 입력 없는 Shift를 지상·공중에서 비교하고 벽·발판·낙사·실패·자원·충전·무적, 도착 강타와 기존 C 계열 및 적 갈고리 독립 검증 |
| 입력과 공격 전환 | 우선순위 원칙 외 미결 · [C07–10·15–16](../design/COMBAT.md), B02–09·13 | 타별 준비·타격·필수/자유 회수와 예약표, 경직·동시 입력·강화 충돌의 결과가 결정됨 |
| 소환 연출과 도트 | 소환 방향 APPROVED / 웹 NOT_STARTED · [C14](../design/PRESENTATION.md) | 원본 파일 대조 후 대기·1·2타 발/소환점·판정·정지·빗나감 검증. 지상 3타·공중·강타는 별도 제작 대상 |
| 재시작과 회귀 신뢰성 | 관찰됨 · B01·14·27 | 모든 재시작 경로의 초기화와 길이가 다른 기록 실패 판정 확인. 사망·재시작·공중·강타·충분한 홀드 장면 추가 검토 |
| 감옥 전투와 보스 | DRAFT · [C21·23·25](../design/STAGES.md)·[C26](../design/SKILLS.md), B16–26 | 적·벽·발판에서 이동 없이도 교전 가능, CC·투척 예외·보스 1페이즈와 클리어 조건 검토. 그로기는 보류 |
| 보상과 성장 | DRAFT · [C17–20·27](../design/AUGMENTS.md)·[C22·24](../design/PROGRESSION.md), B10–12·15 | 엘리트 보상·개봉·해금과 고유 규칙 결정. 과부하·연소·선고·사신의 계약 의존성 및 처형 5 도달 검토 |
| 후속 콘텐츠 | DRAFT · [C28](../design/STAGES.md) | 상점·이벤트·제단·분기, 보조 슬롯, 성장 저장, 성흔 단계, 다음 지역 범위 결정. 분동형 진화 보류 |
| 동료와 서사 | 핵심 사건 APPROVED / 웹 NOT_STARTED · [C29–33](../design/WORLD.md) | 종족·식별 단서·도입·재회·희생의 일관성과 일반 엔딩 정보 노출 점검 |
| 기술 후속 | UNKNOWN · B28–30 | lockfile 버전·배포 대상·Playwright 환경 확인, UI·터치·합성음·튜닝 패널 범위 결정 |

## 순간이동 결정 순서

[혼합 도약과 높이 유지](../design/COMBAT.md#혼합-도약과-공중-순간이동) 검증 후보로 발 구름과 마법진의 동기화를 확인한다. 공중 순간이동이 허용된 각 구간에서 같은 높이의 바닥과 낮은 바닥 위로 각각 이동해 출발 순간과 도착 순간의 발 높이를 같은 월드 좌표계에서 비교한다.

[C04](../design/COMBAT.md#이동과-도착)의 교체 범위는 플레이어 갈고리 이동이다. 아래 순서는 결정 사이의 의존 관계를 보여 준다. 웹 시험만 요청된 경우에는 현행 측면 좌표에서 시험할 범위를 정할 수 있다.

| 먼저 확인할 조건 | 그 결과로 정할 사항 | 영향받는 경로 |
|---|---|---|
| [이동축 C03](../technical/ARCHITECTURE.md) | [C06](../design/COMBAT.md#이동과-도착) 기존 대시 별도 존치 여부, 거리, 벽·발판·낙사와 유효 도착점 | `playerDash`, `physics`, `world` |
| 도착 성공·실패, 지상·공중 구분 | 소모·충전·무적, 공중 속도·점프 횟수, 도착 이벤트 발생 조건 | `chain.updateZip`, `playerSlam.onChainArrive` |
| 도착 이벤트와 입력 가능 시점 | [C07·09·10·15·16](../design/COMBAT.md) 예약 공격과 새 공격 입력, 강타·기존 콤보·강화의 우선순위 | `player.update`, `airMoves.pickSpecialStep`, `inertia.updateBurstInput` |
| 기본 이동 비용과 충전 방식 | [C24 해금](../design/PROGRESSION.md#c24-이동-해금-unknown), [반동·천장 사냥꾼](../design/SKILLS.md), [바람걸음·포획자](../design/AUGMENTS.md)의 계승 범위 | `skills`, `player.onKill`, `hudSlots` |
| 확정된 도착·입력·비용 규칙 | [표현](../design/PRESENTATION.md)과 [회귀 검사](../claude/source-code/docs/TESTING.md)에서 HUD·터치·강타 동작 대조 | C 당기기·결박선·요요 복귀·폭풍 보유 대상·적 갈고리도 별도 검사 |

## 외부 작업 번호

GPT 158–167행의 12월 17일 초기 기록이다. 현재 동기화·진행률은 UNKNOWN이다. CH-01·CB-01은 캐릭터와 이동 방향, AN-01·AN-03은 도트 제작과 태그, AN-02는 키포즈, DEV-01·DEV-02·DEV-03은 Unity 기반·전투 상태·임포트 검토에 대응한다. 나머지 초기 항목은 추정하지 않는다.
