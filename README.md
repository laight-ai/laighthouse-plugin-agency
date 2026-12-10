# laighthouse-plugin-agency

대행사 양식 보고서를 라이트하우스 MCP 데이터로 만드는 Claude 플러그인 마켓플레이스입니다.

## 설치

```
/plugin install laighthouse-agency --marketplace laight-ai/laighthouse-plugin-agency
```

이전 버전 Claude Code에서는 두 단계로 설치합니다.

```
/plugin marketplace add laight-ai/laighthouse-plugin-agency
/plugin install laighthouse-agency@laighthouse-agency
```

## 플러그인

| 플러그인 | 스킬 | 설명 |
|---|---|---|
| `laighthouse-agency` | `overall-summary` | 종합 리포트(HTML + 엑셀) — 시작일(기본: 전월 1일)부터 어제까지 |
| | `overall-summary-comment` · `-total` · `-tables` · `-history` · `-mix` | 종합 리포트의 섹션 하나만(Comment · Summary · 세부 표 · 캠페인 변경 이력 · Mix) |
| | `daily-report` | Daily 보고서(HTML) — 기준일 vs 전일·전주 동요일 |
| | `weekly-report` | Weekly 보고서(HTML) — 이번주 vs 전주, 월 누적 진척도 |
| | `monthly-report` | Monthly 보고서(HTML) — 대상 월 vs 전월, 예산·목표 달성 |
| | `creative-report` | 소재 성과 — 매체별 소재 TOP을 채팅 표로, 또는 썸네일 포함 보고서(HTML)로 |
| | `naver-search` | 외부 요인: 브랜드(자사·경쟁) 네이버 추정 검색수 비교(날짜 범위) |
| | `naver-news` | 외부 요인: 브랜드 네이버 뉴스 기사 수 비교 + 자사 주요 기사 4건 |
| | `naver-blog` | 외부 요인: 브랜드 네이버 블로그 글 수(제목 일치) 비교 + 자사 주요 글 4건 |
| | `weather-impact` | 외부 요인: 서울 일별 기온·강수·불쾌지수, 광고 클릭이 있으면 겹치기 |
| | `nextmonth-budget-planning` | 다음 달 예산 계획(HTML 보고서 + 채팅 평가) — 기준 달 실적 · 예산안 제안 · 피드백 반영 배분 비교, Claude 가 직접 작성. 조건 확인 후 새로 계산, 사용자 피드백 반영 · 되돌리기(잔여 예산은 처음부터 채운 배분) |
| | `mix-upload` | 믹스 업로드 — 대행사 미디어 믹스 엑셀 → 월 예산·목표(믹스 행 하나 = 세그먼트 하나, 승인 화면에서 확인해야 저장) |
| | `media-mix-backtest-check` | 예산안 백테스트 타당성 점검(HTML) — 과거 달 예산안을 그 시점 데이터로 다시 계산해 효율 추세 · 평소 월간 변동 폭 · 작년 흐름에 비춰 판정, 성과 검증 아님 |
| | `midmonth-budget-adjustment` | 월중 예산 조정(HTML) — 이번 달 남은 날의 예산을 매체별로 다시 배분하고, 월말 예상 성과(오차 범위) · 목표에 필요한 예산 범위 · 매체별 이번 달 성과 수준을 보인다 |
| | `app-guide` | 라이트하우스 웹 화면(app.laight.ai) 사용법 — 메뉴 위치, 매체 연동·파일 업로드·목표 설정 등 순서 안내(데이터 조회 없음) |
| | `owned-media-metrics` | 매체(TikTok·YouTube·Instagram·Facebook)별 수집 중인 오가닉 지표 목록 — 묶음 · 수집 방식 · 값 표를 채팅에 보여 준다(데이터 조회 없음) |
| | `campaign-budget-direction` | 캠페인 예산 방향(HTML) — 캠페인 하나의 과거 일별 실적으로 예산을 늘리는 쪽 · 줄이는 쪽 · 마진에 따라 다름 · 시험 제안 가운데 하나와 다음 변경폭을 알리고 광고비–ROAS 산점도를 보여 준다(`get_campaign_budget_direction`) |
| | `ad-preview-links` | 광고 미리보기 링크 — 브랜드 광고의 Meta 공유 링크·Google Ads 미리보기 링크를 광고별 표로 채팅에 보여 준다(`get_ad_preview_links`) |

자세한 내용은 [plugins/laighthouse-agency/README.md](plugins/laighthouse-agency/README.md)를 보세요.
