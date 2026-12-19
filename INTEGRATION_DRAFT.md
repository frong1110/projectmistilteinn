# Project Mistilteinn · 승인 규칙 통합 초안
2026-12-18 KST · 제작진 검토용 · 결말 포함

[PR #6](https://github.com/frong1110/projectmistilteinn/pull/6) 병합본 `af1ba7342fd93a16eae31d016ed35398cc54fc6f`을 기준으로 삼았다. [인계 당시의 빈 파일 기록](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L17) 이후 [CORE](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/memory/CORE.md) · [INDEX](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/memory/INDEX.md) · [STATE](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/memory/STATE.md) · [ACTIVE](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/tasks/ACTIVE.md) · [BACKLOG](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/tasks/BACKLOG.md)에 내용이 들어갔다. 이 문서는 기존 명세를 검토하기 위한 발췌본이다. 원본과 기존 담당 문서는 유지한다.

[저장소 지침](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/AGENTS.md) §3과 [결정 기록](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/decisions/BASELINE.md)에 따라 [원문 대응표](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/sessions/IMPORT.md)의 승인 19건만 1절에 넣었다. G는 인계 항목, D는 Claude 원문, C는 설계 쟁점, DEC는 결정 번호다. 승인 근거는 인계서에 기록된 사용자 지정과 확정 문구다. 별도 대화 원본은 확인하지 않았다. 기획 승인은 구현 착수나 세부 수치 승인을 포함하지 않는다.

## 1. 승인 규칙 19건 · APPROVED


### 주인공과 소환

|원문|승인 범위|결정|
|---|---|---|
|[G01](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L38)|사슬꾼 한 명의 전투 완성도에 집중한다.|DEC-001|
|[G02](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L38)|팔을 들어 주황색 브레이브 슬릿을 발광시키고 전방 마법진에서 사슬 철퇴를 소환해 조작한다.|DEC-007|
|[G03](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L38)|책은 대기·연출에 쓸 수 있다. 공격마다 펼칠 필요는 없다.|DEC-007|

### 전투와 입력

|원문|승인 범위|결정|
|---|---|---|
|[G04](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L39)|이동 없이도 기본 철퇴 공격을 쓸 수 있다.|DEC-002|
|[G05](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L39)|플레이어가 지형이나 적에 갈고리를 걸고 날아가던 이동을 순간이동으로 바꾼다.|DEC-002|
|[G06](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L39)|C로 적 당기기, 결박선, 투척, 사형집행인의 갈고리는 유지한다.|DEC-002|
|[G07](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L40)|X를 한 번 누를 때마다 한 타를 입력한다.|DEC-004|
|[G08](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L40)|지상 3타는 내려찍기로 마무리한다.|DEC-004|
|[G09](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L40)|공중 3타는 앞으로 한 바퀴 회전해 내려찍고 착지한다.|DEC-005|
|[G10](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L40)|순간이동 도착 후 공격 여부를 선택한다. 도착 전용 공격은 전방 강타다.|DEC-005|
|[G11](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L40)|철퇴 끝을 맞히도록 거리를 조절하는 재미와 타격감을 지킨다.|DEC-004|
|[G23](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L70)|동시에 들어온 입력에는 우선순위를 둔다. 승인 범위는 이 원칙까지다.|DEC-004|

### 본편

|원문|승인 범위|결정|
|---|---|---|
|[G37](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L112)|초반부터 동료가 주인공을 돕는다.|DEC-009|
|[G38](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L112)|별의 화신과의 전투에서 동료가 희생된다.|DEC-009|

### 고난도 공개와 다른 세계

|원문|승인 범위|결정|
|---|---|---|
|[G39](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L113)|여러 세계에서 신을 죽일 단 하나의 개체를 선별한다.|DEC-008|
|[G40](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L113)|주인공 자신이 제련 중인 신살 무기다.|DEC-008|
|[G41](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L113)|첫 최종보스는 진짜 신의 권능 일부를 재현한 가상 존재다.|DEC-008|
|[G42](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L113)|선별과 제련의 진실은 고난도에서 공개한다. 첫 최종보스를 격파한 뒤 진짜 신에게 향한다.|DEC-008|
|[G43](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L114)|다른 세계에서는 동료가 살아 있다.|DEC-009|

## 2. 중복과 충돌 처리표

D 번호는 원문 주요 행으로 연결한다. D01·04·08은 안내 파일이 가리키는 보관본이다. 상세 명세는 마지막 열의 문서에서 관리한다.

|원문|대조 결과와 처리|담당|
|---|---|---|
|[D01 증강 묶음 L3](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/sessions/import/claude/Claude%20Code%20%EC%9D%B8%EA%B3%84%20%EB%AC%B6%EC%9D%8C%20%28%EC%9A%94%EC%95%BD%C2%B7%EC%A6%9D%EA%B0%95%29.md#L3)|D07·11과 중복. 첨부 목록과 시험 수치는 출처로만 보존한다.|[AUGMENTS](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/AUGMENTS.md)|
|[D02 작업 목록 L7](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/Claude%20Code%20%EC%9E%91%EC%97%85%20%EB%AA%A9%EB%A1%9D%20%280.8.12%20%EC%9D%B4%ED%9B%84%29.md#L7)|D04·05와 중복. 사망·재시작은 웹 0.8.13에 추가됐다. 초기화 오류 검증만 별도 후보로 둔다. 그라벨·정식 보상은 미구현이다.|[BACKLOG](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/tasks/BACKLOG.md)|
|[D03 로드맵 L5](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/Claude%EC%99%80%20%ED%95%A8%EA%BB%98%ED%95%98%EB%8A%94%201%EC%9D%B8%20%EA%B2%8C%EC%9E%84%20%EA%B0%9C%EB%B0%9C%20%EB%A1%9C%EB%93%9C%EB%A7%B5.md#L5)|D06·07의 다직업 범위는 G01로 축소했다. 다른 직업은 보류한다. 출시 일정과 Phaser 전제는 현행 근거에서 제외한다.|[SKILLS](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/SKILLS.md)|
|[D04 구현 현황 L7](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/sessions/import/claude/%EA%B5%AC%ED%98%84%20%ED%98%84%ED%99%A9%20%28IMPLEMENTED%29.md#L7)|D02·05·09와 중복. 웹 0.9.1의 갈고리 이동은 구현 이력으로 보존하고 목표는 G05를 따른다.|[IMPLEMENTED](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/source-code/docs/IMPLEMENTED.md)|
|[D05 런 진행 L5](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EB%9F%B0%20%EC%A7%84%ED%96%89%C2%B7%EA%B0%88%EB%9E%98%20%EC%84%A0%ED%83%9D%20%EA%B7%9C%EC%B9%99%20%28%EA%B5%AC%ED%98%84%20%EC%9D%B8%EA%B3%84%29.md#L5)|D02·07과 갈래·보상 중복. 시작 선택과 상자는 웹에 있다. K 시험 화면과 정식 엘리트 해금은 구분한다.|[PROGRESSION](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/PROGRESSION.md)|
|[D06 맵·몬스터 L112](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EB%A7%B5%C2%B7%EB%AA%AC%EC%8A%A4%ED%84%B0%20%EC%84%A4%EA%B3%84%EC%95%88.md#L112)|D08·12와 적·지역 중복. 구 화신 4페이즈를 G41–42의 진짜 신으로 간주하지 않는다. 배치는 미결이다.|[STAGES](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/STAGES.md)|
|[D07 무기·증강 L180](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EB%AC%B4%EA%B8%B0%C2%B7%EC%A6%9D%EA%B0%95%20%EC%84%A4%EA%B3%84%EC%95%88.md#L180)|D09와 사슬 트리, D11과 공명 중복. 189행의 재획득 금지와 D11의 선택적 고유 규칙은 충돌한다.|[AUGMENTS](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/AUGMENTS.md)|
|[D08 감옥 생성 L38](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/sessions/import/claude/%EB%B2%84%EB%A0%A4%EC%A7%84%20%EA%B0%90%EC%98%A5%201%EC%8A%A4%ED%85%8C%EC%9D%B4%EC%A7%80.md#L38)|D06·12와 방 설계 중복. 12조각 생성안의 H 철창을 새 이동의 필수 통과 조건으로 채택하지 않는다.|[STAGES](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/STAGES.md)|
|[D09 트리 변경 L5](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EC%82%AC%EC%8A%AC%20%ED%8A%B8%EB%A6%AC%20%EB%B3%80%EA%B2%BD%20%EC%82%AC%ED%95%AD%20%28%EA%B5%AC%ED%98%84%20%EB%B0%98%EC%98%81%EC%9A%A9%29.md#L5)|D07·10과 중복. 변경표의 신안인 회전 차지도 관성으로 교체됐다. C 계열은 G06을 따른다.|[SKILLS](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/SKILLS.md)|
|[D10 조작·HUD L21](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EC%A1%B0%EC%9E%91%C2%B7%EC%82%AC%EC%8A%AC%20%EB%8F%99%EC%9E%91%C2%B7%ED%95%98%EB%8B%A8%20HUD%20%28%EA%B5%AC%ED%98%84%20%EC%9D%B8%EA%B3%84%29.md#L21)|D13과 공격 슬롯 중복. 구 차지 표시는 제외한다. 발판 통과 방식과 반사 세부는 승인 근거가 없다.|[PRESENTATION](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/PRESENTATION.md)|
|[D11 증강 목록 L82](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%EC%A6%9D%EA%B0%95%20%EB%AA%A9%EB%A1%9D.md#L82)|D01·07과 중복. 공용 후보 31종과 웹 증강 30종의 범위가 달라 개수 차이만으로 누락을 판단하지 않는다.|[AUGMENTS](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/AUGMENTS.md)|
|[D12 사슬 시험 L27](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85%20%EC%8A%A4%ED%85%8C%EC%9D%B4%EC%A7%80%20%EB%B2%84%EB%A0%A4%EC%A7%84%20%EA%B0%90%EC%98%A5%20%28%EC%82%AC%EC%8A%AC%20%EC%8B%9C%ED%97%98%EC%9A%A9%29.md#L27)|D08과 용도가 다르다. 6개 고정 시험방의 철창 이동·회전 차지 시험은 구안이다. 거리·방패·원거리 교전 사례는 보존한다.|[STAGES](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/STAGES.md)|
|[D13 HUD 시안 L3](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/%ED%95%98%EB%8B%A8%20HUD%20%EC%8B%9C%EC%95%88.md#L3)|D10과 짧은 X·긴 X 설명 중복. 슬롯 배치와 충전 배지는 이동 자원 결정 후 검토한다.|[PRESENTATION](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/PRESENTATION.md)|

## 3. 폐기·대체 범위

[대체 이력](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/history/deprecated/README.md)과 [웹 변경 기록](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/claude/source-code/CHANGELOG.md) 기준이다. 원문은 보존한다.

- **DEPRECATED** 플레이어 갈고리 비행은 G05로 교체한다. G06은 유지한다. 웹 0.9.1 전방 강타는 사슬 대시 도착으로 발동한다. 순간이동과 마법진 소환은 NOT_STARTED다.
- **웹 0.9.0** 분동 자동 보정 → 회전 차지·쳐내기 축적·채찍 폭풍 → 직접 적중 관성 순이다. 1.5초 대기와 2.5초 자동 방출은 모두 구안이다. X 자동 반복과 차징 게이지는 제외한다. 최대 관성 강화 홀드와 C 철퇴 폭풍은 별개다.
- **트리 변경** D09의 연결 피해 공유와 옛 회전 투척은 팽팽한 줄·요요로 대체됐다. 죄수의 연대는 별도 증강이다. 구 대각선 대시 트리는 회귀 재생용이다.
- **시안** G34의 15·36프레임 구상과 900ms·Combo_2s 판본은 과거 비교용이다. 최신 Flow도 지상 1·2타만 담은 DRAFT다.

## 4. 미결정 항목

DRAFT는 제안, UNKNOWN은 승인 근거 불명이다. 웹 구현은 승인과 별개다.

|담당|결정할 내용|
|---|---|
|[C02–03 환경](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/technical/ARCHITECTURE.md)|웹은 JS·Canvas 2D·Vite다. Unity 이식 여부와 측면·쿼터뷰, 높이·깊이축은 미정이다.|
|[C06–09 이동](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/COMBAT.md)|Shift 기본 대시 존치, 벽·발판·공중 도착 실패와 자원·무적, 공중 정지, 타별 캔슬과 경직 중 예약을 결정한다. ‘합의한 목표’ 표는 G18–22 개별 승인 근거가 부족하다.|
|[C09–16 공격](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/COMBAT.md)|보존 콤보와 강타 우선순위, 최대 관성 소비 해금 단계, 강화·강타·공중 마무리 중첩과 다음 타, X+Shift 예외와 입력 순서는 미정이다.|
|[C14 도트](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/PRESENTATION.md)|웹 1·2타 준비 80·70ms와 시안 각 490ms가 다르다. 판정 시점, 필수 회수 길이, 시안의 50ms 정지 중복과 빗나감 처리를 정한다.|
|[C17–20·27 증강](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/AUGMENTS.md)|D07과 D11 중복 규칙, 포획자·갈증 고유 여부, 흡혈 대상·상한, 도박꾼의 손 새로고침과 피해 변동을 구분한다.|
|[C22·24 성장](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/PROGRESSION.md)|엘리트 보상과 이동 해금의 관계, 상점·제단·분기와 저장 범위가 미정이다. 그로기와 분동 진화는 보류한다.|
|[C21·23·25·28 감옥](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/STAGES.md)|D08의 12조각, D12의 6시험방, 웹의 전투 7+엘리트 1을 구분한다. 웹 메뉴는 전투 4–5개 뒤 사형집행인, 고정 경로는 8개 전부다. 최종 방 풀과 그라벨 클리어 조건은 미정이다.|
|[C29–33 세계관](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/design/WORLD.md)|고난도 단계, 모루 이름·광산쥐 또는 골렘·배치, 희생과 재회 방식은 미정이다. 에다·에온, 자리 교환과 결말은 초안이다. 이벤트 교환과 전투 순간이동은 별도 검토한다.|

## 부록 · 승인 본문에서 제외한 44건

링크는 첫 근거 행으로 이동한다. 웹 상태는 문서 기록이며 이번 검토에서 게임을 실행하지 않았다.

|ID|원문 행|항목|분류|참조|
|---|---|---|---|---|
|G12|[16](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L16)|Unity 2.5D|UNKNOWN|기술 C02|
|G13|[16](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L16)|쿼터뷰와 측면|DRAFT|기술 C03|
|G14|[49](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L49)|관성 획득·유지|웹 구현|구현표 공격과 분동|
|G15|[50](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L50)|최대치 홀드|웹 구현|전투 C10·구현표|
|G16|[51–52](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L51)|관성 연계·공격 속도 단축|웹 구현|전투 C11·구현표|
|G17|[51](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L51)|초과 소환|웹 구현|전투 C11·구현표|
|G18|[63–64](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L63)|행동 허용 및 준비·타격 제한|UNKNOWN|전투 C07|
|G19|[65](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L65)|회수 분리|UNKNOWN|전투 C07|
|G20|[66](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L66)|이동 중 예약·단계 보존|UNKNOWN|전투 C07·09|
|G21|[67](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L67)|당기기 제한|UNKNOWN|전투 C07|
|G22|[68](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L68)|경직 입력|UNKNOWN|전투 C07·감사 B02–03|
|G24|[75](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L75)|공중 완전 정지|DRAFT|전투 C08|
|G25|[76](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L76)|강화와 전용기 중첩|DRAFT|전투 C16|
|G26|[80](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L80)|팔레트·투명도|DRAFT|표현 제작 자료|
|G27|[80](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L80)|작업 크기|DRAFT|표현 제작 자료|
|G28|[80](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L80)|레이어·기준점|DRAFT|표현 제작 자료|
|G29|[84](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L84)|책 대기|DRAFT|표현 제작 자료|
|G30|[85–86](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L85)|연결본·검토 영상|DRAFT|표현 제작 자료|
|G31|[90–99](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L90)|태그와 판정|DRAFT|표현 C14|
|G32|[101](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L101)|두 타의 자세|DRAFT|표현 C14|
|G33|[101](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L101)|머리카락·옷자락|DRAFT|표현 C14|
|G34|[103](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L103)|이전 연결본|구 시안|대체 기록. 제작 이력만|
|G35|[103](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L103)|추가 공격 동작|DRAFT|표현 C14·후속 후보|
|G36|[111](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L111)|도입 유지 설정|UNKNOWN|세계관. 개별 승인 불명|
|G44|[114](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L114)|반대편 희생과 재회|DRAFT|세계관 C32|
|G45|[115](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L115)|에다·에온과 결말|DRAFT|세계관 C32|
|G46|[117](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L117)|되돌아오는 일격|DRAFT|세계관 C32|
|G47|[113·119](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L113)|성흔 단계·공개 순서·체크포인트|DRAFT|세계관 C32|
|G48|[87–88·123](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L87)|광산쥐와 골렘|DRAFT|세계관 C31·표현|
|G49|[124](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L124)|목도리와 신호|DRAFT|세계관 C31|
|G50|[125](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L125)|선택에 따른 수정 범위|DRAFT|세계관 C31|
|G51|[126](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L126)|교환·추종·탐색|DRAFT|세계관 C33|
|G52|[130–131](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L130)|감옥 구성·적 배치|웹 구현|스테이지 C23·25|
|G53|[130](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L130)|고정 경로와 메뉴|웹 구현|구현표 런과 UI|
|G54|[132](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L132)|갈래·상자·증강·공명|웹 구현|구현표 런과 증강|
|G55|[132](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L132)|보상·이동 해금·상점·갈림길|웹 미구현|성장 C22·24|
|G56|[133](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L133)|방어 파괴 대체|웹 구현|구현표 공격과 분동|
|G57|[133](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L133)|그로기와 분동 진화 보류|보류|스테이지 C21·성장 진화|
|G58|[133](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L133)|지역·저장|DRAFT|스테이지 C28·성장|
|G59|[133](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L133)|난이도 인자와 서사 해금|웹 인자만 구현|세계관·구현표|
|G60|[30·156](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L30)|RPG Forge 7개 모듈·초기 13건|UNKNOWN|외부 기록. 동기화 미확인|
|G61|[158–167](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L158)|외부 작업 번호|UNKNOWN|후속 후보 마지막 절|
|G62|[173](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L173)|Aseprite 1.3.13 glibc 2.27 빌드 보고|UNKNOWN|대상 실행 미확인|
|G63|[135–154](https://github.com/frong1110/projectmistilteinn/blob/af1ba7342fd93a16eae31d016ed35398cc54fc6f/GPT_HANDOFF.md#L135)|인계서의 작업 순서 제안|DRAFT|현재 지침·후속 후보. 독립 실행 권한 없음|

