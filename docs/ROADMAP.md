# 로드맵

News Radar는 지금 GATE2를 향한다(GR1 pass, 2026-11-26). 최종 목표는 GATE3다(2026-12-05 사용자 결정). 게이트는 제품의 **검증 가능한 상태**이지 티켓 묶음이 아니다.
진행 상태는 이 파일에만 쓴다. 설계는 [DESIGN.md](DESIGN.md), 규칙은 [RULES.md](RULES.md), 절차는 [RUNBOOK.md](RUNBOOK.md).

## 읽는 법

- ID: `GATEn` 게이트 · `GATEn-Tk` 티켓(게이트 n의 브랜치 하나 분량 작업) · `GRn` 게이트 리뷰 ·
  `DEFECTn` 결함(레포 전역, 발견 순) · `RULEn` 규칙(불변식·한도·범위·안 하기로 한 것).
  어디서나 같은 모양: 브랜치 `feature/GATE1-T1-<slug>`, 커밋 `fix: ... (GATE1-T1)`, 릴리스 노트 `(GATE1-T1, DEFECT3)`.
- 게이트는 번호 순서로 지난다. 이전 GR이 pass하기 전에는 다음 게이트의 티켓을 시작하지 않는다.
  예외는 *parallel* 표시가 있는 게이트·티켓이며, 어느 GR 전에 pass해야 하는지 진입 조건 줄에 적는다.
- 티켓 상태: `open` → `in progress`(브랜치 생성) → `done`(티켓 브랜치의 마지막 커밋에서 적고, 그 브랜치가 머지될 때
  develop에 들어간다). sha는 적지 않는다: 머지 커밋은 `git log --merges --grep='GATE1-T1-' develop`처럼 찾는다. 행은 지우지 않는다.
- 결함은 발견 즉시 `## 결함`에 다음 번호로 등록한다(현재 게이트와 무관). 티켓의 "닫는 결함" 열이 결함을
  가리키고, 그 티켓을 `done`으로 바꾸는 커밋에서 결함 상태를 `fixed by GATEn-Tk`로 바꾼다.
- 게이트 리뷰는 종료 기준을 증거(테스트 결과와 커밋, 검증자 보고, 워크플로 run id, 운영 로그, RUNBOOK QA 번호)로
  확인한다. 세션이 증거를 모아 판정안(`pass` / `pass with notes` / `fail`)을 적고, **사용자만 GR을 닫는다.**
  `fail`이면 같은 게이트에 티켓을 추가하고 같은 `GRn`으로 다시 심사한다.
- GATE0는 현황 진단이다. GR0 증거에는 **결함 리뷰 보고**가 반드시 들어간다. 마지막 리뷰 이후 바뀐 코드는 전부
  다시 보고, 제품 전체를 RULE 표와 대조한다. 확인된 지적은 GR0 판정안을 적기 전에 DEFECT로 등록한다.
- 릴리스는 증거이지 게이트가 아니다. 한 게이트가 여러 릴리스에 걸쳐도 된다.
- 퇴역한 옛 ID는 맨 끝 대응표에 한 번만 적는다.

## 현황

| | |
|---|---|
| 현재 게이트 | **GATE2** |
| 현재 티켓 | GATE2-T5 (in progress) |
| 마지막 GR | GR1 pass (2026-11-26) |
| 최신 릴리스 | v1.3.1 (2026-12-05) |
| 열린 결함 | 0 |
| 다음 할 일 | 7일 관찰 최종 집계(2026-12-12 12:23 UTC 뒤) → GR2 판정안 확정(GATE2-T5) → 사용자가 GR2를 닫음 → GATE3 |

## 현재 작업

GATE2-T5 — GR2 판정안.

- Goal: GATE2 종료 기준마다 증거 줄을 달고 GR2 판정안과 GATE3 종료 기준·티켓을 적는다.
- Acceptance: 종료 기준 9개에 `[x]`와 확인 줄(무인 운영은 7일 관찰 최종 집계), GR2 행 `proposed: <verdict>`,
  GATE3 절의 종료 기준과 티켓, RUNBOOK 릴리스 이력 v1.3.1 `published`. 문서만 바꾼다.

## 결함

