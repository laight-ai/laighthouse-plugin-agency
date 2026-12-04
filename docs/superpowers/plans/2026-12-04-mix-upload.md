# 믹스 업로드(`/mix-upload`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 믹스 엑셀 + `/mix-upload` 로 빈 달의 예산·목표를 믹스 행 = 세그먼트 1:1 로 채우고, 웹 grid 모양 승인 화면에서 확인 후 저장한다.

**Architecture:** 플러그인 쪽은 스크립트 없는 SKILL.md 하나(+ 등록). 백엔드 쪽은 MCP 승인 화면 단일 HTML 재작성과 plan view 에 `fees` 추가. 백엔드 작업은 report-backend 의 자유 입력 디멘션 작업이 머지된 뒤 시작한다.

**Tech Stack:** Claude Code 플러그인 스킬(한국어 markdown), Python 3.12 / pytest(두 레포), 순수 HTML·CSS·JS(MCP `ui://` 리소스).

**Spec:** `docs/superpowers/specs/2026-12-04-mix-upload-design.md`

## Global Constraints

- 스킬 이름 `mix-upload`, 위치 `plugins/laighthouse-agency/skills/mix-upload/SKILL.md`, 스크립트 없음.
- 저장은 승인 화면에서만. 스킬은 `apply_*`·`reject_*` 를 부르지 않고, 결과 직후 "저장했습니다"라고 말하지 않는다.
- 금액·목표는 파일 값 그대로(÷1.1, Gross↔Net, 재계산 금지). VAT·Gross/Net 근거가 없으면 묻는다.
- 반영 믹스 행 수 = 세그먼트 수. 겹치면 서버에 합치기를 맡기지 않고 멈추고 묻는다.
- 승인 화면 버튼 문구 "이대로 저장" / "거절", 위·아래 두 곳.
- `APPROVAL_UI_URI` 버전은 착수 시점 origin/main 값 + 1(설계 시점 v8 → v9).
- 플러그인 작업 위치: worktree `C:\Users\cliff\git\laighthouse-plugin-agency-mixUpload`, 브랜치 `feat/mix-upload`. 머지는 rebase.
- 자유 입력 디멘션 계약은 **미확정**(report-backend 세션 회신 대기). 계약에 기대는 단계(Task 2, 5)는 회신 전 착수 금지.

## Review Focus

- 매체 열만 있고 구분 열이 없는 믹스(매체당 한 행) → 디멘션 키 없이 매체 행만으로 1:1 이 되어야 한다(Task 1 시나리오 A).
- 같은 매체·같은 상품 두 행이 타겟만 다를 때 → 타겟 열을 키로 더해 둘로 남아야 한다(Task 2 시나리오 C).
- 이미 세그먼트가 있는 달 → 그 달 키 유지, 지우는 경로 없음(Task 1 시나리오 B).
- 승인 화면이 좁은 대화창에서 열 10개 이상 → 가로 스크롤 되고 왼쪽 고정 열이 따라와야 한다(Task 4 수동 확인).
- 빈 달 업로드에서 정상 줄이 기본 해제로 뜨는 것 → 자유 키 값은 기본 체크(Task 5 테스트).

---

## Part A — 플러그인 (지금 착수 가능)

### Task 1: `mix-upload` 스킬 추가 (ELT 키 기준) + 등록

**Files:**
- Create: `plugins/laighthouse-agency/skills/mix-upload/SKILL.md` (초안 `git show feat/monthly-target-import:plugins/laighthouse-agency/skills/monthly-target-import/SKILL.md` 에서 시작)
- Modify: `scripts/bundle_skills.py` (`SHARED_FILES` 에 `"mix-upload": ()`)
- Modify: `tests/test_skill_bundles.py:226-227` (스크립트 없는 스킬 집합에 `"mix-upload"`)
- Modify: `README.md`, `plugins/laighthouse-agency/README.md`, `plugins/laighthouse-agency/skills/skill-catalog/SKILL.md` (`version` 1.10.0 → 1.11.0, "예산 조정" 묶음에 한 줄)

