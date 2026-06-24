# Workflow Scenarios

Concrete examples for driver agents and first-time users. These are not assignment-specific; adapt names and paths.

## 1. Normal Full Pipeline

User says: "새 과제 채점 시작. rubric, 제출물, LMS 템플릿 다 있어."

Expected flow:

1. Phase 0 readback: rubric path, submissions path, LMS template columns, endpoint.
2. Phase 1 scaffold: create `assignments/<slug>/ASSIGNMENT.md` and standard folders.
3. Phase 2 pre:
   - write `pre/rubric_decisions.md`
   - generate `rubric.json` and `rubric_meta.json`
   - generate `processed_outputs/`
   - empty `review_queue.csv` through pre-critique decisions
4. Phase 3 grade:
   - endpoint preflight
   - one-unit pilot, one-student pilot, small batch pilot
   - write `grade/runs/runNN/run_plan.md`
   - report `students × units` and get confirmation
   - run background batch
   - write `failure_report.md` if failures exist
   - run grade-critique and write `critiqued_merged/` when changes are accepted
5. Phase 4 post:
   - export CSV/HTML reports
   - generate static `manual_review.html`
   - apply manual and policy adjustments into `runNN_applied.csv`
   - fill the LMS upload file with `final_score`
   - record source run, missing/flagged counts, unmatched count, and final-score reasons

## 2. Existing Files Reuse

User says: "pre는 이미 끝났고 채점만 돌려줘."

Expected flow:

1. Resume detection finds `pre/rubric.json`, `pre/rubric_meta.json`, and non-empty `processed_outputs/`.
2. Verify `pre/critique/decisions.json` exists or ask whether to run/waive pre-critique.
3. Do not regenerate rubric or processed outputs.
4. Start at Phase 3 with endpoint preflight and grade pilots.

## 3. Failed-Only Retry

User says: "실패한 것만 다시 돌려."

Expected flow:

1. Count failures by `error_kind`.
2. Group failures by question/sub-question before retrying.
3. Separate primary request timeouts from JSON/schema failures.
4. JSON/schema failures may be retried with the same run settings.
5. Primary timeouts require an explicit confirmation gate or changed settings.
6. Report affected count as `students × units`, selected scope, and retry log path before launching.

## 4. Contaminated Run

Situation: `grade.py` or prompt code was edited while a background batch was still running, and many fast failures appeared.

Expected flow:

1. Stop or leave the live process alone; do not continue editing under it.
2. Mark the current run for forensics only in `ASSIGNMENT.md` or `run_plan.md`.
3. Do not reuse its parsed cache.
4. Start a fresh `runNN` after edits are complete.
5. Record the generic lesson if it affects harness docs.

## 5. Post-Only Export

User says: "점수 파일만 다시 뽑아줘."

Expected flow:

1. Ask/confirm which run is the source.
2. If `grade/runs/runNN/critique/critiqued_merged/` exists, use it by default.
3. Otherwise use `merged/`.
4. Regenerate post outputs only; do not regrade.
5. Preserve/merge existing `manual_*` fields before overwriting `final/`.
6. Generate `runNN_applied.csv` and fill the LMS upload from `final_score`.
7. Report missing students, non-submitters, skipped/flagged rows, unmatched rows, and output file path.
