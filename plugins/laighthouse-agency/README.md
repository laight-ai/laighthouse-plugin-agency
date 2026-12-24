# laighthouse-agency

라이트하우스 MCP 연동 데이터를 대행사 양식 보고서(HTML)로 렌더링하는 Claude 플러그인입니다.

## 설치

```
/plugin install laighthouse-agency --marketplace laight-ai/laighthouse-plugin-agency
```

## 컴포넌트

| 유형 | 이름 | 설명 |
|------|------|------|
| MCP | laighthouse | `https://app.laight.ai/api/mcp` 연동 |
| 훅 | save_responses | laighthouse 응답 원본을 파일로 남긴다 — 각 스킬의 `assets/prepare.py`가 빌더 입력을 만든다 |
| 훅 | capture_ad_performance | `get_ad_performance`의 큰 응답을 파일로 저장하고 경로만 모델에 보여 준다(재타이핑 방지) |
| 훅 | capture_change_raw | `list_campaign_change_raw`(변경 이력 원본) 응답을 건수와 `next_cursor`만 보이게 바꾼다 |
| 훅 | ad_performance_domain | `get_ad_performance` 응답 뒤에 광고 성과 도메인 규칙(계약형 BRS, 광고집행/매출발생 상품 구분, 매체별 특이사항)을 세션당 한 번 넣는다(압축 뒤 다시 넣음) |
| 스킬 | overall-summary | 종합 리포트(HTML) + 같은 이름의 엑셀(.xlsx) 렌더링 |
| 스킬 | overall-summary-comment · -total · -tables · -history · -mix | 종합 리포트에서 섹션 하나만 뽑기(Comment / Total·Monthly Summary / Product·Target·Placement·Weekly·Daily 표 / Campaign History / Mix) |
| 스킬 | daily-report · weekly-report · monthly-report | Daily·Weekly·Monthly 보고서(HTML) 렌더링 |
| 스킬 | creative-report | 소재 성과 — 매체별 소재 TOP(광고비·CTR·ROAS 등)을 채팅 표로, 또는 썸네일 포함 보고서(HTML)로. 먼저 형태를 고르게 한다 |
| 스킬 | naver-search · naver-news · naver-blog · weather-impact | 외부 요인 보고서(HTML, 날짜 범위) — 네이버 검색량·뉴스·블로그, 서울 날씨(+광고 클릭) |
| 스킬 | nextmonth-budget-planning | 다음 달 예산 계획(HTML 보고서 + 채팅 평가) — 기준 달 실적 · 예산안 제안 · 피드백 반영 배분 비교, 사용자 피드백 반영 · 되돌리기, Claude 가 SKILL.md 의 뼈대대로 직접 작성 |
| 스킬 | mix-upload | 믹스 업로드 — 대행사 미디어 믹스 엑셀을 읽어 월 예산·목표를 채운다. `plan_monthly_target_import`로 승인 화면을 띄우고, 저장은 사용자가 화면에서 저장 버튼을 누를 때만 |
| 스킬 | media-mix-backtest-check | 예산안 백테스트 타당성 점검(HTML) — 과거 달 예산안을 그 시점 데이터로 다시 계산해 효율 추세 · 평소 월간 변동 폭 · 작년 흐름에 비춰 판정, 성과 검증 아님 |
| 스킬 | midmonth-budget-adjustment | 월중 예산 조정(HTML) — 이번 달 남은 날의 예산을 매체별로 다시 배분하고, 월말 예상 성과(오차 범위) · 목표에 필요한 예산 범위 · 매체별 이번 달 성과 수준을 보인다 |
| 스킬 | app-guide | 라이트하우스 웹 화면(app.laight.ai) 사용법 — 메뉴 위치, 매체 연동·파일 업로드·목표 설정 등 순서 안내(데이터 조회 없음) |
| 스킬 | owned-media-metrics | 매체(TikTok·YouTube·Instagram·Facebook)별 수집 중인 오가닉 지표 목록 — 묶음 · 수집 방식 · 값 표를 채팅에 보여 준다(데이터 조회 없음) |
| 스킬 | campaign-budget-direction | 캠페인 예산 방향(HTML) — 캠페인 하나의 과거 일별 실적으로 예산을 늘리는 쪽 · 줄이는 쪽 · 마진에 따라 다름 · 시험 제안 가운데 하나와 다음 변경폭을 알리고 광고비–ROAS 산점도를 보여 준다(`get_campaign_budget_direction`) |
| 스킬 | ad-preview-links | 광고 미리보기 링크 — 브랜드 광고의 Meta 공유 링크·Google Ads 미리보기 링크를 광고별 표로 채팅에 보여 준다(`get_ad_preview_links`) |
| 스킬 | skill-catalog | 라이트하우스 스킬 목록(이름·명령어·설명·요청 예시)을 채팅에 표로 보여 준다 — "스킬 목록", "어떤 스킬 있어" |