**Interfaces:**
- Consumes: MCP `get_brand_list`, `get_monthly_target_grid`, `list_monthly_target_dimension_values`, `plan_monthly_target_import`(현재 스키마: `dimension_keys`, `rows[].dimensions`, `source_media`, goals 키에 `revenue`).
- Produces: SKILL.md 의 "3. 디멘션 키 정하기" 절 — Task 2 가 이 절만 고친다.

- [ ] **Step 1: 등록 테스트가 먼저 실패하게** — `tests/test_skill_bundles.py` 집합에 `"mix-upload"` 추가.
  Run: `python -m pytest tests/test_skill_bundles.py -q` → Expected: FAIL (`mix-upload` 폴더 없음).
- [ ] **Step 2: SKILL.md 작성** — 초안 복사 후 아래만 바꾼다.
  - frontmatter `name: mix-upload`, `version: "1.0.0"`, description 첫 문장에 "믹스 업로드", 트리거 문구: "믹스 업로드", "믹스 파일로 예산·목표 입력", "미디어 플랜 업로드", "월 예산·목표 엑셀 업로드", "이 믹스대로 예산 넣어줘".
  - 도구 표: `list_monthly_target_campaigns` → `list_monthly_target_dimension_values(brand_name, target_month, media, dimension)`.
  - 순서 3단계: spec "3. 디멘션 키 정하기" 중 **ELT 키만 쓰는 판**으로 — 빈 달은 믹스 구분 열과 뜻이 같은 `available_dimensions` 키를 고르고, 맞는 키가 없는 구분 열은 값(`dimensions`)에 믹스 글자를 넣어 1:1 이 되도록; 이미 키가 있는 달은 그 키 유지, 겹치면 겹친 행을 보여 주고 멈춘다; "반영 믹스 행 n개 → 세그먼트 n개" 안내.
  - 순서 5단계: spec "값 채우기"의 ELT 키 규칙. 순서 6단계: `available_media` 매핑, 원문 `source_media`.
  - 행 규칙 표: `campaign_name` → `dimensions`(키마다 값 하나, null 이면 제외), `goals` 키에 `revenue`.
  - 초안의 "둘 이상 비슷하면 묻는다" → "값이 애매하면 `match_confidence: "low"`", "승인하고 저장" → "이대로 저장", 안내 문구 "화면 맨 위의 [이대로 저장]을 눌러 주세요".
  - 예시: 캠페인명 열 대신 `dimension_keys: ["campaign_name"]` + `dimensions: {"campaign_name": ...}` 로 고친다.
- [ ] **Step 3: 등록** — `bundle_skills.py`, README 둘, skill-catalog 한 줄:
  `| | 믹스 업로드 | \`/mix-upload\` | 미디어 믹스 엑셀을 읽어 월 예산·목표를 채웁니다. 승인 화면에서 확인해야 저장됩니다 | "<브랜드> 1월 믹스 업로드해줘" |`
- [ ] **Step 4: 번들 재생성·테스트** — `python scripts/bundle_skills.py` 후 `python -m pytest tests -q` → Expected: 전부 PASS.
- [ ] **Step 5: dev MCP 로 수동 시나리오**(`laighthouse-dev` 도구, 저장 버튼은 누르지 않고 거절):
  - A: 빈 달 + 매체별 한 행 믹스 → 세그먼트 수 = 믹스 행 수, 전부 기본 체크.
  - B: 세그먼트가 있는 달 → `dimension_change` 없음, 그 달 키 유지.
  Expected: 두 시나리오 모두 안내에 "믹스 n행 → 세그먼트 n개"가 나오고 저장했다는 말이 없다.
