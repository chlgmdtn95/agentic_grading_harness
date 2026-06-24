# post/ stage blueprint

Postprocessing: merged JSON → CSV/HTML → static manual review → applied-score audit → LMS upload CSV/XLSX.

## Inputs

- `grade/runs/run{NN}/merged/*.json` (or `critiqued_merged/` when present)
- `pre/rubric.json` (for HTML labels and max-score totals)
- **LMS bulk-score upload template** (REQUIRED) — the file you'll upload final scores into. Treat it as the source of truth for "who is enrolled". Must list every enrolled student, including non-submitters.

## Standard flow

The default flow has **three** required steps. The manual-review path is conditional — invoke it only when grade-critique flagged items, instructor wants to override scores, or policy effects (kill_rule / non_submitter) need to be reviewed before LMS upload.

```bash
# REQUIRED — LLM results → reports/ → LMS upload
python3 post/scripts/export_csv.py  --run-dir grade/runs/run{NN} --rubric pre/rubric.json
python3 post/scripts/export_html.py --run-dir grade/runs/run{NN} --rubric pre/rubric.json
python3 post/scripts/fill_final_scores.py \
    --run-dir grade/runs/run{NN} \
    --rubric-meta pre/rubric_meta.json \
    --template post/final/{lms_roster}.{csv,xlsx} \
    --output   post/final/{lms_roster}_scored.{csv,xlsx}
```

`fill_final_scores.py` applies policy (kill_rule, non_submitter, explicitly_skipped) and writes the LMS-shape file in one step. No separate `apply_final_scores.py` indirection unless manual overrides are in play.

### Conditional: manual-review path

Invoke only when one of these is true:
- grade-critique left non-trivial unresolved items
- instructor wants to override LLM scores per rubric item
- policy effects need per-student waivers (e.g. excuse a kill_rule trigger)

```bash
# Static manual review UI (read-only edit interface, writes post/final/run{NN}.csv)
python3 post/scripts/export_manual_review.py --run-dir grade/runs/run{NN} \
    --rubric pre/rubric.json --output post/reports/manual_review.html

# After instructor saves run{NN}.csv:
python3 post/scripts/apply_final_scores.py \
    --run-dir grade/runs/run{NN} --rubric-meta pre/rubric_meta.json \
    --overrides post/final/run{NN}.csv \
    --output    post/final/run{NN}_applied.csv

# Final HTML with overrides applied (optional — for instructor archive)
python3 post/scripts/export_html.py --run-dir grade/runs/run{NN} \
    --rubric pre/rubric.json --override-csv post/final/run{NN}_applied.csv

# Then fill_final_scores.py reads run{NN}_applied.csv instead of merged/ directly.
```

Do not scaffold manual-review scripts for assignments that don't need them. For test runs with ≤5 students or batches where critique cleared all findings, the three required steps are the entire post stage.

## Scripts