## 사용법

> "breezm 종합 리포트 만들어줘" → `overall-summary`
> "breezm 종합 리포트 7월 15일부터" → 시작일 지정(기본: 전월 1일, 366일까지)

> 모든 보고서의 날짜는 **데이터 마지막 날**이다(기본 어제). 오늘 이후 날짜로는 만들 수 없다.
> "breezm 종합 리포트 Mix만" → `overall-summary-mix` (Comment·Summary·표도 같은 식 — `overall-summary-comment`·`-total`·`-tables`)
> "breezm 종합 리포트 Product랑 Daily 표만" → `overall-summary-tables` (고른 표만)
> "breezm 캠페인 변경 이력만" → `overall-summary-history` (매체 변경 기록 → 일·미디어·대상·변경 사항 표)

> "breezm 데일리 보고서" → `daily-report` (기준일 기본: 어제)
> "breezm 주간 보고서" → `weekly-report` (기준일 = 데이터 마지막 날, 기본: 어제)
> "breezm 9월 월간 보고서" → `monthly-report` (대상 월 기본: 지난달)

### 다음 달 예산 계획 (1.12.0~, 계획 도구 1.24.0~)

> "다라세제 다음 달 예산 계획 보여줘" → `nextmonth-budget-planning` (내가 시작한 계획 목록에서 골라 결과를 본다)
> "다라세제 3월 실적으로 4월 예산 7천만 원 계획 세워줘" → `nextmonth-budget-planning` (조건을 확인받고 새로 계산 → 끝나면 배분 표와 의견)
> "네이버는 4월 1~10일에 하루 50만 원으로 고정해줘" → 피드백으로 옮겨 되묻고, 확인받으면 반영해 다시 계산

MCP 미디어믹스 계획 도구(`start_media_mix_plan`·`get_media_mix_plan`·`propose_media_mix_claim`·`apply_media_mix_claim` 등)를 쓰고,
Claude 가 `get_media_mix_plan` 응답의 `summary`로 증감률·비중을 `python3`로 계산한 뒤 SKILL.md 의 「HTML 뼈대」대로 HTML 을 직접 쓴다
(1.19.0~, 스크립트 없음). 표는 기준 달 실적 · 예산안 제안 · 피드백 반영 배분(피드백이 있을 때만)을 나란히 두고, 배분 칸마다 앞 묶음 대비
증감을 빨강(상승)·파랑(하락)으로 붙인다. 사용자 피드백은 되묻고 확인받은 뒤에만 반영하고, 되돌리기도 한다. 잔여 예산은 처음부터 채운 배분으로 보여 준다.
첫 보고서 뒤에는 다음 행동 선지(조건 넣기 · 배분 이유 듣기)를 번호로 보여 주고,
비용 대비 효과 곡선은 물을 때만 채팅으로 답한다. 날짜별 금액은 제공하지 않는다. SKILL.md 의 원본은 laighthouse-plugin-common
레포다 — 공통 레포에서 고친 뒤 `sync.py`로 가져온다. 이전 렌더러(`assets/build_report.py`·`mm_view.js`·`mm_view.css`와 그 테스트)는 git 태그
`archive/media-mix-html-renderer`에 있다(되살리기: `git checkout archive/media-mix-html-renderer -- <경로>`).

### 외부 요인 보고서 (1.9.0~)

> "현대카드 최근 2주 네이버 검색량" → `naver-search`
> "지난 2주 뉴스 얼마나 나왔고 주요 기사 뭐였어?" → `naver-news`
> "블로그에서 얼마나 얘기 나와?" → `naver-blog`
> "최근 2주 날씨가 광고 성과에 영향 줬는지" → `weather-impact`

입력은 브랜드와 날짜 범위(기본 어제까지 14일)다. 스킬은 MCP 도구 `get_external_context`(report-backend가 laighthouse-elt의
외부 맥락 데이터를 중계)를 1회 부르고(날씨는 `get_ad_performance`와 함께 2회), 저장 훅이 남긴 응답을 `assets/prepare.py`가
읽어 집계한다. 집계·HTML은 공통 킷 `shared/assets/external_context/`가 한다. 이 폴더와 스킬 4개의 원본은
laighthouse-plugin-common 레포다 — 여기서 고치지 말고 공통 레포에서 고친 뒤 가져온다(아래 "공통 레포" 참고).
외부 데이터 수집 대상이 아닌 브랜드는 도구가 "is not collected for external context"로 거절한다.
수치 회귀 비교와 자체 검사는 공통 레포의 `tests/`에 있다.

### Daily · Weekly · Monthly 보고서 구성