- [ ] **Step 6: Commit**
  ```bash
  git add plugins/laighthouse-agency/skills/mix-upload scripts/bundle_skills.py tests/test_skill_bundles.py README.md plugins/laighthouse-agency/README.md plugins/laighthouse-agency/skills/skill-catalog/SKILL.md
  git commit -m "feat(skills): 믹스 엑셀로 월 예산·목표를 채우는 mix-upload 스킬을 더한다"
  ```

### Task 2: 자유 입력 디멘션 키 반영 (계약 회신 후)

**Files:** Modify `plugins/laighthouse-agency/skills/mix-upload/SKILL.md` (3·5단계, 예시), metadata version 1.1.0

**Interfaces:**
- Consumes: report-backend 자유 입력 디멘션 계약 — 자유 키 허용 방식, 자유 키 표시 필드명, 이름 길이·개수 제한. **착수 전 report-backend 세션 회신으로 확정.**

- [ ] **Step 1:** 계약을 spec "의존: 자유 입력 디멘션" 절에 실제 필드명으로 옮겨 적는다(가정 → 확정).
- [ ] **Step 2:** SKILL.md 3단계를 spec 전체판으로: 빈 달은 믹스 구분 열을 키로(머리글 글자 그대로, ELT 와 뜻이 같은 열은 ELT 키), 겹치면 가르는 열을 키로 추가, 그래도 겹치면 묻는다. 5단계 자유 키 값 = 믹스 글자 그대로.
- [ ] **Step 3:** `python -m pytest tests -q` PASS, dev MCP 시나리오 C(같은 매체·상품, 타겟만 다른 두 행 → 세그먼트 둘)와 A 재확인.
- [ ] **Step 4: Commit** `feat(skills): mix-upload가 믹스 구분 열을 자유 디멘션 키로 쓴다`

## Part B — report-backend (자유 입력 디멘션 머지 후 착수)

착수 전: report-backend origin/main 최신에서 새 브랜치(예 `feat/mixUploadApproveGrid`, 별도 worktree). 아래 줄 번호·필드는 설계 시점 기준이므로 머지 후 다시 확인한다.

### Task 3: plan view 에 매체별 수수료 추가

**Files:**
- Modify: `app/logics/monthly_target/plan_import/_plan.py` (view `body` 구성부, `_view_media` 근처)
- Test: `test/logics/monthly_target/plan_import/test_plan.py`

**Interfaces:**
- Produces: `view["fees"]: list[{"media": str, "fee_mode": str, "markup": float | None}]` — 이 계획이 건드리는 매체(`touched | missing` 매체)만, 그 달 grid(`after`)의 `fees` 값 그대로.

- [ ] **Step 1: 실패 테스트** `test_plan_view_lists_fees_of_touched_media` — 수수료가 있는 매체 하나·없는 매체 하나로 계획을 만들고 `view["fees"]` 가 건드린 매체만, grid 값 그대로 담는지 단언. 건드리지 않은 매체의 수수료는 없어야 한다.
- [ ] **Step 2:** `pytest test/logics/monthly_target/plan_import/test_plan.py -k fees -q` → FAIL
- [ ] **Step 3:** 구현.
- [ ] **Step 4:** 같은 명령 → PASS, `pytest test/logics/monthly_target -q` 전부 PASS.
- [ ] **Step 5: Commit** `feat(monthly-target-import): 승인 화면이 수수료를 보이도록 계획에 매체별 수수료를 싣는다`

### Task 4: 승인 화면을 웹 grid 모양으로

**Files:**
- Modify: `app/mcp_server/_ui/monthly_target_approve.html`
- Modify: `app/mcp_server/_tools_monthly_target.py` (`APPROVAL_UI_URI` 버전 +1)
- Test: 기존 MCP 도구 테스트 관례(`test/logics/mcp_tool/`)에 URI·리소스 제공 테스트가 있으면 갱신

**Interfaces:**
- Consumes: Task 3 의 `view["fees"]`; 기존 `lines`·`media`·`missing`·`dimension_change`·`excluded`·`reconciliation`·`dimension_keys`.