### `export_csv.py`
- `merged/*.json` → `post/reports/run{NN}.csv` (student × question scores; sub_question values summed within their `question_index`).
- Header: `student, Q1, Q2, …, total, manual_grading` — the `manual_grading` provenance column is always present (`Y` if any of the student's units has `manual_grading=true`, empty otherwise). A score-only CSV without provenance leaves CSV-only reviewers blind to human overrides.

### `export_html.py`
- `merged/*.json` → HTML report (summary table + on-demand per-student detail + per-rubric-item reasoning).
- Output location:
  - No `--override-csv` → `post/reports/run{NN}.html` (LLM original)
  - With `--override-csv` → `post/final/run{NN}.html` (manual adjustments applied)
- Options:
  - `--rubric pre/rubric.json` — max points and question labels
  - `--override-csv post/final/run{NN}.csv` — apply manual scores, mark cells with a "manual" badge

For medium/large classes, do **not** render every student's full grading detail into one giant HTML page. The standard review layout should be:

- Main `run{NN}.html`: full-student summary table, review flags, failed units, and a detail opener per student.
- Detail pages or fragments: one file per student under a stable subdirectory such as `reports/details/{student_id}.html`.
- The main page loads one selected student detail at a time, e.g. via an iframe or lightweight client-side fetch. This keeps the report responsive while still making every student's detailed feedback available.
- `needs_review` students should be easy to identify from the summary table and should show review reasons before the successful grading details in the loaded detail view. Include both `ok=false` failures and automatic zeroing such as `kill_rule` / policy-based auto-zero, because users may need to verify false positives before final scores.

The HTML visual design itself (card structure, color choices, table styles) is not specified by this harness — design it to the course context and ask the user to review one sample.

**Table-layout guidance (generic):** when a table column holds long free-text content (URLs, student responses, feedback), give it an **explicit fixed width** rather than relying on the browser's auto-layout — auto-layout collapses long-content columns and overflows the page. Persistent controls (filters/search/legend) should stay reachable while scrolling. Status values render better as a colored chip/badge than as raw text. These are principles only — concrete widths, CSS properties, and palette belong to the course context.

**Manual-grading provenance must be visible in HTML, not just CSV.** Rows where any unit has `manual_grading=true` carry a "manual" badge in the summary table, and per-unit reasoning blocks tagged manual are visually distinct (e.g. a tinted background). Same applies to `policy_zero` / kill-rule rows: the row's policy effect and the original `graded_score` must both be visible without opening a detail page.

### `export_manual_review.py`

Generates a static `post/reports/manual_review.html` before LMS export. Static file by default; don't introduce a server unless the assignment genuinely needs one.

**Required behavior (downstream depends on these):**
- Supports both **question-level and rubric-item-level overrides**. Export column names must be stable so `apply_final_scores.py` can read them; the canonical schema is `manual_Q{N}`, `manual_Q{N}__<sub_item_slug>`, `manual_total`, `manual_note`, `manual_review_done`.
- **`manual_review_done` is independent of score edits** — an instructor confirming "this row is fine as graded" must be expressible without touching any score.
- **Audit trail is file-based.** Browser `localStorage` may help in-progress, but the canonical edit record is the downloaded/saved CSV; `apply_final_scores.py` reads files, not browsers.
- Seed `post/final/run{NN}.csv` from the automatic report before manual edits. Before regenerating anything under `post/final/`, back up the existing final CSV to a timestamped file.

**Layout (suggested, not enforced):** compact and operator-oriented — student selection, submitted work, and per-rubric-item score controls visible at once; filters for grading failures / policy auto-zero / unreviewed. Specific pane arrangement, dropdown vs side list, color choices, etc. are up to the implementer and the course context — ask the user to review one sample before reusing across runs.

### `apply_final_scores.py`
- Converts the manual review CSV into an applied-score audit file before LMS upload.
- Computes deterministic final per-question scores and total score using a documented precedence order.
  - First, compute the **graded_score** (the score reflecting normal grading + instructor manual review, ignoring policy):
    1. rubric-item manual scores, if present and complete
    2. question-level manual score
    3. automatic/critiqued score
  - Then, compute the **final_score** (the score that will be uploaded to LMS):
    4. policy override (kill_rule, non_submitter policy, invalid evidence link, etc.) sets `final_score` if the policy says the LMS-facing score must differ from `graded_score`.
    5. **Manual policy waiver wins over policy override.** If `manual_policy_waiver=true` (or an explicit `manual_total` is set alongside `manual_note` explaining the exception), keep `final_score = graded_score` and record the waiver reason in `final_score_reason`. This lets the instructor say "this student's kill-rule trigger is excused".
  - When `final_score != graded_score`, `final_score_reason` is required.
- Warn or fail if `manual_total` does not match the sum of applied per-question scores, unless the assignment explicitly allows total-only overrides.
- Output `post/final/run{NN}_applied.csv` with at least:
  - `graded_score`: normal grading/manual rubric review before policy overrides
  - `final_score`: score that will be uploaded to LMS
  - `final_score_reason`: human-readable reason when `final_score != graded_score`
  - policy flags such as `kill_rule_applied`, `link_validity_applied`, or `non_submitter_policy_applied` when relevant

### `fill_final_scores.py`
- Maps `(student, final_score)` from `--report` into the `--template` LMS upload shape and writes `--output`.
- **Audit CSV column set (standard).** Alongside the LMS upload file, emit an audit CSV whose columns include at minimum: roster name, per-Q scores, `graded_score`, `final_score`, `final_score_reason`, `manual_grading`, and (when external evidence checks ran) a per-student evidence-link status + URL summary. Driver agents debugging a single student's final score should never need to open more than this one file plus the merged JSON.
- **Defensive parsing of upstream JSON.** `pre/critique/decisions.json` and similar critique outputs can carry assignment-specific sections that downstream consumers don't know about. Treat unrecognized top-level keys, missing optional sections, and non-dict shapes as no-op rather than crashing. A `fill_final_scores` that hard-fails because critique added a new finding category blocks the LMS upload.
- Matching key: exact full student ID + Unicode-normalized roster full name (`(학번, NFC(roster_name))`). Submission names are aliases only; do not match LMS upload rows against notebook/display aliases unless preprocessing recorded the alias-to-roster mapping.
- **Template I/O is format-preserving**: if `--template` is `.xlsx`, read with openpyxl and write `.xlsx` (preserves formatting, formula cells, hidden columns). If `.csv`, read/write CSV. Do **not** internally convert xlsx→csv→xlsx — the round trip loses column widths and styling LMS sometimes relies on. Korean CSV may have BOM — read with `encoding="utf-8-sig"`.
- **Score audit columns**: keep the LMS-required score column populated with `final_score`. Append rightmost audit columns such as `graded_score`, `final_score`, `final_score_reason`, and policy flags. Whenever `final_score != graded_score`, write a note explaining why.
- **Reconciliation policy** — every student in `--template` must end up with a row in `--output`. Classify each template row into:

  | Bucket | Definition | Default action | Score cell value |
  |---|---|---|---|
  | `graded` | Matched against `--report`, score present | Use graded score | `<int>` |
  | `not_yet_graded` | In submissions but no row in `--report` yet (partial run) | Skip (don't write); preserve template's original cell | unchanged |
  | `explicitly_skipped` | Submitted but excluded from grade (`ok=false` after retries, non-ipynb after review_queue resolution, etc.) | Use score from `final/run{NN}.csv` if user filled it; else write empty string `""` | `""` or user-filled |
  | `non_submitter` | In template but never appeared in `pre/data/submissions/` | Apply **missing-student policy** (default `0`; per-assignment override in `assignments/<slug>/ASSIGNMENT.md`) | `0` (or policy value) |
  | `unmatched` | Template row could not be resolved (ID/name mismatch) | Mark as `error` → user fills manually | `"ERROR"` |

  `non_graded_submission` (legacy single-bucket name) is **split into `not_yet_graded` + `explicitly_skipped`** so partial runs don't get confused with finished-but-excluded students.

### Evidence-link review artifacts

If external evidence links can affect final scores, keep link review independent from grading:

- link extraction/validation outputs live under `post/reports/` or assignment-specific pre-review outputs
- one unified HTML/CSV should include both valid and invalid links, with invalid/missing entries sorted first and filterable
- if invalid links trigger a policy zero, `apply_final_scores.py` sets `final_score=0`, preserves `graded_score`, and writes `final_score_reason`
- network validation is never implicit; the user must request it and define the invalid condition

**"Valid" means viewable evidence, not HTTP 2xx.** Many share hosts (chat assistants, drive previews, paste services) return 200 OK for a generic shell, a "this conversation is private", a login redirect, or an empty share — none of which prove the student's evidence is actually reachable to a reviewer. The check must inspect host-specific markers (per share host: the share URL shape *and* a marker in the body that proves the conversation/file is rendered — title, message count, conversation node, etc.). Surface a finer status enum than valid/invalid: typical set is `valid_visible / invalid_no_visible_evidence / invalid_http / no_url / unknown_host / auth_required`. Hosts that anonymously redirect to a login wall (no anonymous verification possible) get `auth_required` — distinct from `invalid`, because a human can still open them.

**Network-health guard.** If the link checker's request-error / DNS-failure rate exceeds a threshold (typical default: 50% of attempted URLs), the run is unhealthy — likely a network policy / proxy / sandbox issue, not real student-link problems. The checker must exit non-zero with a `network_unhealthy` sentinel and **never overwrite the previous valid output CSV** in place. Write to `*.tmp` first, atomic-rename on health pass. A health-failed run that silently replaced last week's valid CSV is the worst-case outcome.

**URL source is per-assignment, validator core is generic.** Where the URLs come from (Q-N response text, a specific notebook cell, a raw-submission section header, a Drive scrape) differs per assignment. The validator core — fetch / classify / per-host visible-content rules / status enum / health guard — is generic. Keep them separated so adding a new assignment only writes a small adapter.

- Emit a multi-line summary at the end:
  ```
  graded=N
  not_yet_graded=K       (partial run; rerun grade.py to fill)
  explicitly_skipped=S   (ok=false / review_queue resolved as skip; user fills final/run{NN}.csv)
  non_submitter=M        (filled with <policy>)
  unmatched=E            (manual entry required)
  ────────────────────────
  total=template_size
  ```

  If `not_yet_graded > 0`, print a warning at the top: `⚠ partial run — N students not yet graded`. This stops the "graded=1, non_graded_submission=241" silent partial-run confusion.

### Objective / deterministic cross-check

When the rubric contains questions that have a single deterministic answer (multiple choice, exact-output fill-in, yes/no), add a cross-check pass alongside LLM grading. Don't fold it into the LLM prompt — keep it deterministic and separate.

- **Pull the correct answer from `rubric.json` criteria text**, do not hardcode a `CORRECT` dict in the cross-check script. The rubric is the single source of truth; hardcoding drifts.
- Extract the student's answer with regex against the student's response. Per-assignment tuning is expected (e.g. answer-marker words like `정답:` / `답:`, normalization of fullwidth digits / circled-number forms `①②③` → `1,2,3`, length sanity caps to reject mixed-with-explanation lines). The matcher should fall back to `extract_failed` rather than guess.
- Emit a 3-bucket CSV/report: `agree` (LLM ↔ deterministic match), `DISAGREE` (mismatch → human review), `extract_failed` (couldn't isolate an answer → human review).
- The cross-check is **report-only**, not an auto-override. It tells the operator which LLM scores to look at, not what the score should be.

### Integrated / combined audit CSV

For final review and third-party verification, generate one **roster-shape CSV** that joins everything per student so reviewers don't have to merge files by hand. Required columns (use names suited to your locale, but the set is generic):

- student ID, roster name (the LMS roster name, not aliases)
- bucket from the reconciliation table (`graded` / `policy_zero` / `not_yet_graded` / `explicitly_skipped` / `non_submitter` / `unmatched`)
- per-question scores (`Q1 … QN`)
- `graded_score`, `final_score`, `final_score_reason`
- `manual_grading` provenance column (`Y` / empty)
- evidence-link summary when relevant (per-student aggregate of the link-checker enum, e.g. `status` = best of `valid_visible > auth_required > unknown > invalid > no_url`; counts; joined URLs)
- sort: bucket order first, then student ID

Hard rules:

- **Must include non-submitters and unmatched rows.** Per-Q-only CSVs that skip non-submitters are not a substitute — the whole point is "one row per enrolled student".
- **Script-backed only.** Do not produce this with inline Python or one-off notebook cells; the script lives under `post/scripts/` and is rerunnable.
- **Built-in validation before write**: output row count == roster row count, student IDs unique, no `non_submitter` row has a non-zero score (unless an explicit per-assignment waiver), per-Q score sums match the per-Q export. If any check fails, abort with a non-zero exit — never silently emit a broken audit.

## reports/ vs final/

| Location | Who edits | Contents |
|---|---|---|
| `reports/` | scripts only (overwritable) | LLM raw output backup |
| `final/` | humans (SSOT) | human-edited CSV + override-applied HTML + LMS upload CSV |

The CSV in `final/` doubles as the `--override-csv` input. Same file is the SSOT for both display and adjustment.

Before overwriting any `final/` artifact that may include manual edits, create a timestamped backup. If the user supplies a downloaded manual-review CSV, merge it by `student_id`, preserve existing `manual_*`, `manual_note`, and `manual_review_done` fields unless the user explicitly says to replace them, then print a compact audit summary.

## Watch for

- **ok=false students**: missing from `merged` → show up as 0 or absent in CSV/HTML. User fills them in via `final/run{NN}.csv`.
- **Stage-specific failures**: distinguish `pre_parse` / `pre_review` from `llm_json_parse`, `llm_timeout`, `llm_endpoint`, and `policy_auto_zero` in user-facing reports.
- **Policy/kill-rule zeros**: should appear in manual review and final audit files. Preserve raw `graded_score` when feasible, set LMS-facing `final_score` according to policy, and write the reason in a rightmost note column.
- **Non-submitters**: never appear in `merged` or in the per-question CSV — but they MUST appear in the LMS upload CSV. `fill_final_scores.py` handles this via the reconciliation policy above.
- **Name match failures**: rows that `fill_final_scores.py` marks as `error` need manual entry.
- **Unicode normalization**: normalize all names before any comparison.
- **xlsx template with prefilled score column**: if the LMS template's score column already has values (previous run, dummy data), `fill_final_scores.py` **overwrites** by default. To preserve, pass `--preserve-existing` or back up first. Phase 0 should have flagged this; if not caught, ask before overwriting.
- **Partial runs silently looking complete**: if you stop grade.py midway and run post anyway, the summary's `not_yet_graded` count is the canary. Don't ignore it.
- **Spreadsheet lock files**: before writing any `.xlsx` artifact under `post/final/`, check the parent directory for sibling lock files indicating the file is open in a spreadsheet app (e.g. Microsoft Excel writes `~$<name>.xlsx`; other apps use other conventions — sniff the parent dir for whatever pattern your environment uses). A lock means the write may silently fail, corrupt the file, or produce a partial write that looks fine until reopened. Warn the user and stop. Treat the CSV as the single source of truth; the XLSX is a regenerable secondary artifact.
- **Script path resolution**: scripts under `post/scripts/` (and `pre/scripts/`) must resolve relative input/output paths against the **project root** (`Path(__file__).resolve().parents[N]`), not against the caller's working directory. The same script gets run from the project root, from `post/`, and from inside the script folder, and CWD-based paths break across those.

---

## 한국어 요약

기본 흐름은 **3단계 필수**: `merged/*.json` → `reports/run{NN}.{csv,html}` → `fill_final_scores`가 정책 적용해서 LMS 업로드 파일 출력. `apply_final_scores`는 manual override가 있을 때만 끼어드는 중간 단계.

**manual-review 경로는 조건부 호출**: grade-critique이 unresolved item 남겼거나, 강사가 rubric-item 단위로 점수 덮어쓰거나, kill_rule waiver 같은 정책 예외가 필요할 때만. 5명 이하 테스트 런이나 critique 클린 배치는 3단계로 끝.

**스크립트**:
- `export_csv.py`: 학생 × 문항 점수 CSV. sub는 question_index 단위 합산.
- `export_html.py`: 요약 테이블 + on-demand 학생 상세 + 채점 근거. `--override-csv` 받으면 `final/`로 출력.
- `export_manual_review.py`: 제출물은 왼쪽, 점수/피드백/루브릭별 수동 점수는 오른쪽에 두는 정적 검토 UI. 확인 완료는 `manual_review_done`으로 점수 변경과 분리.
- `apply_final_scores.py`: 수동 점수와 정책을 적용해 `graded_score`, `final_score`, `final_score_reason`이 들어간 audit CSV 생성.
- `fill_final_scores.py`: `final_score`를 LMS 업로드 템플릿 형식에 채움. 매칭은 학번+NFC roster 이름. **템플릿이 SSOT** — 모든 등록 학생이 결과에 나와야 함. 버킷은 `graded`, `not_yet_graded`, `explicitly_skipped`, `non_submitter`, `unmatched`.

**점검**: ok=false, 정책 0점, 외부 링크 검토 실패, 미제출자는 검토/비고 대상. 최종 업로드 점수가 원 채점 점수와 다르면 오른쪽 audit 열에 이유를 남김. NFC 정규화 필수.
