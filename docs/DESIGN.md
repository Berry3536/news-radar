# 설계

## 목적과 범위

**테크 노트**(Tech Note, 저장소 `news-radar`)는 AI · 반도체 · 자동차(전기차·자율주행·내연기관·국제 규제) · 배터리 · 로봇 분야에서
공신력 있는 매체(아래 "데이터와 흐름"의 피드 선정 기준)의 RSS를
**GitHub Actions가 주기적으로 수집**해 **GitHub Pages**가 정적 페이지로 보여 주는 **무료 · 서버리스** 개인용 대시보드
(https://berry3536.github.io/news-radar/). 백엔드/DB가 없으며, 설정은 `feeds.json` 한 파일만 고치면 된다(코드 수정 없음, RULE3. 피드를 바꾸면 아래 "피드 선정" 표도 고친다).

범위 밖: RSS/Atom이 없는 소스(RULE13), 정시 수집 보장(RULE14), 서버·DB·과거 수집 이력(RULE15).

## 구조

평면 구조(`.claude/kit.json` `layout: "script"`): 수집기는 모듈 하나(`aggregate.py`), 대시보드는 파일 하나(`index.html`)라
레이어·import-linter 계약이 없다.

| 파일 | 맡는 것 |
|---|---|
| `feeds.json` | 카테고리·피드·키워드·태그 필터·한도 설정. 정상 운영에서 고치는 유일한 설정 파일(RULE3) |
| `aggregate.py` | 수집기(Python 3.13, `feedparser`, RULE9). 피드 단위 실패 격리, `[OK]`/`[FAIL]` 로그(RULE4) |
| `index.html` | 단일 파일 대시보드(인라인 CSS·JS, 외부 JS·글꼴 없음, RULE10). 화면은 아래 "화면" |
| `data.json` | 수집 결과. 로컬에서 생성되고 git이 추적하지 않는다. 배포본은 `gh-pages` 브랜치에만(RULE1) |
| `pyproject.toml` / `uv.lock` / `.python-version` | 의존성(`feedparser`, 개발용 pytest·ruff), uv로 잠금, Python 3.13 |
| `tests/test_aggregate.py` | `aggregate.py` 단위 테스트(외부 네트워크 없음. 피드 타임아웃은 127.0.0.1의 응답 없는 가짜 서버로) |
| `.github/workflows/update.yml` | 예약 수집 → `gh-pages` 배포(RULE2) |
| `.github/workflows/ci.yml` | ruff · `py_compile` · pytest · `feeds.json` 형식 검사(`aggregate.py --check`, RULE17). 공개 레포라 단독 CI(RULE12) |
| `.github/workflows/dependabot-merge.yml` | Dependabot patch/minor PR 자동 머지(stark-kit 생성물) |
| `README.md` | 사람용 소개와 빠른 시작 |

**화면**(`index.html`). 위에서부터 머리표(`TECH NOTE · RSS DIGEST`), 제목 "테크 노트", 가는 회색 선, 부제, 분야 칩("전체"와
카테고리마다 건수)과 검색 칸(제목·출처). 그 오른쪽(좁은 화면에서는 부제 아래)의 짙은 칸 하나에 "LAST SYNC"(`generated_at`을
UTC로, DEFECT1)와 전체 건수. 본문은 카테고리마다 열 하나로, 머리에 `data.json` 순서의 번호(01~)·이름·보이는 건수, 항목마다
제목(`http(s)` 링크만 링크로, RULE11)·출처·상대 시각(마우스를 올리면 브라우저 시간대의 발행 시각). 칩 하나를 고르면 그 열이
화면 폭을 쓰고 항목이 여러 열로 놓인다. 불러오는 중·전체 0건·검색 결과 없음은 회색 안내 칸, 불러오기 실패는 검은 테두리 안내 칸.

디자인 언어: 흰 바탕, 글자 `#1A1A1A`·`#2B2B2B`, 보조 글자 `#6B6B6B`·`#767676`(흰 바탕 대비 4.5:1 이상), 선 `#D6D6D6`·`#EBEBEB`,
반경 4px. 색은 포인트색 `#D98A1E` 하나로, 6시간 안의 기사 표시(굵은 시각 앞 작은 네모)에만 쓴다. 짙은 바탕(`#1A1A1A`)은 수집 상태
칸과 선택된 칩뿐. 글꼴은 시스템 한글 글꼴(맑은 고딕 등), 숫자와 영문 머리표는 Arial. 넓은 화면에서 세 열, 좁아지면 두 열·한 열이 된다.

## 데이터와 흐름

```
┌─────────────────────┐     cron (3h, :17 UTC)     ┌──────────────────┐
│  GitHub Actions      │ ─────────────────────────▶ │  aggregate.py     │
│  (.github/workflows) │                            │  feedparser로 수집 │
└─────────────────────┘                            └────────┬─────────┘
            ▲                                                │ 생성
            │ gh-pages 브랜치로 force push                      ▼
            │                                          ┌──────────────┐
            └──────────────────────────────────────── │  data.json    │
                                                       └──────┬───────┘
                                                              │ fetch
                  ┌────────────────────────────┐              ▼
   브라우저 ◀───── │  GitHub Pages (index.html)   │ ◀───── data.json 서빙
                  └────────────────────────────┘
```

1. `update.yml`이 체크아웃하고(예약 실행은 기본 브랜치 `master`, 수동 실행은 고른 ref) `uv sync --locked` 후 `aggregate.py`를
   실행한다.
2. `aggregate.py`가 `feeds.json` 형식을 검사하고(RULE17, 틀린 곳이 있으면 수집하지 않고 종료 코드 1) 카테고리마다 피드를 읽어,
   항목마다 기간(RULE6) → 태그·작성자(RULE18) → 키워드(RULE5) → 중복(RULE7) 순으로 거른 뒤 최신순 정렬, 피드별 상한, 카테고리 상한(RULE8)을 적용해
   `data.json`을 쓴다.
3. 워크플로가 `index.html` + `data.json` + `.nojekyll`을 새 저장소의 커밋 1개로 만들어 `gh-pages`에 force push한다(RULE2).
   이 배포 단계는 `master`에서 돈 실행만 하고(`if: github.ref == 'refs/heads/master'`), 앞 단계가 실패하면 돌지 않는다(RULE16).
   다른 ref로 수동 실행하면 수집만 하고 배포하지 않는다. `master`/`develop`에는 봇 커밋이 남지 않는다(RULE1).
4. GitHub Pages가 `gh-pages` `/`(root)를 서빙하고, 브라우저의 `index.html`이 `data.json`을 캐시 없이 fetch해 그린다.

`feeds.json` 형식:

| 키 | 뜻 | 형식 | 없을 때 |
|---|---|---|---|
| `max_age_days` | 이보다 오래된 항목 제외, 날짜 미상은 유지(RULE6) | 0보다 큰 정수 | 14 |
| `max_items_per_category` | 카테고리당 최대 노출 수(RULE8) | 0보다 큰 정수 | 40 |
| `max_items_per_feed` | 한 카테고리 안에서 피드(출처 이름) 하나가 차지할 수 있는 최대 건수. 카테고리 상한보다 먼저 건다(RULE8) | 0보다 큰 정수 | 8 |
| `feed_timeout_seconds` | 피드 요청 타임아웃(초). 연결, TLS 핸드셰이크, 소켓 읽기 한 번마다 걸리고(응답 전체 시간·DNS 조회는 아님), 넘으면 그 피드만 실패(RULE4) | 0보다 큰 정수 | 30 |
| `exclude_tags` | 협찬·광고 표시. 항목의 태그(RSS `<category>`, Atom `category`의 `term`)나 작성자가 이 값 하나와 같으면(값 전체, 대소문자 무시) 모든 카테고리에서 버린다(RULE18). 요약에만 표시가 있는 글은 카테고리 `exclude_keywords`로 거른다 | 비어 있지 않은 문자열의 목록 | 빈 목록 |
| `categories` | 카테고리 목록. 비어 있으면 전체 0건이라 배포하지 않는다(RULE16) | 목록 | 필수 |
| `categories[].key` / `label` | 내부 식별자 / 화면 표시명 | 비어 있지 않은 문자열. `key`는 카테고리끼리 달라야 하고 `all`(대시보드의 "전체" 보기 값)은 안 된다 | 필수 |
| `categories[].include_keywords` / `exclude_keywords` | 키워드 필터(RULE5) | 비어 있지 않은 문자열의 목록(문자열 하나는 안 된다) | 빈 목록 |
| `categories[].feeds[]` | `{ "name", "url", "tz" }`. 카테고리마다 주제 피드를 넣고, 주제가 섞인 피드는 키워드로 거른다 | 목록(비어도 된다) | 필수 |
| `categories[].feeds[].name` / `url` | 화면의 출처 이름이자 피드별 상한을 세는 단위(RULE8, 같은 이름이면 상한을 같이 센다) / 피드 주소 | 비어 있지 않은 문자열 / 앞뒤 공백 없이 `http://`·`https://`로 시작하고 호스트가 있는 URL | 필수 |
| `categories[].feeds[].tz` | 원문에 시간대가 없는 발행 시각을 읽을 고정 UTC 오프셋(예: `"+09:00"`). 시간대가 적힌 시각에는 쓰지 않는다(RULE6). 같은 피드를 여러 카테고리에 넣으면 항목마다 적는다 | `±HH:MM` | UTC |

`aggregate.py`는 수집 전에 이 표대로 검사한다(RULE17): 표에 없는 키(오타 `include_keyword` 등)는 오류, 키에 적은 `null`은
값으로 보고 검사한다(기본값을 쓰려면 키를 뺀다), `true`·소수·숫자로 읽히는 문자열(`"14"`)은 정수가 아니다. 한 객체 안에 같은 키가
두 번 있으면 읽기 실패다. 검사만 하려면 `uv run python aggregate.py --check`(네트워크 없음, CI도 같은 명령).

**피드 선정**(GATE2-T2, 2026-11-30 판정). 피드는 아래 기준을 통과한 매체만 넣는다. 피드를 더하거나 바꾸면 이 기준으로
판정해 아래 표를 고친다.

- **A 1차·공식**: 학회·학술지, 대학·연구기관, 표준·정부·국제기구, 비영리 연구기관이 내는 자기 연구·뉴스. 기관 홍보실(대학
  뉴스 오피스, 기업 연구 블로그)은 자기 홍보라 넣지 않는다.
- **B 편집 책임이 분명한 언론·전문지**: (1) 운영 주체와 발행인·편집 책임자가 확인되고, (2) 실명 기자의 자체 취재·분석이
  꾸준하며(보도자료 단신이 섞여도 된다), (3) 편집·윤리·정정 정책을 공개했거나 자율규제 기구(IPSO, 인터넷신문자율심의기구,
  한국신문윤리위원회 등)에 서약했다. (3)이 없어도 그 분야의 오래된 대표 매체이고 법적 책임자·편집진이 공개돼 있으면 넣고
  표에 "정책 미공개"로 적는다. 사이트가 자동 접속을 막아 정책 페이지를 열지 못한 곳은 외부 자료(위키백과·업계 기사·검색 발췌)로
  확인하고 "정책 미확인"으로 적는다.
- **넣지 않음**: 개인·그룹 블로그, 검증 없는 기고 플랫폼, 보도자료 재배포 위주(기사의 약 3/4 이상이 보도자료형이고 자체 취재가
  드묾), 기자 이름 없는 기사 위주, 출처 없는 단독·루머 위주이거나 공개된 자료를 옮긴 기사에도 `[단독]`을 붙이고 원문을 링크하지
  않는 매체, SEO 콘텐츠 팜, 운영을 멈췄거나 다른 피드와 내용이 같은 피드.
- **피드 단위**: 매체가 A·B여도 피드에 협찬·백서·웨비나·자사 판촉 글이나 기업이 직접 쓴(기업 바이라인) 보도자료가 섞이면
  거른다(기자가 보도자료를 받아 쓴 단신은 B (2)대로 둔다). 태그나 작성자로 표시되면 `exclude_tags`(RULE18), 요약에 표시되면
  ("brought to you by …") 카테고리 `exclude_keywords`(RULE5)로 거른다. 표시가 없거나 그런 글이 많아 거를 수 없으면 그 글이
  빠진 분류 피드를 쓰고, 그런 피드가 없으면 넣지 않는다.
- **사용자 승인 예외**: A·B나 피드 단위 조건에 맞지 않지만 사용자가 넣기로 정한 피드는 등급 칸에 "사용자 승인 예외"로 적고,
  맞지 않는 조건과 넣은 이유·결정 날짜를 넣은 이유 칸에 적는다.
- 독자층(소비자·스타트업 매체)은 기준에 넣지 않는다. 소유 구조의 이해관계는 표에 주의로 적는다.

| 분야 | 출처 | 운영 주체 | 등급 | 넣은 이유 |
|---|---|---|---|---|
| AI | MIT Technology Review | MIT 소유 비영리 회사 | B | 편집 가이드라인(정정 표기, 이해충돌, 협찬 표기) 공개. 협찬 글(태그 `sponsored`)은 `exclude_tags`로 거른다 |
| AI | IEEE Spectrum | IEEE(전기전자공학자협회) 회원지 | B | 편집진과 사실 확인 절차, 공학 기술 해설. 협찬·백서·웨비나(태그 `Type-sponsored`·`Type-whitepaper`·`Type-webinar`)는 `exclude_tags`, 요약의 "brought to you by"는 `exclude_keywords`로 거른다 |
| AI | TechCrunch | TechCrunch Media LLC(2025년 Yahoo에서 Regent로) | B, 정책 미공개 | 편집진 실명, 스타트업·투자 분야 자체 취재. 자사 행사 판촉(작성자 `TechCrunch Events`)은 `exclude_tags`로 거른다 |
| AI | Ars Technica | Condé Nast | B, 정책 미확인 | 자체 기자의 기술 보도, 잘못된 기사를 철회한 정정 이력(2026-02) |
| AI | WIRED | Condé Nast | B, 정책 미확인 | 주요 기술 잡지(1993 창간), 자체 취재 |
| AI | AI타임스 | ㈜에이아이타임스 | B | 윤리강령, 인터넷신문자율심의기구 서약, 실명 바이라인. AI기술 섹션 피드(전체 피드는 국내 보도자료형 산업 기사가 많다) |
| 반도체 | Semiconductor Engineering | Sperling Media Group LLC | B, 정책 미공개 | 반도체 설계·공정 전문 기자들의 자체 기사. Top Stories 피드(전체 피드에는 공급사 직원 블로그가 섞인다) |
| 반도체 | Tom's Hardware | Future plc | B, 정책 미확인 | IPSO 회원(소개 페이지 본문이 열리지 않아 검색 발췌로만 확인), 편집진 실명. 반도체 태그 피드 |
| 반도체 | IEEE Spectrum | IEEE | B | AI와 같음. 반도체 주제 피드 |
| 반도체 | 디일렉 | 주식회사 디일렉 | B | 윤리경영 원칙 공개, 실명 전문기자의 자체 분석. 반도체 섹션 피드 |
| 자동차 | Electrive | RABBIT PUBLISHING GmbH | B, 정책 미공개 | 2011년부터 전기차 전문 보도, 편집장(법적 책임자)·편집진 공개 |
| 자동차 | WardsAuto | Informa TechTarget(Industry Dive) | B, 정책 미공개 | 자동차 산업 전문지, 편집진 실명(2025-10 Automotive Dive와 편집국 통합) |
| 자동차 | Just Auto | GlobalData Plc | B | 편집 원칙(독립성, 정정, 협찬 표기, IPSO 편집 강령) 공개 |
| 자동차 | TechCrunch | AI와 같음 | B, 정책 미공개 | 교통·자율주행 분류 피드 |
| 자동차 | ICCT | International Council on Clean Transportation(비영리 연구기관) | A | 차량 배출·연비 규제 연구 |
| 자동차 | 전자신문 | ㈜전자신문사(1982 창간) | B | 한국신문윤리위원회 서약, 고충처리 공개. 모빌리티 섹션 피드. 주의: 2023년부터 더존ICT그룹 계열 |
| 자동차 | 디지털투데이 | 주식회사 헥토미디어 | B | 윤리강령·정정보도 내역 공개, 인터넷신문자율심의기구 서약. 모빌리티 섹션 피드. 주의: 헥토그룹 계열 |
| 배터리 | Energy-Storage.news | Solar Media Ltd(Informa) | B, 정책 미확인 | 에너지 저장 전문지, 편집진 실명. 협찬 웨비나(태그 `webinar`·`webinars`)와 자사 간행물 안내(태그 `publications`)는 `exclude_tags`로 거른다 |
| 배터리 | ESS News | pv magazine group | 사용자 승인 예외 | 법적 책임자·편집진 공개, 실명 기자의 에너지 저장 보도. 정책을 공개하지 않았고 2024년 창간이라 B (3)의 예외(그 분야의 오래된 대표 매체)에 맞지 않지만, 태양광 전문지 pv magazine을 내는 발행사의 매체라 2026-12-01 사용자 결정으로 넣는다. Grid-scale 분류 피드(전체 피드에는 기업이 쓴 보도자료가 섞인다) |
| 배터리 | Electrive | 자동차와 같음 | B, 정책 미공개 | 배터리·연료전지 분류 피드 |
| 배터리 | Canary Media | Canary Media, Inc.(비영리 뉴스룸) | B | 후원자 편집 개입 금지·정정 표기 정책, 후원자 공개. 에너지 전반이라 키워드로 거른다 |
| 배터리 | 디일렉 | 반도체와 같음 | B | 배터리 전용 피드가 없어 전체 피드를 키워드로 거른다 |
| 로봇 | IEEE Spectrum | IEEE | B | AI와 같음. 로봇 주제 피드 |
| 로봇 | The Robot Report | Arrowfly LLC(구 WTWH Media) | B, 정책 미공개, 사용자 승인 예외 | 로봇 산업 전문지, 편집진 실명. 협찬 글(태그 `Sponsored Content`)과 eBook(태그 `eBooks`)은 `exclude_tags`로 거른다. 표시 없이 섞이는 자사 행사 판촉(예: Robotics Summit 연사 모집, 태그 `Uncategorized`)은 거르지 못해 피드 단위 기준에 맞지 않지만, 드물고 대체할 분류 피드가 없어 2026-12-01 사용자 결정으로 둔다(알려진 한계) |
| 로봇 | 로봇신문 | 로봇신문(2013 창간, 법인명 미표기) | B, 정책 미공개 | 국내 로봇 전문 일간, 실명 기자, 해외 기사에 출처 매체 표기. 로봇 섹션 피드 |
| 로봇 | TechCrunch | AI와 같음 | B, 정책 미공개 | 로봇 분류 피드 |
| 로봇 | Science Robotics | AAAS(Science 계열) | A | 동료 심사 학술지 |

`data.json` 형식(수집기 → 대시보드 경계): `generated_at`(UTC ISO 8601), `categories[]` = `{ key, label, count, items[] }`,
`items[]` = `{ title, link, source, published }`(`link`는 `http`/`https` 절대 URL 또는 빈 문자열(RULE11), `published`는 UTC ISO 8601
또는 `null`). 요약과 태그·작성자는 필터에만 쓰고 내보내지 않는다. 대시보드는 `link`가 `http://`·`https://`로 시작할 때만 제목을 링크로 그린다.

외부 경계: 피드 사이트(HTTP, 실패는 피드 단위로 격리), GitHub Actions(예약 실행, `GITHUB_TOKEN`으로 `gh-pages` push),
GitHub Pages(정적 서빙). 대시보드는 `data.json` 말고 외부에 요청하지 않는다(RULE10).

## 오류 모델

| 오류 | 처리 | 보이는 곳 |
|---|---|---|
| `feeds.json` 읽기·파싱 실패(파일 없음, JSON 문법 오류, UTF-8이 아님, 한 객체 안에 같은 키가 두 번) | `[ERROR] feeds.json 로드 실패: <원인>` 후 종료 코드 1 → 워크플로 실패, 배포 단계를 건너뛰어 직전 배포본이 남는다. CI가 같은 검사(`aggregate.py --check`)를 미리 돌린다 | CI 실패, Actions run 실패 |
| `feeds.json` 형식 오류(RULE17): 필수 키 누락(`categories`, 카테고리 `key`·`label`·`feeds`, 피드 `name`·`url`), 표에 없는 키(오타 `include_keyword`), 목록이 아닌 `categories`·`feeds`, 목록 대신 문자열로 쓴 `include_keywords`·`exclude_keywords`·`exclude_tags`(`"robot"`), 문자열이 아니거나 빈 키워드·태그, 0보다 큰 정수가 아닌 한도(`max_age_days: "two weeks"`, `null`, 숫자로 읽히는 문자열 `"14"`, 소수, `true`, `max_age_days` 0 이하, `max_items_per_category` 0·음수, `max_items_per_feed` 0 이하, `feed_timeout_seconds` 0 이하), 빈 `key`·`label`·`name`, 카테고리 `key` 중복이나 `all`, `http`/`https`가 아니거나 호스트가 없는 피드 `url`(빈 `url` 포함), `±HH:MM`이 아닌 피드 `tz`(`"KST"`, `"+9"`) | 수집 전에 파일 전체를 검사해 문제마다 `[ERROR] <위치>: <문제>` 한 줄(위치 예 `categories[3](battery).feeds[1](디일렉).tz`, 번호는 0부터), 끝에 `[ERROR] feeds.json 형식 오류 N건: ...`을 남기고, 네트워크 요청 없이 종료 코드 1 → 배포 단계를 건너뛰어 직전 배포본이 남는다. 피드 하나의 `tz` 오류도 실행 전체를 멈춘다(RULE6). CI가 같은 검사를 네트워크 없이 돌려(`aggregate.py --check`) 릴리스 전에 잡는다 | CI 실패, Actions run 실패, run 로그 `[ERROR] <위치>: <문제>` |
| 피드 하나 실패(예외, 또는 `bozo`이면서 entry 0개) | 그 피드만 건너뛰고 계속(RULE4) | run 로그 `[FAIL] <카테고리> / <피드>: <원인>` |
| 피드가 응답하지 않음(연결·핸드셰이크·읽기 대기가 `feed_timeout_seconds`를 넘음) | 그 요청을 끊고 그 피드만 건너뛰고 계속(RULE4) | run 로그 `[FAIL] <카테고리> / <피드>: ... timed out`(응답 대기: http 피드는 `timed out`, https 피드는 `The read operation timed out`. 연결·TLS 단계에서 끊기면 `bozo: <urlopen error ... timed out>`) |
| 수집 job이 `timeout-minutes`(15분)를 넘음(피드 타임아웃이 끊지 못하는 멈춤) | GitHub가 job을 취소한다. 배포 단계가 돌지 않아 직전 배포본이 남는다 | Actions run 취소 |
| 수집 결과가 전체 0건(피드가 모두 실패, 필터가 전부 걸러냄, 카테고리 없음) | `[ERROR]` 후 `data.json`을 쓰지 않고 종료 코드 1 → 배포 단계를 건너뛰어 직전 배포본이 남는다(RULE16). 카테고리 하나만 0건이면 그대로 게시 | Actions run 실패, run 로그 `[ERROR] 수집된 항목이 0건...`. 대시보드는 직전 배포본("last sync"가 멈춤) |
| 항목의 날짜를 해석할 수 없음(피드 `tz`로 옮기면 날짜 범위를 넘는 시각 포함) | 그 항목만 날짜 미상으로 유지, 정렬 맨 뒤(RULE6). 피드는 계속(RULE4) | 대시보드 "날짜 미상" |
| 항목 링크가 `http`/`https` 절대 URL이 아님(`javascript:` 같은 다른 스킴, 기준 URL 없이 남은 상대 링크, URL로 나눌 수 없음) | 항목은 남기고 링크만 빈 문자열로 내보낸다. 중복 키는 제목(RULE7). 대시보드도 `http(s)://`로 시작하지 않는 링크는 `href`에 넣지 않는다(RULE11) | 대시보드에서 그 항목 제목이 링크 없는 글자로 보인다. 로그에는 남지 않는다 |
| 대시보드가 `data.json`을 못 받음 | 오류 안내(HTTP 상태 포함) | 대시보드 검은 테두리 안내 칸 |

수집은 피드 단위로 fail-open(RULE4), 설정 오류(읽기·파싱 실패, 형식 오류, RULE17)와 전체 0건은 배포 쪽으로 fail-closed(직전
배포본 유지, RULE16)다. 형식 검사는 형식과 값의 범위만 본다: 형식이 맞는 URL이 죽었거나 RSS가 아니면 수집 때 그 피드만
`[FAIL]`(RULE4)이고, 아무 항목도 고르지 못하는 키워드는 경고 없이 쓰인다.

## 알려진 한계

- 원문 시각에 시간대가 있는지는 ISO 8601과 RFC 2822 형식으로만 판정한다(`aggregate.lacks_tz`). 그 밖의 형식(예: 연도가
  맨 뒤인 asctime, 시간대 이름이 가운데 있는 문자열)은 피드의 `tz`가 잘못 적용되거나 적용되지 않을 수 있다. 지금 `tz`를 쓰는
  피드 5개(4개 사이트, 2026-11-30 확인)의 형식(`2026-11-30 18:07:57`)은 정확히 처리된다.
- 같은 기사가 한 카테고리의 두 피드에 있으면 먼저 나열된 피드의 사본이 남고(RULE7), 그 사본이 피드별 상한(RULE8)에
  잘리면 다른 피드의 사본도 남지 않는다(다른 피드에 칸이 있어도). 지금 `feeds.json`은 카테고리 안 피드의 사이트가 모두 달라
  일어나지 않는다(GR1 검토 2026-11-25, GATE2-T2 목록으로 2026-11-30 다시 확인).
- 피드 타임아웃은 연결·TLS 핸드셰이크·소켓 읽기 한 번마다 걸린다. 조금씩 계속 보내는 서버나 DNS 조회 지연은 job 한도
  15분까지 수집을 붙잡을 수 있고, 그 실행은 배포하지 않는다(RULE4).
- 예약 실행은 정해진 시각에 돌지 않는다. 정시 예약(00·06·12·18시 UTC, v1.3.0까지)은 실측으로 수 시간 늦게 시작했고 하루 2~4회,
  2026-12-02~04에는 하루 1~2회만 실행돼 배포본이 최대 29시간 갱신되지 않았다. v1.3.1부터는 3시간마다 17분에 예약한다(RULE14,
  ROADMAP GATE0 관찰·GATE2-T6). 그래도 건너뛰는 실행은 있을 수 있고, 효과는 관찰로 확인한다.
- 공개 레포에서 60일간 저장소 활동이 없으면 GitHub가 예약 워크플로를 끈다. 확인·재활성은 [RUNBOOK.md](RUNBOOK.md) 운영.
- 예약 실행은 기본 브랜치 `master`의 파일을 쓴다. `feeds.json` 변경은 릴리스로 `master`에 들어간 뒤부터 반영된다.
- 피드 선정(위 "피드 선정")은 2026-11-30 시점 매체 정보로 사람이 판정한 것이고 자동 검사는 없다. 협찬 글은 그날 확인한
  표시(`exclude_tags`의 태그·작성자, 카테고리 `exclude_keywords`)로만 걸러져, 매체가 표시를 바꾸거나 표시 없이 섞으면 그대로
  보인다. The Robot Report의 자사 행사 판촉은 표시가 없어 지금도 보인다(2026-11-30 원문에서 배포되는 8건 중 1건, 사용자 승인 예외).
- 피드 URL은 바뀌거나 죽을 수 있다. 실패는 `[FAIL]`로 보이지만, 정상 응답에 entry가 0개인 피드는 `[OK] 0 entries`로
  남아 구별되지 않는다(ROADMAP GATE0 관찰).
- 한도 값에는 상한이 없다(RULE17은 0보다 큰 정수만 본다). 날짜·소켓이 다룰 수 없을 만큼 큰 값(예: `max_age_days` 1000000)은
  형식 검사를 통과한 뒤 수집 전에 `[ERROR]` 없이 traceback(`OverflowError`)으로 끝난다(종료 코드 1, 배포하지 않음).
- 전체 0건이면 직전 배포본이 그대로 남아(RULE16), 대시보드만 봐서는 수집이 멈춘 것을 알기 어렵다. "last sync" 시각과
  Actions run 실패로 본다. 전체 0건 `data.json`을 로컬에서 열면 "수집된 항목이 없습니다" 안내가 나오지만, 칩을 누르면 안내가
  사라지고 빈 열만 남는다. 그런 파일은 배포되지 않아 고치지 않았다(GR2 누적 검토 2026-12-05).
- 대시보드 검색은 제목과 출처만 본다(요약은 `data.json`에 없다).
- RSS/Atom만 수집한다(RULE13). 과거 수집 결과는 남지 않는다(RULE15).