- [ ] **Step 1: 헤더 바** — 제목 "월 예산·목표 저장 미리보기 · {브랜드} {YYYY-MM}", 요약 "체크 a/b줄 · Net 합계 N원 · 확인 필요 k건"(Net 합계 = 매체 합계 표의 Net 합과 같은 함수, 확인 필요 = 체크된 줄 중 low_confidence·unknown_dimensions·warnings 중 하나라도 있는 줄), 버튼 "이대로 저장" "거절". 맨 아래에도 같은 버튼 묶음 — 두 묶음은 한 `refreshButtons()` 로 같이 갱신.
- [ ] **Step 2: 메인 표** — 머리줄 두 단(28px 묶음 "예산"·"월 목표" / 32px 열 이름: `매체`, 디멘션 키별 열, `Net 예산 (원)`, `수수료`, `Gross 예산 (원)`, 계획 줄에 나온 목표 지표만 `GOALS` 순서로 `라벨 (단위)`, `확인할 점`). 체크·매체·디멘션 열 `position: sticky; left`. 표 감싸개 `overflow-x: auto`.
- [ ] **Step 3: 값 셀** — 새 값, 기존과 다르면 변경 배경 + 아래 작게 `(기존 …)`, `→` 나열 제거. 수수료는 웹 `feeLabel` 과 같은 문구. "확인할 점"에 배지·경고(`PHRASES` 유지)·접힌 "원본 n줄 ▸"(row_labels/refs + notes).
- [ ] **Step 4: 아래 섹션** — 매체 합계·엑셀에 없는 기존 세그먼트·제외된 행·대조·처리 기준·빠진 매체·지워질 목표 경고를 같은 grid 스타일로. 동작(체크 → 매체 합계 재계산, apply/reject, 만료·stale, size-changed) 변경 없음.
- [ ] **Step 5: CSS** — laighthouse-web `origin/dev:src/components/marketing/goal-grid/GoalGrid.css` 의 `.gg-grid/.gg-row/.gg-hcell/.gg-num` 값과 웹 테마의 CSS 변수 실제 색을 라이트·다크 두 벌로 옮긴다.
- [ ] **Step 6:** `APPROVAL_UI_URI` 버전 +1, `pytest test -q -k "mcp or monthly_target"` PASS.
- [ ] **Step 7: 수동 확인** — dev 배포 후 Claude 에서 `/mix-upload` 로 열 10개 이상 계획을 띄워: 가로 스크롤·왼쪽 고정, 위 버튼 보임, 체크 변경 시 요약 갱신, 다크 모드. 저장은 dev 빈 달에서 한 번 눌러 웹 grid 와 같은지 확인.
- [ ] **Step 8: Commit** `feat(mcp): 월 목표 승인 화면을 웹 grid 모양으로 바꾸고 저장 버튼을 위에도 둔다`

### Task 5: 자유 입력 디멘션 표시 (계약 확정 후)

**Files:** Modify `app/mcp_server/_ui/monthly_target_approve.html`; (필요 시) `_plan.py` `_unknown_keys`; Test `test/logics/monthly_target/plan_import/test_plan.py`

- [ ] **Step 1: 실패 테스트** `test_free_key_values_are_not_unknown_and_selected_by_default` — 빈 달, `dimension_keys` 에 자유 키 하나 + ELT 키 하나, 자유 키 값은 마트에 없음 → 그 줄 `unknown_dimensions` 에 자유 키가 없고 `default_selected is True`. (자유 입력 작업이 이미 이렇게 만들었으면 이 테스트는 회귀 방지로만 둔다.)
- [ ] **Step 2–4:** FAIL 확인 → 구현(계약대로) → PASS.
- [ ] **Step 5: 화면** — 디멘션 머리글: ELT 키는 표시 이름, 자유 키는 글자 그대로. "마트 집행 없음" 배지는 ELT 키 값에만.
- [ ] **Step 6: Commit** `feat(mcp): 승인 화면이 자유 입력 디멘션을 마트 집행 없음으로 보지 않는다`