| 스킬 | 섹션 |
|---|---|
| daily-report | 일간 성과 요약(기본 8 KPI — 광고비·노출·클릭·CTR·VTR·조회수·CPM·CPV, 지표 메뉴로 추가·해제, 전일/전주 동요일) · Daily Summary(캠페인·광고그룹·광고 단위 급변 모니터링) · 매체별 최근 7일 추이(지표 드롭다운) · 성과 비교 표 |
| weekly-report | 월 누적 성과 요약(기본 8 KPI, 목표가 있으면 진척도 · 예산 소진율 등은 지표 메뉴) · Weekly Summary(소진·효율, 매체-캠페인) · 매체별 최근 5주 추이(지표 드롭다운) · 주간 성과 비교 표 |
| monthly-report | 예산 소진율 + 7 KPI(지표 메뉴로 추가·해제) · Executive Summary(소진·효율) · 6개월 추이(광고비 + 꺾은선 지표 선택) · 매체별 추이(지표 드롭다운) · 매체 비교(지표 메뉴) · 예산·목표 달성 표(매체-캠페인) |

- 호출은 두 번에 나눠 동시에 보낸다(차원 확인이 끝나야 표 데이터 차원이 정해진다). 응답 원문은 저장 훅 → `prepare.py`가
  빌더 입력과 요약 근거(`digest`)로 바꾼다 — 모델은 요약 문장만 쓴다.
- Chart.js는 `shared/assets/chart.umd.min.js` 한 벌을 HTML에 인라인한다(오프라인에서도 열린다).

### 종합 리포트 구성

1. **Daily Comment · Weekly Comment** — 전일 대비 급감 광고그룹, 소진·효율 관점 요약(빌더가 규칙으로 작성)
2. **Total Summary · Monthly Summary** — 미디어 → 디멘전 계층, 예산·소진율·진행율 + 목표 영역(e.* 목표·달성률)
3. **월·미디어 필터 + Product · Target · Placement · Weekly · Daily 표**
   - Placement는 브랜드가 노출 위치 차원(`placement` 등)을 제공할 때만 나온다.
4. **Mix** — 월 예산·CPM·CPC·VTR을 입력해 예상 노출·클릭·조회를 보는 계획표(입력값은 브라우저에 저장)

모든 표: 디멘전·지표 설정(선택·순서), ▼/▶ 접기와 `펼침` 단계 버튼, 엑셀로 복사(시트 아이콘·Ctrl+C), 오른쪽 목차.

### 엑셀 파일 (.xlsx)

HTML과 같은 폴더에 같은 이름의 `.xlsx`가 함께 생긴다(`~/Downloads/laighthouse-reports/{브랜드}_overall_summary_{기준일}.xlsx`).
빌더 1회 호출이 HTML과 같은 데이터·같은 계산 규칙으로 만든다 — 추가 MCP 호출·수치 옮겨 적기 없음, openpyxl 등 설치 불필요.

| 시트 | 내용 |
|---|---|
| Summary | Total Summary · Monthly Summary(예산·소진율·목표 영역) · Daily/Weekly Comment |
| By Media | Product · Target · Creative(소재 차원이 있을 때) · Placement |
| By Date | Weekly · Daily |
| Mix | 계획표 — 월 예산·CPM·CPC·VTR(파란 글씨)을 고치면 예상치가 수식으로 다시 계산된다 |
| Raw | 표 데이터 원자 행(일 × 차원) — 필터·피벗용 |

엑셀 생성이 실패해도(예: 같은 파일이 엑셀에 열려 있음) HTML 보고서는 그대로 만들어진다.
수수료가 있는 브랜드는 Net 기준 엑셀 `…_net.xlsx`도 함께 생긴다(같은 이름의 `.xlsx`는 Gross 기준).

### 브랜드 비종속 동작

- 실행 시작에 차원 목록을 확인하고, 지표 키는 첫 응답의 지표 목록에서 정한다(prepare.py가 같은 규칙으로 다시 확인). 브랜드가 제공하지 않는 차원(상품·노출 위치 등)은
  묻지 않고 보고서에서 조용히 빠진다.
- 예산·목표는 `get_target_progress_v2`(전체·매체·캠페인 단위)에서 읽는다. 목표가 없으면 빈칸이다.
- 광고비·예산은 서버가 알려 주는 브랜드 기준(`fee_basis` — Net 또는 Gross)으로 온다. 수수료가 있으면 종합·Weekly·Monthly 보고서 머리말에
  `광고비·예산 기준 [Gross][Net]` 토글이 생긴다(처음 보기는 브랜드 기준). 환산 규칙과 옛 서버 규칙은 `shared/references/mcp-tools.md` 2절,
  구현은 `shared/assets/fees.py`, 자체 검사는 `python3 tests/test_fees.py`·`tests/test_fee_builders.py`.
- 렌더링 부품은 공용 킷 `shared/assets/report_kit.*`와 스킬의 `assets/overall_summary.js`에 있다.