| 결함 | 발견 | 차이 | 영향 | 상태 |
|---|---|---|---|---|
| DEFECT1 | 2026-11-04, 코드 읽기(`index.html` `applyData`·`fmtDateTime`) | 상단 "last sync" 시각을 브라우저 지역 시간으로 계산하고 뒤에 "UTC"를 붙인다 | KST 브라우저에서 2026-11-04 04:47 UTC 수집이 "2026-11-04 13:47 UTC"로 보인다. 수집 시각을 9시간 늦게(미래로) 읽게 된다. 수집·배포 자체는 정상 | fixed by GATE1-T1 |
| DEFECT2 | 2026-11-10, GATE0 결함 리뷰: 배포본 `data.json`(gh-pages `df9ed5e`)과 run 42733691513 로그, 실험 E4, `aggregate.py` `dedup_key`(77행) | 쿼리스트링이 기사 식별자인 링크(`.../news/articleView.html?idxno=NNN`)는 기사가 달라도 중복 키가 같아져, 그 피드에서는 카테고리마다 첫 기사 1건만 남는다 | 모터그래프·로봇신문·AI타임스(피드 15개 중 4자리)가 매 실행 50 entries를 받고도 1건씩만 보인다. master에 남은 2026-06-01~10-12 스냅샷 516개도 모두 1건. arXiv 두 피드가 0건인 실행(2026-10-27~11-10, 43회 중 19회)에는 AI 카테고리 전체가 1건이다 | fixed by GATE1-T2 |
| DEFECT3 | 2026-11-10, GATE0 결함 리뷰: 배포본 `data.json`, master 스냅샷 516개, 실험 E3 | 국내 피드 3곳(모터그래프·로봇신문·AI타임스) 항목의 발행 시각이 실제보다 9시간 늦게(미래로) 기록된다. 수집 시각보다 0~9시간 앞선 항목이 스냅샷에서 942번 나왔고 모두 이 세 피드다. KST 시각이 UTC로 해석된 것으로 보인다(원문 피드의 시각 표기는 오프라인 원칙으로 확인하지 않았다) | 해당 항목이 실제보다 위로 정렬되고 대시보드에 최대 9시간 "방금"(강조색)으로 보인다. 기간 필터(RULE6) 경계도 9시간 어긋난다. 예: 배포본 `df9ed5e`(수집 01:09 UTC)의 AI타임스 항목 `published` `2026-11-10T09:05:00+00:00` | fixed by GATE1-T3 (2026-11-21 원문 확인: 세 피드 모두 `<pubDate>2026-11-21 11:51:51</pubDate>`처럼 시간대 없는 KST 시각) |
| DEFECT4 | 2026-11-10, GATE0 결함 리뷰: 실험 E7, `aggregate.py` `collect_feed`(97행), feedparser 6.0.14 `http.py` 171행 `opener.open(request)`, `update.yml` job 설정 | 피드 요청에 타임아웃이 없다. 연결만 받고 응답하지 않는 피드 하나에서 `collect_feed`가 돌아오지 않아 수집 전체가 멈춘다(RULE4 "수집 전체를 멈추지 않는다"와 다름). job에 `timeout-minutes`가 없어 GitHub 기본 한도(360분)까지 기다린 뒤 취소되고 배포 단계는 돌지 않는다 | 그 실행은 배포본을 갱신하지 못하고, 같은 `concurrency` 그룹의 다음 예약 실행은 그동안 줄을 선다. 2026-06-01 이후 613회 실행에서는 일어나지 않았다 | fixed by GATE1-T4 |
| DEFECT5 | 2026-11-10, GATE0 결함 리뷰: 실험 E6(Node `vm`), feedparser 오프라인 파싱, `index.html` `renderGrid`(352~354행) | 항목 링크의 스킴을 검사하지 않는다. 피드가 `javascript:`·`vbscript:`·`data:` 링크를 주면 feedparser가 그대로 넘기고, `esc()`는 HTML 특수문자만 바꾸므로 그 값이 그대로 `<a href>`가 된다. RULE11의 근거(외부 피드 내용으로 공개 페이지에 스크립트 주입)를 막지 못한다 | 악성·탈취된 피드, 또는 `http://` 피드 3개의 전송 구간 변조로 대시보드 링크에 스크립트 URL이 들어갈 수 있다. 클릭해야 하고, `target="_blank"` 링크에서 실제로 실행되는지는 브라우저마다 다르며 이번에 확인하지 않았다. 지금 배포본의 링크는 모두 `http(s)://`다 | fixed by GATE1-T5 (수집기는 테스트, 대시보드 `isWebLink`는 저장소 테스트 없이 Node 재현으로 확인: 2026-11-24 verifier, 입력 16개 중 `<a>`는 http(s) 2건뿐) |
| DEFECT6 | 2026-11-10, GATE0 결함 리뷰: RULE12 대조(`git grep`), `.claude/CONVENTIONS.md` 43행 | stark-kit이 생성한 `.claude/CONVENTIONS.md`가 예시로 다른 비공개 저장소의 이름과 그 안의 파일 경로를 담고 있다(RULE12 "비공개 정보를 커밋하지 않는다"와 다름) | 2026-10-14(`dd59233`)부터 공개 레포의 `master`·`develop`에 있다. 토큰·자격 증명은 아니다. 고쳐도 git 이력에는 남는다(이력은 다시 쓰지 않는다) | fixed by GATE1-T7 |
| DEFECT7 | 2026-11-25, GR1 검토(verifier): `aggregate.py` `parse_date`(시간대 없는 시각을 피드 `tz`로 옮기는 줄) | 시간대 없는 시각을 피드 `tz`로 옮길 때 날짜 범위를 넘으면(`+09:00` 피드의 `0001-01-01 00:00:00`, `-05:00` 피드의 `9999-12-31 23:59:59`) `OverflowError`가 항목 처리 밖으로 나가 그 피드 전체가 `[FAIL]`이 된다(RULE4·RULE6과 다름). GATE1-T3가 만든 경로 | 그런 항목 하나가 든 피드는 그 실행에서 0건. 실제 피드에서는 관찰되지 않았다. GATE0에서 기각한 극단 날짜와 같은 부류지만 T3 전에는 피드가 실패하지 않았고 T3의 의도(범위를 넘는 날짜 하나가 피드를 실패시키지 않는다)와도 다르다 | fixed by GATE1-T11 |
| DEFECT8 | 2026-11-26, GATE2-T3 작업 중 (`index.html` `.grid`의 `display: grid`) | 검색 결과가 0건이면 `showNotice`가 그리드에 `hidden`을 주지만, 작성자 CSS `.grid { display: grid }`가 브라우저 기본 `[hidden] { display: none }`을 이겨 그리드가 숨겨지지 않는다 | "검색 결과가 없습니다" 안내 아래에 직전 목록(예: 192건)이 그대로 남아, 검색이 아무것도 거르지 않은 것처럼 보인다. v1.2.0 배포본에서 재현(Edge, `hidden`인데 계산된 `display`는 `grid`). 수집·배포는 정상 | fixed by GATE2-T3 |
| DEFECT9 | 2026-11-30, GR2 검토(verifier, `aggregate.py` `validate_config`와 `index.html` `chipHtml("all", ...)`) | `feeds.json` 형식 검사(RULE17)가 카테고리 `key` `"all"`을 받는데, 대시보드는 같은 값을 "전체" 보기에 쓴다 | 그런 카테고리를 넣으면 "전체" 칩과 그 카테고리 칩이 함께 선택되고, 그 칩을 눌러도 모든 열이 보인다(Edge 재현). 지금 `feeds.json`에는 없다 | fixed by GATE2-T4 |

## GATE0 — 현황 진단 (2026-11-04, 결함 리뷰 2026-11-10)

