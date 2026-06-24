<!--
Starter template for assignments/<slug>/ASSIGNMENT.md.
Phase 1 of grade workflow copies this into the new assignment folder and fills in placeholders.
Fields marked REQUIRED must be set before Phase 3 (Grade) can start.
Replace all <placeholder> values and remove TODO lines as you go.
-->

# assignments/<slug>/ASSIGNMENT.md

Per-assignment notes for `<slug>`. Generic conventions live in the repo-root `AGENTS.md` and `docs/`; this file holds only what is specific to this assignment.

## Meta

- **Course / term**: <e.g. 자료구조 2026-1>
- **Assignment name**: <e.g. "함수와 모듈" homework>
- **Roster size**: <N students>
- **Created**: <YYYY-MM-DD>
- **Owner**: <user email or TA name>

## Batch grading endpoint  *(REQUIRED — set in Phase 0)*

How Phase 3 `grade.py` calls the model. Pick one — `grade workflow` Phase 0 asks the user which.

- **Choice**: <`local sLM` | `LLM API`>
- **`--api-base`**: <e.g. `http://localhost:8080/v1` or `https://api.openai.com/v1`>
- **Model name**: <e.g. `qwen2.5-coder-32b-instruct` or `gpt-4o-mini`>
- **Auth**: API key in env var `<e.g. OPENAI_API_KEY>` (for local servers, often any string like `lm-studio`)
- **Workers**: <N — must match endpoint parallelism cap; see `docs/references/llm-endpoint.md`>
- **Timeout**: <seconds; default 600. **Raise if any question has a large code body / sub_item ≥ 5 / endpoint is a reasoning model** — measure during Phase 3 preflight on the heaviest unit and add headroom>
- **Retry timeout**: <seconds; default 120. Used only for the one JSON-only repair retry after malformed output; keep shorter than Timeout>
- **Endpoint response field**: <`content` (standard) | `reasoning_content` (gemma-thinking, qwen-thinking, deepseek-r1 등)> — confirmed by Phase 3 preflight curl
- **`</think>` strip required**: <yes | no> — true when reasoning model emits both thinking + final answer in `reasoning_content`

If batch model changes mid-course → bump `runNN` and re-grade. Don't mix models in one run.

### Environment verification  *(Phase 3 preflight 때 driver agent가 자동 기록)*

Phase 3 preflight에서 driver agent가 실측·계산해서 채움. 사용자는 Phase 0에서 endpoint 선택만 하면 됨 — 아래는 driver agent의 검증 결과 기록 공간. Frontier API (Anthropic / OpenAI 등) 면 대부분 "N/A — API가 처리" 로 빠르게 채워짐.

- **Timeout kill 동작**: <preflight 결과>
  - 예: "slow mock 대상 1회 호출 → 605s에 `ok=false` 반환, kill chain 정상"
  - 또는: "streaming + per-recv 30s — inter-chunk timeout 트리거 확인"
  - 또는: "frontier API, urllib socket timeout 으로 충분"

- **Prompt 토큰 vs context window**:
  - 추정 최대 prompt 토큰: <학생 최장 답안 × 최대 문항 기준>
  - Endpoint context window: <e.g. 65k / 128k / 200k>
  - 초과 위험 시 truncation policy: <e.g. "Pre 단계에서 큰 출력 truncate"; "N/A — 여유 충분">

- **`--max-prompt-tokens` 상한**: <driver agent 설정값>
  - frontier API 예: "50k (input $X/MTok × 50k → 호출당 비용 상한 $Y)"
  - 로컬 sLM 예: "60k (ctx 65k − 4k headroom)"
  - 초과 시: `prompt_oversized` 로 ok=false 처리, API 비용 발생 차단

- **장시간 배치 liveness**: <driver agent 판단>
  - 예: "예상 wall-clock 8h → 외부 liveness layer 설치"
  - 또는: "예상 wall-clock 15분 → 불필요"
  - 또는: "frontier API, 내장 timeout 충분"

- **Preflight 에서 관찰된 기타 quirk**:
  - 예: "empty response 관찰됨 → `failed_empty` 분류 추가"
  - 또는: "없음"

## LMS-specific notes

- **Submission filename pattern**: <e.g. `{name}_{user_id}_{...}.ipynb`>
- **LMS bulk-score upload template path**: <e.g. `post/final/lms_template.csv`; gitignored>
  - This file is the SSOT for "who is enrolled" — must list every enrolled student.
  - `fill_final_scores.py` uses it as `--template`.
- **학번 / 이름 / 점수 컬럼명**: <학번=<col>, 이름=<col>, 점수=<col>>
- **Student matching key**: `(학번, NFC(이름))` — both must agree. *(default; override only if assignment has documented reason)*
- **Missing-student policy**: `0` (explicit zero written into LMS upload). *(default; override only if LMS treats blank/absent differently)*
- **Per-question column requirements**: total only. *(default; override if LMS expects `Q1, Q2, …, total`)*
- **Special LMS quirks**: <e.g. "Eclass rejects scores > max_points even by 0.5; round before upload">



## Rubric specifics

- **Source format**: <e.g. lecturer markdown table, JSON export, etc.>
- **Sub-question structure**: <which questions split, how>
- **Special scoring rules**: <e.g. "Q3 is binary 0/3", "Q5 max-out at 10 even if sub_items sum higher", etc.>

## Critique configuration

Overrides for the defaults in `docs/harness/critique.md`. Leave blank to inherit defaults.

- **Outlier threshold (σ)**: <default ±2>
- **Reasoning min length**: <default 20 chars>
- **Near-duplicate similarity threshold**: <default 0.9 cosine>
- **`run_student_code` tool enabled**: <`yes` | `no`>
- **Per-question opt-outs**: <e.g. "Q1: skip outlier check (binary)">

## Special-case logic

Anything driver agent needs to know but isn't in the generic docs. Examples:
- "Q7 was reworded after submissions closed; treat both interpretations as valid"
- "Student `2023XXXX` submitted on disk because LMS broke for them — handled manually in preprocess"
- "Image-heavy questions: endpoint accepts `image_url` data-URL only, not HTTP URL"

### Optional opt-ins

- `multiple_submissions_auto_label_priority`: `[...]` — if set, preprocess may auto-pick the first matching label from this list (e.g. `["final", "최종", "v2"]`) when a student has multiple submissions, instead of routing to `review_queue`. Default off (safer). Use only when expected multi-submit count is high enough that manual review is impractical.

## Run history

| run | model | date | N graded | notes |
|---|---|---|---|---|
| run01 | <model> | <YYYY-MM-DD> | <N> | <e.g. "pilot 5명, prompt v1"> |
| run02 | <model> | <YYYY-MM-DD> | <N> | <e.g. "전체 배치, prompt v2"> |

## Open items / TODO

- TODO: <e.g. "Q5 sub-question 합 검증">
- TODO: <e.g. "critique false-positive 비율 측정">