## 요약 가이드 (비개발자 편집)

Daily·Weekly·Monthly·소재 요약 문단을 **무엇을 어떻게 쓸지**는 스킬마다 `guides/`의 파일이 정한다. 이 파일들은 노션 페이지의 사본이다 —
비개발자는 노션에서 고치고, 개발자가 Claude에게 **"노션 가이드 반영해줘"**라고 요청해 레포로 가져온다.

- 노션: [프롬프트 및 레포트 라이브러리 › TBWA 리포트 스킬](https://app.notion.com/p/40760c83bb7e81548812f6ecf1fca3af) › "TBWA: 요약 가이드 라이브러리" DB

| 가이드 | 레포 파일 | 노션 |
|---|---|---|
| Daily Summary | `skills/daily-report/guides/daily-summary.md` | [링크](https://app.notion.com/p/40760c83bb7e814a973ad9803168fcd6) |
| Weekly Summary | `skills/weekly-report/guides/weekly-summary.md` | [링크](https://app.notion.com/p/40760c83bb7e8144a8b3cda1029e3893) |
| Executive Summary (Monthly) | `skills/monthly-report/guides/executive-summary.md` | [링크](https://app.notion.com/p/40760c83bb7e81888aa3f5ca1ded7618) |
| 소재 Summary | `skills/creative-report/guides/creative-summary.md` | [링크](https://app.notion.com/p/40f60c83bb7e81068638ce773a924328) |

**반영 절차** (Claude가 한다)

1. DB에서 `현재 버전` ≠ `레포 반영 버전`인 행을 찾는다.
2. 그 페이지의 "🟢 현재 가이드" 코드 블록 내용을 그대로 레포 파일에 옮긴다 — 첫 줄 주석(원본 링크·버전·날짜)만 새 버전으로 바꾼다.
   코드 블록 밖의 메모는 옮기지 않는다.
3. 홈키파 등 저장된 build.json의 `digest`로 고치기 전·후 가이드에 따라 요약을 한 번씩 써서 나란히 보여 준다.
4. 브랜치·PR을 만들고(PR 본문에 노션 변경 사항), 머지 후 노션의 `레포 반영 버전`을 새 버전으로 바꾼다.

가이드에는 문구·작성 규칙만 둔다. 근거 데이터(`digest`)·빌더 입력 형식·실행 순서는 섹션 문서와 SKILL.md(개발자 담당)가 정한다.

## 스킬 폴더 사본 (Cowork)

Claude 데스크톱 Cowork는 스킬 폴더를 하나씩 따로 올린다(`/mnt/skills/plugins/laighthouse-agency:<스킬>`). 플러그인 루트의
`shared/`와 옆 스킬 폴더는 함께 올라가지 않으므로, 스킬마다 필요한 공용 파일을 `skills/<스킬>/shared/`에 복사해 둔다
(overall-summary-* 하위 스킬은 overall-summary의 `assets/`·문서도 `assets/`·`references/`로 넣는다). 원본은 플러그인 루트의
`shared/`와 `skills/overall-summary/`이고 사본은 손으로 고치지 않는다 — 원본을 고친 뒤 `python3 scripts/bundle_skills.py`를 실행해
사본까지 같은 커밋에 넣는다. 다만 `common.json`에 적힌 경로는 공통 레포의 사본이므로 공통 레포에서 고친다(아래 "공통 레포").
스킬 문서는 스킬 폴더 밖(`../`)을 가리키지 않는다. 검사: `python3 tests/test_skill_bundles.py`
(사본이 원본과 같은지, 스킬 폴더만 따로 떼어 내도 스크립트가 공용 파일을 찾는지).

## 공통 레포

레포 루트 `common.json`에 적힌 파일의 원본은 laighthouse-plugin-common 레포다. 어느 파일을 어느 태그로 가져오는지는
레포 루트 `common.json`에 적혀 있다. 공통 레포에서 고치고 태그를 붙인 뒤 `common.json`의 `version`을 바꾸고, 레포 루트에서
`python3 ../laighthouse-plugin-common/sync.py`로 가져온 다음 `python3 scripts/bundle_skills.py`를 실행한다.
사본이 어긋나면 CI(`.github/workflows/common-check.yml`)가 실패한다.
공통 레포에서 받는 스킬의 SKILL.md `metadata.version`은 그 스킬이 마지막으로 바뀐 공통 레포 태그를 따르므로 이 레포에서 올리지 않는다.
플러그인 릴리스 버전(`plugin.json`·`marketplace.json`)은 공통 레포 태그를 새로 받을 때도 올린다.

## MCP 서버

- **이름**: laighthouse
- **타입**: HTTP (Streamable HTTP transport)
- **URL**: `https://app.laight.ai/api/mcp`
- **인증**: oauth2.1