**제품이 약속하는 것** ([DESIGN.md](DESIGN.md)): `feeds.json`에 적은 RSS를 매일 정해진 시각(00·06·12·18시 UTC 예약)에
수집해 기간·키워드·중복 규칙(RULE5~RULE8)으로 거르고, `gh-pages` 브랜치로 배포해 GitHub Pages 대시보드
(https://berry3536.github.io/news-radar/)에서 보여 준다. 정상 운영에서 사람이 고치는 것은 `feeds.json`뿐이다(RULE3).

**지켜지는 곳**:

- 테스트: pytest 16개(날짜 6 · 텍스트 정리 1 · 중복 키 2 · 키워드 필터 6 · 카테고리 처리 1, 네트워크 없음).
  v1.0.1 master `5731e98`의 CI run 41605796586에서 `16 passed`.
- CI: `ci.yml`이 develop·master push와 PR마다 ruff · `py_compile` · pytest · `feeds.json` 파싱을 검사한다.
- 수집·배포: `update.yml` 실행 613회(2026-06-01 ~ 2026-11-10, 예약 612 + 수동 1) 전부 성공, 실패 0.
  최근 run 42733691513(2026-11-10 01:09 UTC): 피드 15개 모두 `[OK]`, `[FAIL]` 0, 117건 →
  gh-pages `df9ed5e` → pages-build-deployment run 42733735769 성공. 2026-10-27 이후 43회 모두 `[FAIL]` 0.
  실행 성공과 `[OK]`는 DEFECT2·DEFECT3을 드러내지 않는다(50 entries를 받은 피드가 1건만 남아도 성공).
- 배포 위치: master 트리에 `data.json` 없음, gh-pages는 커밋 1개(`.nojekyll`, `data.json`, `index.html`) (RULE1, RULE2).

**지켜지지 않는 곳** (피해 순): DEFECT2(국내 피드 3곳의 기사가 카테고리마다 1건만 남는다, 매 실행),
DEFECT3(그 피드들의 발행 시각이 9시간 미래로 기록된다, 매 실행), DEFECT1(상단 "last sync" 표기),
DEFECT4(응답 없는 피드 하나가 수집 전체를 멈춘다, 일어난 적 없음), DEFECT5(링크 스킴을 검사하지 않는다, 일어난 적 없음),
DEFECT6(키트 생성 파일에 다른 저장소 이름).

**관찰 항목** (결함으로 등록하지 않음. GATE2 조건과 GR에서 다시 본다):

- 스케줄 60일 비활성: 공개 레포에서 60일간 저장소 활동이 없으면 GitHub가 예약 워크플로를 끈다.
  2026-11-10 현재 `Aggregate tech news`는 `active`. 마지막 사람 push는 2026-11-10(develop).
  워크플로의 gh-pages push(봇)나 Dependabot 자동 머지가 "활동"으로 잡히는지는 확인하지 않았다.
  확인·재활성 절차는 [RUNBOOK.md](RUNBOOK.md) 운영.
- 예약 실행 지연·누락: 예정 56회 중 2026-10-21 ~ 11-03에 48회, 2026-10-27 ~ 11-09에 42회 실행했다. 시작은 정시보다
  중앙값 4.0시간, 최대 5.7시간 늦다(2026-10-27 ~ 11-09). 배포본 갱신 간격은 최대 13시간 8분(2026-11-03 00:28 → 13:35 UTC).
  정시 보장은 하지 않기로 했다(RULE14).
- 0건 피드 (RULE 공백, 2026-11-10 관찰로 둠): 정상 응답이지만 entry가 0개인 피드도 `[OK] ... 0 entries`로 남아 죽은
  피드와 구별되지 않는다(RULE4의 실패 정의대로). 2026-10-27 ~ 11-10 실행 43회 중 30회에 arXiv 피드가 0건이었고
  (다른 피드는 없음), 19회는 cs.AI·cs.LG 모두 0건이었다. `feeds.json`의 빈 `url`도 `[OK] 0 entries`로 찍힌다(E5).
- `feeds.json` 형식 검사 없음 (RULE 공백, 관찰): `key`·`label` 누락이나 숫자가 아닌 `max_age_days`는 `[ERROR]` 없이
  traceback으로 끝난다(배포 단계는 건너뛰어 직전 배포본이 남는다). `max_items_per_category` 0은 빈 배포(2026-11-25부터는 전체 0건이라 배포하지 않는다, RULE16), 음수는 가장
  오래된 항목을 경고 없이 버리고, `include_keywords`를 문자열로 쓰면 글자 단위로 비교해 거의 전부 통과한다(E5, 검증자).
  CI는 JSON 파싱만 본다.
- 미래 날짜 (RULE 공백, 관찰): 수집 시각보다 늦은 발행 시각도 남고 맨 위에 "방금"으로 보인다(E3, E6). 지금까지 나온
  미래 시각은 모두 DEFECT3의 세 피드였다(다른 소스 0건).
- 키워드 부분 일치와 요약 태그 (RULE 공백, 관찰): 부분 문자열 일치라 `cell`이 `excellent`에, `motor`가 `motorcycle`에
  걸린다. 요약의 HTML 태그를 지우지 않아 링크·이미지 주소 속 단어에도 걸린다(검증자 재현). 실제 피드 결과가 바뀌는지는
  확인하지 않았다.
- 전체 실패 시 덮어쓰기: 모든 피드가 실패해도 0건 `data.json`이 직전 배포본을 덮는다(E1, DESIGN 오류 모델에 적힌 동작).
  master 스냅샷 516개와 최근 실행 43회에 0건은 없었다. 2026-11-10 사용자 결정으로 규칙을 바꾼다: GATE1-T6.

**결함 리뷰** (2026-11-10): 범위 전체(`c8f2902..4b92135`, 이전 리뷰 없음)와 RULE1~RULE15 대조. 방법 verifier 1
(correctness, 단서 없이 독립 확인), 오프라인 실험 7건(E1 전체 실패·설정 오류, E2 0건·bozo 피드, E3 날짜,
E4 중복 키, E5 설정 이상값, E6 Node `vm`의 대시보드 escape, E7 응답 없는 로컬 소켓; 27개 경우), 코드 읽기, 배포본과
master 스냅샷 516개·최근 run 로그 43개 분석(외부 네트워크 없음). 결과 DEFECT2~DEFECT6 등록. RULE4(DEFECT4)·
RULE6(DEFECT3)·RULE12(DEFECT6)가 지켜지지 않고, RULE7·RULE11은 문장대로 구현됐지만 근거를 지키지 못한다
(DEFECT2·DEFECT5). 나머지 RULE은 지켜진다. 검증자 VERDICT는 FAIL: 지적 9건 중 4건은 DEFECT2~DEFECT5와 같고,
2건은 RULE 공백(`feeds.json` 형식 검사, 요약 태그), 3건은 문서·테스트(GATE1-T8)로 처리했다. 기각 8건:

- 극단 날짜(연도 9999, 음수 오프셋) 항목 하나가 그 피드를 `[FAIL]`로 만든다(E2): RULE4는 피드 단위 격리만 약속하고
  수집은 계속된다. 실제 피드에서 나올 입력이 아니다.
- `count`와 전체 합계가 escape 없이 `innerHTML`에 들어간다(`index.html` 312·316행): 수집기는 int만 쓰고, `data.json`을
  바꿀 수 있으면 같은 브랜치의 `index.html`도 바꿀 수 있어 새 위협 경로가 아니다.
- 항목 툴팁과 7일 이상 지난 날짜가 지역 시각이다: "UTC"라고 표기하지 않으므로 약속과 다르지 않다(DEFECT1과 다름).
- `generated_at`의 마이크로초 6자리: Node(V8)는 정상 해석한다. 다른 브라우저에서 문제라는 증거는 없다(확인 못 함).
- 중복 키가 `#fragment`·호스트 대소문자·`http`/`https` 차이를 합치지 않는다: RULE7이 약속하지 않고, 스냅샷 517개에서
  카테고리 안 같은 제목 중복은 0건이다.
- deny 패턴 `git push*gh-pages*`가 `git -C <dir> push ... gh-pages`를 잡지 못한다: 실수 방지 장치이고 규칙의 본체는
  Forbidden이다(키트 설정이라 보고만).
- `update.yml`의 `uv sync --locked`가 dev 그룹(pytest·ruff)까지 설치한다: 수집기가 import하지 않으므로 RULE9 위반이 아니다.
- 키워드 부분 문자열 일치와 motor include의 `traction` 중복: RULE5 "포함" 문장 그대로이고 `feeds.json` 운영 문제다(관찰).

RULE 공백 질문 5건(0건 피드, 전체 실패, `feeds.json` 형식 검사, 미래 날짜, 키워드 부분 일치·요약 태그): 전체 실패만
규칙으로 정하고(GATE1-T6) 나머지는 관찰로 둔다(2026-11-10 사용자 결정).

**GR0 판정안**: pass with notes. 수집·배포 파이프라인(613회 연속 성공, gh-pages 커밋 1개, RULE1·RULE2), 피드 예외 격리,
기간·키워드 필터와 정렬·상한(테스트 16개, 실험 E1~E5)은 믿을 수 있다. 수집 결과의 내용은 믿을 수 없다: 국내 피드 3곳의
기사가 카테고리마다 1건만 남고(DEFECT2) 그 시각이 9시간 미래다(DEFECT3). 둘 다 지금 배포본에 매 실행 나타난다는 것이
note다. GATE1은 이 둘을 먼저 고치고(GATE1-T2·T3), DEFECT1·DEFECT4·DEFECT5·DEFECT6, 전체 0건 배포 금지(GATE1-T6),
문서·테스트 정리(GATE1-T8)까지 v1.1.0으로 닫는다. 0건 피드 표시, `feeds.json` 형식 검사, 미래 날짜, 키워드 부분 일치·요약
태그는 관찰로 두고 GR1에서 다시 본다. 2026-11-10 사용자가 이 판정으로 GR0를 닫았다.

## GATE1 — 대시보드가 피드의 기사를 빠짐없이 올바른 시각으로 보여 주고, 피드 하나가 수집과 화면을 망치지 않는다

진입: GR0 pass. 목표 릴리스: v1.2.0(타임아웃·링크·배포 조건과 피드별 상한 규칙이 바뀌고 카테고리가 바뀐다). 중간 릴리스
v1.1.0은 T1·T2·T3·T7(중복 키·시각 해석 규칙). (GATE1 신설은 2026-11-04, DEFECT2~DEFECT6과 전체 0건 규칙 추가는 2026-11-10,
중간 릴리스와 T9·T10 추가는 2026-11-24 사용자 결정, GR 기록 GR0 행 참조.)

작업 순서는 피해 순이다: T2 → T3 → T1 → T7(여기까지 v1.1.0) → T4·T5(병렬) → T6 → T9 → T10 → T8 → T11(GR1 검토 지적) → T12(v1.2.0 QA와 GR1 판정안). T2와 T3은 같은 릴리스로
낸다(T2만 나가면 9시간 미래 항목이 그 피드마다 최대 50건으로 늘어난다). T10은 T9의 피드별 상한을 쓰므로 T9 뒤에 둔다.

| 티켓 | 작업 | 닫는 결함 | 선행 | 상태 |
|---|---|---|---|---|
| GATE1-T1 | `index.html`의 "last sync" 시각을 UTC로 계산해 표시한다(`fmtDateTime`이 `getUTC*`를 쓰거나 UTC 전용 포맷 함수를 둔다). 레이블 "UTC"와 값의 시간대가 같아진다. 항목별 날짜 표시는 범위 밖(별도 결함이면 새 번호로 등록) | DEFECT1 | — | done |
| GATE1-T2 | 중복 키에서 기사를 식별하는 쿼리를 지우지 않는다: 추적 파라미터(`utm_*` 등)만 떼고 나머지 쿼리는 키에 남긴다. RULE7 문장 개정, `idxno`만 다른 기사가 각각 남는 테스트 | DEFECT2 | — | done |
| GATE1-T3 | 시간대 없는 발행 시각을 피드별로 해석한다(예: `feeds.json` 피드 항목의 시간대 키, 없으면 UTC). 먼저 세 피드의 원문 시각 표기를 확인한다. RULE6 값 개정 | DEFECT3 | — | done |
| GATE1-T4 | 피드 요청에 타임아웃을 둬서 넘으면 그 피드만 `[FAIL]`로 건너뛰고, `update.yml` job에 `timeout-minutes`를 둔다. 값은 RULE4에 적는다 | DEFECT4 | — | done |
| GATE1-T5 | `http`/`https`가 아닌 항목 링크는 내보내지 않는다(수집기에서 빈 링크로, 대시보드에서도 스킴 검사). RULE11 문장 개정 | DEFECT5 | — | done |
| GATE1-T6 | 수집 결과가 전체 0건이면 `data.json`을 게시하지 않고 직전 배포본을 유지한다(`aggregate.py` 종료 코드 1 → 배포 단계를 건너뜀). 새 RULE 번호를 받고 DESIGN 오류 모델을 고친다 | — (GR0 결정) | — | done (RULE16) |
| GATE1-T7 | `.claude/CONVENTIONS.md`의 다른 저장소 예시를 일반 문장으로 바꾼 stark-kit 버전을 `kit sync`로 반영한다 | DEFECT6 | stark-kit 문안 수정 | done bf7c511 |
| GATE1-T8 | 문서·주석·테스트 정리: `aggregate.py` docstring(배포 방식), `update.yml` 예약 주석(RULE14 참조), DESIGN "데이터와 흐름" 1번의 수동 실행 ref 문장(필요하면 배포 단계를 `master` 전용으로), DESIGN 오류 모델에 `feeds.json` 키 누락·형식 오류 줄, RULES "지키는 곳"이 가리키는 테스트 보강(`collect_feed` bozo 판정, 요약에만 키워드가 있는 항목, 먼저 수집된 항목이 남는 중복) | — | — | done |
| GATE1-T9 | 피드 하나가 카테고리 상한을 다 차지하지 않도록 피드별 상한을 둔다. 값은 `feeds.json`에 두고(RULE3) T10 조사의 피드별 하루 기사 수로 정한다. RULE8 개정(최신순 정렬과 카테고리 상한은 유지) | — (2026-11-24 사용자 결정. 관찰: 2026-11-21 로컬 수집에서 robot 40건 중 로봇신문 32건, arXiv가 실패하면 ai 40건이 모두 AI타임스) | — | done |
| GATE1-T10 | 카테고리를 AI·반도체·자동차·배터리·로봇 5개로 바꾼다(`feeds.json`만, RULE3). 전기차·모터를 자동차(전기차·자율주행·내연기관·국제 규제)로 합치고 반도체를 새로 둔다. 후보 피드는 RSS/Atom만(RULE13), feedparser로 수집되는지·하루 기사 수·시간대 표기를 확인해 고른다. DESIGN 카테고리 설명과 QA3 | — (2026-11-24 사용자 결정) | T9 | done |
| GATE1-T11 | GR1 검토 지적 정리: DEFECT7 수정(범위를 넘는 날짜는 그 항목만 날짜 미상), RULE4 근거의 요청 수(27개·13.5분), DESIGN의 `tz` 피드 수, README 배포 문장, 대시보드 부제(카테고리 5개). 중복 제거와 피드별 상한이 겹치는 경우는 고치지 않고 DESIGN 알려진 한계에 적는다(지금 구성에서는 일어나지 않음) | DEFECT7 | T1~T10 | done |
| GATE1-T12 | GR1 판정안: v1.2.0 QA 증거로 종료 기준 확인, T11 재검토(verifier, 범위 `3efaf34..4ca8515`) 지적 정리. T11이 `test_parse_date_survives_overflowing_raw_string`의 struct 경로 검사를 새 테스트 안으로 옮겨 그 검사가 사라진 것을 되돌리고, RFC 2822 형식 `9999-12-31`(`-05:00` 피드)로 `parse_date` 문자열 경로의 범위 초과를 고정한다(테스트만, 제품 동작은 같음). 두 테스트는 해당 `except OverflowError`를 지운 변이에서 각각 실패한다 | — | T11 | done |

종료 기준 (GR1):

- [x] DEFECT1~DEFECT7이 모두 `fixed by GATE1-Tk`. 증거: 각 티켓의 테스트와 머지 커밋.
  v1.2.0 확인(2026-11-26): 결함 표의 7건 모두 `fixed by`, 티켓 머지 12개(`git log --merges --grep='GATE1-T' develop`), pytest 103 passed(CI run 45811577014, master `d49d143` = v1.2.0).
- [x] 배포본 화면의 "last sync" 값이 `data.json`의 `generated_at`(UTC)과 분 단위까지 같다. 증거: 릴리스 뒤 Pages 화면과 배포본 `data.json` 비교, KST 브라우저에서 확인.
  v1.1.0 확인(2026-11-24): QA1 run 45397473585(master `adce64b`) → gh-pages `7065663` → pages run 45397524105. 배포본 `index.html`의
  `fmtDateTimeUTC`를 KST(UTC+9) Node에서 실행: `generated_at` `2026-11-24T12:51:06Z` → 화면 `2026-11-24 12:51 UTC`.
  v1.2.0 확인(2026-11-26): QA1 run 45811738873(master `d49d143`) → gh-pages `e34093c` → pages run 45811810172. 배포본 `index.html`
  스크립트 전체를 KST Node에서 실행: `generated_at` `2026-11-26T11:34:23Z` → 화면 `2026-11-26 11:34 UTC`. Pages가 내보내는 두 파일이 gh-pages와 같다.
- [x] 릴리스 뒤 배포본 `data.json`에서 include 필터가 없는 카테고리(v1.1.0은 ev·robot·ai, v1.2.0은 그 피드들이 들어간 카테고리)에 모터그래프·로봇신문·AI타임스가 각각 2건 이상 있고, 어떤 항목의 `published`도 `generated_at`보다 늦지 않다. 증거: QA1 실행 뒤 배포본.
  v1.1.0 확인(2026-11-24, 같은 배포본, 178건): ev 모터그래프 14 · robot 로봇신문 37 · ai AI타임스 40, `generated_at`보다 늦은 항목 0.
  같은 배포본에서 robot은 40건 중 로봇신문 37·IEEE Spectrum 0, ai는 arXiv 두 피드가 0 entries라 40건 모두 AI타임스(GATE1-T9 근거).
  v1.2.0 확인(2026-11-26, 배포본 `e34093c`, 192건): auto 모터그래프 8 · robot 로봇신문 8 · ai AI타임스 8(피드별 상한), `generated_at`보다 늦은 항목 0, 날짜 미상 0.
- [x] 응답하지 않는 피드(테스트의 로컬 가짜 서버)는 정해진 시간 안에 `[FAIL]`로 끝나고 나머지 피드는 수집된다. `update.yml` job에 `timeout-minutes`가 있다. 증거: 테스트와 CI run.
  `test_collect_feed_times_out_on_silent_server`(http·https), `test_build_category_skips_a_feed_that_never_answers`, `test_main_applies_feed_timeout_seconds`; `update.yml` `timeout-minutes: 15`; CI run 45811577014.
- [x] `http`/`https`가 아닌 링크는 `data.json`과 대시보드 `href`에 나오지 않는다. 증거: 테스트.
  `test_safe_link`, `test_collect_feed_keeps_only_http_links`. 대시보드 `isWebLink`는 저장소 테스트 없이 Node 재현(DEFECT5 행). 배포본 `e34093c`: 링크 192개 모두 `http(s)://`, KST Node 렌더링의 `href` 192개 모두 `http(s)://`.
- [x] 전체 0건이면 배포 단계가 돌지 않고 직전 배포본이 남는다. 증거: 테스트(`main()` 종료 코드)와 워크플로 단계 조건.
  `test_main_publishes_nothing_when_zero_items`(종료 코드 1, `data.json` 없음); `update.yml` 배포 단계는 수집 단계가 성공해야 돌고 `if: github.ref == 'refs/heads/master'`(GATE1-T8). QA1에서 이 조건으로 배포 단계가 실제로 돌았다.
- [x] `.claude/CONVENTIONS.md`에 다른 저장소의 이름·경로가 없다. 증거: `git grep`.
  2026-11-26 develop `67323a4`에서 작업 공간의 다른 세 저장소 이름으로 `git grep -i`: 0건.
- [x] 배포본 대시보드의 카테고리가 AI·반도체·자동차·배터리·로봇 5개이고, 새·바뀐 피드가 모두 `[OK]`이며 entry가 0이 아니다. 증거: QA1·QA3.
  QA1 run 45811738873: 피드 27개 모두 `[OK]`(entry 10~300), `[FAIL]` 0, 192건. 칩: 전체 192 · AI 40 · 반도체 40 · 자동차 40 · 배터리 40 · 로봇 32.
- [x] 한 카테고리 안에서 어떤 피드도 피드별 상한을 넘지 않는다. 증거: 테스트와 릴리스 뒤 배포본 `data.json`.
  RULE8 테스트 7개; 배포본 `e34093c`: 출처별 최대 8(상한 8), 카테고리 40·40·40·40·32(로봇은 피드 5개 중 3곳이 8건 미만이라 40을 채우지 못함, RULE8 근거에 적은 대가).
- [x] v1.2.0 태그와 GitHub Release 공개(v1.1.0은 중간 릴리스).
  태그 `v1.2.0` = master `d49d143`, GitHub Release 공개 2026-11-26 11:33 UTC(정식 릴리스).

GR1이 GATE2를 위해 정해야 할 것: GATE0 관찰로 남긴 RULE 공백(0건 피드 표시, `feeds.json` 형식 검사, 미래 날짜,
키워드 부분 일치·요약 태그) 가운데 GATE2 전에 규칙으로 정할 것이 있는지.

## GATE2 — 공신력 있는 피드를 사람 손 없이 날마다 보여 준다

진입: GR1 pass. 표 아래 "종료 기준 (GR2)"가 성립하면 도달.

목표 릴리스: v1.3.0(T1~T4), v1.3.1(T6). 작업 순서: T1·T3(병렬) → T4 → T2(여기까지 v1.3.0) → T6 → 7일 관찰 → T5. T2는 T1의
형식 검사를 거친 `feeds.json`으로, T4의 `exclude_tags`를 써서 낸다. (T1~T3 추가는 2026-11-26 사용자 결정, GR1 행 참조. T4 추가는
2026-11-30 사용자 결정: T2 검토에서 남긴 피드에도 태그로만 표시된 협찬 글이 확인됨. T5·T6 추가는 2026-12-05 사용자 결정: v1.3.0 뒤
예약 실행이 하루 1~2회로 줄어 배포본 갱신 간격이 29시간(12-02 01:09 → 12-03 06:11 UTC)과 25시간(→ 12-04 07:29)으로 "하루 안에"를
두 번 넘었다. 실패한 실행은 없고 예약 실행 자체가 생기지 않았다.)

| 티켓 | 작업 | 닫는 결함 | 선행 | 상태 |
|---|---|---|---|---|
| GATE2-T1 | `feeds.json` 형식 검사: 필수 키(`key`·`label`·`feeds[].name`·`feeds[].url`), 형식(키워드는 문자열 목록, 숫자 한도는 양의 정수, `tz`는 `±HH:MM`), 카테고리 `key` 중복, 피드 URL 스킴. 잘못된 곳을 모두 `[ERROR]`로 남기고 종료 코드 1. CI 단계 추가. 새 RULE17, DESIGN 오류 모델 갱신 | — (GR1 결정) | — | done (RULE17) |
| GATE2-T2 | 피드 신뢰도 재선정: 선정 기준(공식 기관·학회, 편집 책임이 분명한 언론·전문지; 개인 블로그·보도자료 재배포·출처 없는 "단독" 위주 매체 제외)을 DESIGN에 적고, 27개 피드 대조와 분야별 대체 후보 실수집(RSS/Atom만, RULE13). 후보 목록은 사용자가 확정 | — (2026-11-26 사용자 결정) | T1, T4 | done (2026-11-30 사용자 확정: 정책 미공개 대표 매체는 B로 인정, EE Times·더구루 제외, TechCrunch·Tom's Hardware 유지, 남긴 피드의 협찬 글은 `exclude_tags`·`exclude_keywords`로 거름(T4). 2026-12-01 사용자 결정: The Robot Report의 태그 없는 자사 행사 판촉과 ESS News는 사용자 승인 예외. 뺀 곳 The Decoder·인공지능신문·테크월드·EE Times·모터그래프·CleanTechnica·더구루·Robohub, 더한 곳 IEEE Spectrum(AI·반도체)·Ars Technica·WIRED·WardsAuto·디지털투데이·Canary Media·Science Robotics, 분류 피드로 바꾼 곳 AI타임스·Semiconductor Engineering·ESS News·로봇신문. 피드 27개 그대로. 2026-11-30 원문 시뮬레이션 AI 40·반도체 25·자동차 40·배터리 31·로봇 29건, 거른 항목 오탐 0. verifier 3회: 11-30 FAIL 6건·FAIL(범위) → 수정, 12-01 PASS with notes(Low 2건 → 수정). QA3는 v1.3.0) |
| GATE2-T3 | 대시보드 디자인과 제품 이름 "테크 노트": 공유 PPT의 디자인 언어로 `index.html`을 바꾸고 외부 글꼴을 뺀다(RULE10·RULE11 유지). README·DESIGN의 이름과 화면 설명, QA2 갱신. 칩 건수도 escape한다(GATE0에서 기각한 항목이 함께 막힘). 로컬 미리보기는 2026-11-26 사용자 확인 | DEFECT8 | — | done |
| GATE2-T4 | 협찬·공급사 글 거르기: 피드가 태그나 작성자로만 표시하는 협찬·백서·웨비나·자사 판촉 글(IEEE Spectrum `Type-sponsored`·`Type-whitepaper`·`Type-webinar`, MIT Technology Review `sponsored`, The Robot Report `Sponsored Content`, Energy-Storage.news `webinar`, 작성자 `TechCrunch Events`)을 `feeds.json` 최상위 `exclude_tags`로 거른다. 키워드 필터(RULE5)는 제목·요약만 봐서 못 거른다. 새 RULE18, RULE17 키 목록, 테스트. 같은 형식 검사에서 카테고리 `key` `all`을 거부한다 | DEFECT9 | — | done (RULE18. verifier 2026-11-30 PASS with notes: 작성자 여럿·email 형태, 테스트 3개 → 수정; 2026-12-01 재검토 PASS with notes: CLAUDE.md RULE3 문장 → 수정) |
| GATE2-T5 | GR2 판정안: v1.3.0·v1.3.1 QA 증거와 v1.3.1 뒤 7일 관찰(배포 간격, 예약 실행 수)로 종료 기준 확인. 검토 증거는 이미 있다: GR2 누적 검토(2026-12-05, verifier correctness, 범위 `d5f8a54..1054597`: PASS with notes, 지적 Low 2건은 문서로 GATE2-T6에서 정리, 의미 있는 변이 23개 모두 테스트가 잡음)와 T6 검토(2026-12-05, PASS with notes, Low 2건 → 수정). GR2 행 "다음 게이트를 위한 결정"에 GATE3 종료 기준과 티켓 | — | T6 | in progress |
| GATE2-T6 | 예약 시각을 정시에서 옮기고 횟수를 늘린다: `update.yml` cron `0 0,6,12,18 * * *` → `17 */3 * * *`(하루 8회). GitHub 문서는 정시를 고부하 시간으로 들고, 부하가 크면 대기 중인 job이 버려질 수 있으며 정시가 아닌 분으로 잡으라고 한다. RULE14 값 개정, DESIGN·RUNBOOK·대시보드 꼬리말 문구, RUNBOOK 릴리스 이력 v1.3.0 `published`. GR2 누적 검토 Low 2건도 문서로 정리한다(DESIGN에 `exclude_tags` `webinars`의 출처 Energy-Storage.news, 알려진 한계에 전체 0건 안내가 칩 클릭에 사라지는 것) | — (2026-12-05 사용자 결정, 위 문단) | — | done (RULE14 개정. verifier 2026-12-05 PASS with notes: GATE3 문장·DESIGN 시제 → 수정) |

종료 기준 (GR2):

- [ ] 무인 운영이 이어진다: 예약 수집이 사람 개입 없이 계속 성공하고, gh-pages 배포본(`data.json` `generated_at`)이
  하루 안에 갱신된다. 증거: `update.yml` run 기록과 배포본 시각.
  v1.3.1 뒤 7일 관찰(2026-12-05 12:23 ~ 12-12 12:23 UTC, 중간 집계 12-12 04:32 UTC; 최종 집계로 갱신): 예약 실행 13회 모두 성공,
  실행마다 피드 27개 `[OK]`·`[FAIL]` 0·155~167건, 실행마다 pages 배포 성공. 성공한 실행 사이 최대 간격 17h19m(12-11 09:15 →
  12-12 02:34 UTC; 정각 예약이던 v1.3.0 기간 최대 29h02m). 날짜별 예약 실행 12-05 1(12:23 뒤) · 12-06 2 · 12-07 3 · 12-08 2 ·
  12-09 1 · 12-10 2 · 12-11 1 · 12-12 1. 수동 실행은 창 시작의 v1.3.1 QA1(run 47519420006) 하나뿐이고, 사람의 push는 v1.3.1
  (12-05 12:23 UTC) 뒤 없다. 배포본 gh-pages `f39e8b8`, `generated_at` 2026-12-12T02:34:50Z.
  노트: cron은 하루 8회인데 실제 예약 실행은 하루 1~3회로, 정각 예약 때(11-26~12-05)와 비슷하다. GitHub가 예약 실행 대부분을 만들지 않는다.
  정시 수집은 보장하지 않으므로(RULE14) 이 기준은 배포 간격으로 본다(2026-12-12 사용자 결정, GR2 행).
- [x] 예약 워크플로가 60일 비활성으로 꺼지지 않거나, 꺼지는 조건과 되살리는 절차가 확인돼 있다.
  2026-12-12: 워크플로 6개 모두 `active`(`gh api repos/<owner>/news-radar/actions/workflows`). 꺼지는 조건(공개 레포에서 60일간 저장소
  활동 없음)과 상태 확인·되살리는 절차는 [RUNBOOK.md](RUNBOOK.md) "운영". 마지막 사람 push는 2026-12-05(v1.3.1).
- [x] 피드 추가·교체와 키워드 변경은 `feeds.json` 수정만으로 끝난다(코드 수정 없음, RULE3).
  반영은 릴리스로 master에 들어간 뒤 다음 예약 실행부터다([RUNBOOK.md](RUNBOOK.md)).
  GATE2-T2의 피드 재선정 커밋 `39e95a3`는 `feeds.json` 한 파일만 바꿨고(15+/15−), v1.3.0 QA1(run 46617769114)에서 바뀐 피드가 모두
  `[OK]`이고 entry가 0이 아니다(QA3). 협찬 글 거르기 값(`exclude_tags`·`exclude_keywords`)도 `feeds.json`에만 있다.
- [x] 죽은 피드 하나가 수집 전체를 막지 않는다(RULE4).
  `test_build_category_skips_a_feed_that_never_answers`, `test_collect_feed_times_out_on_silent_server`,
  `test_build_category_logs_fail_for_a_malformed_feed_without_entries`; `update.yml` `timeout-minutes: 15`. pytest 210 passed
  (CI run 47519405297, master `10444a6` = v1.3.1; 2026-12-12 develop `b3ebe17`에서도 210 passed). 관찰 기간에는 실패한 피드가 없었다.
- [x] 의존성 갱신이 Dependabot 자동 머지로 유지된다.
  자동 머지 실적: #10(2026-11-09 22:31 UTC, `dependabot-merge.yml` run 42712495698), #11(11-16 22:20 UTC, run 43968934634),
  #12(11-24 00:05 UTC, run 45294082117). #13은 `@dependabot rebase`가 무시돼 `needs-review`가 붙었고 수동 절차로 머지했다(`f79e7e5`, 11-24).
  지금 설정(`uv`만 월 1회, v1.1.0부터 master): 12-01 월간 실행 성공(Dependabot Updates run 46669814467, 갱신할 것이 없어 PR 0),
  `dependabot-merge.yml` 예약 실행 12-01~12-11 10회 모두 성공, 열린 보안 경보 0(12-12).
  노트: 지금 설정에서 실제 자동 머지는 아직 없다. 2027-01-01 월간 실행으로 확인한다(2026-12-12 사용자 결정, GR2 행).
- [x] `feeds.json` 형식 오류는 수집 전에 `[ERROR]`로 멈추고 배포하지 않는다(RULE17, GATE2-T1).
  `test_validate_config_reports_each_error_class`, `test_main_stops_before_collecting_on_an_invalid_config`, `test_check_from_the_command_line`
  등 RULE17 테스트; CI Verify 단계 `aggregate.py --check`(CI run 47519405297). 2026-12-12 develop `b3ebe17`: `--check` 통과(카테고리 5개, 피드 27개).
- [x] 모든 피드가 [DESIGN.md](DESIGN.md)에 적은 선정 기준을 충족하거나 사용자 승인 예외로 DESIGN에 기록돼 있고, 피드마다 운영 주체와
  남긴 이유가 적혀 있다(GATE2-T2. 예외 문구는 2026-12-05 사용자 결정, ESS News).
  2026-12-12 대조: `feeds.json`의 피드 27개가 모두 DESIGN "피드 선정" 표에 있고 표에만 있는 행은 없으며, 운영 주체·등급·넣은 이유 칸이
  모두 채워져 있다. 등급은 A·B이거나 사용자 승인 예외(ESS News, The Robot Report의 자사 행사 판촉, 2026-12-01 사용자 결정).
- [x] 배포본 대시보드가 제품 이름 "테크 노트"와 새 디자인이고, 페이지가 `data.json` 말고 외부 요청을 하지 않는다(GATE2-T3).
  v1.3.1 QA2(2026-12-05, headless Edge·KST, 배포본): 항목 모두 통과(제목 "테크 노트", 칩 5개, LAST SYNC = `generated_at`), 요청은
  페이지와 `data.json`뿐. 2026-12-12: 배포본 gh-pages `f39e8b8`의 `index.html`이 master와 같고, 외부 주소가 없다(아이콘은 `data:`).
- [x] 열린 결함 0.
  2026-12-12: 결함 표 DEFECT1~DEFECT9 모두 `fixed by`.

GATE2 밖(새 범위 결정이 필요한 것, 결함이 아님): 정시 수집(RULE14), RSS/Atom 없는 소스의 스크래핑(RULE13),
서버·DB·과거 수집 이력 보관(RULE15), 알림·계정 같은 새 기능.

## GATE3 — 최종 목표 상태: 죽은 피드가 드러난다

진입: GR2 pass. 배포본에 기사를 하나도 올리지 못한 피드를 이유와 함께 대시보드에 드러낸다(GATE0 관찰 "0건 피드"를 규칙으로).
판정은 실행 한 번의 결과와 피드 자신의 날짜로 하고 이력은 두지 않는다(RULE15). 경로와 판정 기준은 2026-12-12 사용자 결정(GR2 행).
목표 릴리스: v1.4.0. 아래가 성립하면 도달:

- 수집기가 실행마다 피드 상태를 판정해 `data.json`에 싣는다: 정상(배포본에 1건 이상), 요청 실패(RULE4 `[FAIL]`), entry 0,
  `max_age_days` 안의 entry 없음, 최근 entry가 있지만 필터·상한에 모두 빠짐. 판정 규칙은 새 RULE과 테스트로 고정된다.
- 배포본 대시보드가 정상이 아닌 피드를 카테고리·피드 이름·이유로 보여 주고, 모두 정상이면 그렇게 표시한다. 새 문자열도
  escape하고(RULE11) 외부 요청은 없다(RULE10).
- 피드 상태 판정이 수집과 배포를 바꾸지 않는다: 피드 하나가 실패해도 수집은 계속되고(RULE4), 전체 0건이면 배포하지 않는다(RULE16).
- 릴리스 뒤 배포본의 피드 상태가 그 실행 로그(피드별 `[OK]`·`[FAIL]`)와 배포본 출처별 건수에 맞는다.
- 열린 결함 0.

| 티켓 | 작업 | 닫는 결함 | 선행 | 상태 |
|---|---|---|---|---|
| GATE3-T1 | 피드 상태 판정: 수집 중에 피드마다 상태와 건수를 남기고 `data.json`에 피드 상태 목록으로 싣는다. 판정 단위(같은 이름의 피드가 여러 카테고리에 있음)는 여기서 정해 DESIGN에 적는다. 새 RULE, DESIGN `data.json` 형식, 테스트 | — (GR2 결정) | — | open |
| GATE3-T2 | 대시보드 피드 상태 표시: 정상이 아닌 피드 목록과 "모두 정상" 표시, escape(RULE11), README·DESIGN 화면 설명, RUNBOOK QA2 항목 | — (GR2 결정) | T1 | open |
| GATE3-T3 | GR3 판정안: v1.4.0 QA로 종료 기준 확인 | — | T2 | open |

## GR 기록

| GR | 날짜 | 판정 | 증거 | 다음 게이트를 위한 결정 |
|---|---|---|---|---|
| GR0 | 2026-11-10 | pass with notes (2026-11-10 사용자가 닫음) | 결함 리뷰(2026-11-10, 범위 `c8f2902..4b92135` 전체와 RULE1~RULE15, verifier 1 correctness: VERDICT FAIL, 지적 9건 중 4건이 DEFECT2~DEFECT5와 같음; 오프라인 실험 7건; 결과 DEFECT2~DEFECT6 등록, 기각 8건, RULE 공백 5건); 이 진단; v1.0.1(2026-11-03); pytest 16 passed(CI run 41605796586, master `5731e98`); `update.yml` 613회 전부 성공(2026-06-01~11-10), 최근 run 42733691513(피드 15개 `[OK]`, 117건) → pages run 42733735769 | 결정(2026-11-04, 사용자): DEFECT1은 GATE1에서 닫는다(GATE1-T1), 최종 목표는 GATE2. 결정(2026-11-10, 사용자): DEFECT2~DEFECT6도 GATE1에 두고 목표 릴리스를 v1.1.0으로 한다(GATE1-T2~T5, T7); 전체 0건이면 배포하지 않는다(GATE1-T6, 새 RULE); 문서·테스트 정리는 GATE1 티켓 하나(GATE1-T8); 0건 피드 표시·`feeds.json` 형식 검사·미래 날짜·키워드 부분 일치와 요약 태그는 관찰로 둔다. 남은 질문: 없음. GR0 닫힘(2026-11-10, 사용자). 결정(2026-11-24, 사용자): DEFECT2·DEFECT3이 배포본에 매 실행 나타나므로 T1·T2·T3·T7을 중간 릴리스 v1.1.0으로 먼저 내고, GATE1 목표 릴리스를 v1.2.0으로 바꾼다; GATE1-T4 값은 피드 타임아웃 30초·job 15분; 카테고리를 AI·반도체·자동차·배터리·로봇 5개로 바꾸고(GATE1-T10) 피드별 상한을 둔다(GATE1-T9), 새 게이트를 만들지 않고 GATE1에 넣는다 |
| GR1 | 2026-11-26 | pass (2026-11-26 사용자가 닫음) | 종료 기준 10개 모두 충족(GATE1 종료 기준의 v1.2.0 확인 줄). GR1 검토(2026-11-25, verifier correctness, 범위 `4b92135..3efaf34`: PASS with notes, Low 6건 → GATE1-T11, DEFECT7 등록·수정); T11 재검토(2026-11-26, verifier correctness, 범위 `3efaf34..4ca8515`: PASS with notes, Med 2건은 테스트 공백 → GATE1-T12, 변이 테스트로 확인); v1.2.0(2026-11-26, 태그 = master `d49d143`, CI run 45811577014 pytest 103 passed); QA1 run 45811738873(피드 27개 `[OK]`, `[FAIL]` 0, 192건, 배포 단계 실행) → gh-pages `e34093c` → pages run 45811810172; QA2(KST Node: "last sync" = `generated_at` 11:34 UTC, 칩 5개, 검색 192 → 5건), QA3(새 피드 entry 10~300), QA4(출처별 ≤ 8, 카테고리 ≤ 40); 열린 결함 0(DEFECT1~DEFECT7 fixed) | 결정(2026-11-26, 사용자): `update.yml` `timeout-minutes` 15 유지(RULE4 근거에 기록). 결정(2026-11-26, 사용자): GATE0 관찰 RULE 공백 4건 가운데 `feeds.json` 형식 검사만 GATE2에서 규칙으로 정한다(GATE2 조건 "피드 변경은 `feeds.json` 수정만으로 끝난다"를 안전하게 하려면 잘못된 값이 경고 없이 배포되지 않아야 한다. 지금 CI는 JSON 파싱만 본다). 0건 피드 표시·미래 날짜·키워드 부분 일치와 요약 태그는 관찰로 둔다(v1.2.0 배포 실행에서 0 entries 피드 0, 미래 시각 0, include 필터는 battery 하나). GATE2에 대시보드 디자인 개편(제품 이름 포함)과 분야별 신뢰도 기준의 피드 재선정을 넣는다. GR1 닫힘(2026-11-26, 사용자). 결정(2026-12-05, 사용자): v1.3.0 뒤 배포 간격이 하루를 두 번 넘어 GR2 판정 전에 예약 시각 조정(GATE2-T6, v1.3.1)과 7일 관찰을 넣는다; GATE2 종료 기준 "선정 기준 충족"을 "충족하거나 사용자 승인 예외로 기록"으로 고친다(ESS News); GATE2 뒤에 GATE3(죽은 피드 감지)를 최종 게이트로 둔다 |
| GR2 | 2026-12-12 | proposed: pass with notes | 종료 기준 9개 충족(GATE2 종료 기준의 확인 줄; 무인 운영은 중간 집계, 관찰이 끝나면 최종 집계로 갱신). 노트 2건: 예약 실행이 하루 1~3회에 그친다(배포 간격은 24시간 미만), 지금 Dependabot 설정의 첫 자동 머지는 아직 없다. GR2 누적 검토(2026-12-05, verifier correctness, 범위 `d5f8a54..1054597`: PASS with notes, Low 2건 → GATE2-T6, 의미 있는 변이 23개 모두 테스트가 잡음); T6 검토(2026-12-05, PASS with notes, Low 2건 → 수정); v1.3.0(2026-12-01, CI run 46617721011; QA1 run 46617769114 → gh-pages `1ae303e` → pages run 46617844023, 피드 27개 `[OK]`, 164건; QA2~QA4 통과); v1.3.1(2026-12-05, 태그 = master `10444a6`, CI run 47519405297 pytest 210 passed; QA1 run 47519420006 → gh-pages `0b53484` → pages run 47519453704, 피드 27개 `[OK]`, 160건; QA2·QA4 통과, QA3 해당 없음); 7일 관찰(예약 실행 13회 모두 성공, 최대 간격 17h19m, 중간 집계); 열린 결함 0 | 결정(2026-12-12, 사용자, 세션 권장안): (a) 예약 실행이 하루 1~3회에 그쳐도 "하루 안에 갱신"은 배포 간격(24시간 미만)으로 판단하고 노트로 남긴다. 횟수를 늘리는 다른 수단(외부 트리거 등)은 넣지 않는다(RULE14 그대로). (b) Dependabot 기준은 11월 자동 머지 실적, 매일 성공하는 `dependabot-merge.yml`, 12-01 월간 실행 성공으로 충족으로 보고, 지금 설정의 첫 자동 머지는 2027-01-01 월간 실행으로 확인한다. (c) GATE3: 죽은 피드는 대시보드에 드러낸다(성공한 실행의 로그는 아무도 보지 않고, 실패 알림은 피드가 고쳐질 때까지 실행마다 실패 메일을 낸다). 판정은 실행 한 번의 결과와 피드 자신의 날짜로 하고 이력은 두지 않는다(RULE15 그대로). 대상은 배포본에 0건인 피드이고 이유를 넷으로 나눈다: 요청 실패, entry 0, `max_age_days` 안의 entry 없음, 최근 entry가 있지만 필터·상한에 모두 빠짐(예: 2026-12-12 배포본의 자동차 TechCrunch). 함께 넣을 작은 후보는 없다. 종료 기준과 티켓은 GATE3 절 |

## 옛 ID 대응표

없음
