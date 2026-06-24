# ARCHITECTURE

Pipeline overview and the standard per-assignment folder tree.

## 3-stage flow

```
[lecturer materials + LMS submissions]
        │
        ▼
   ┌────────┐
   │  pre/  │  convert rubric + parse student responses
   └────────┘
        │  rubric.json + processed_outputs/{student}.json
        ▼
   ┌────────┐
   │ grade/ │  LLM call → JSON parse → cache
   └────────┘
        │  parsed/{student}/q{NN}_{sub}.json + merged/{student}.json
        ▼
   ┌────────┐
   │  post/ │  CSV/HTML export + human edit + LMS upload CSV
   └────────┘
        │
        ▼
   [final scores]
```

Each stage has its own `scripts/` and I/O folders and does NOT import code from other stages. The contract between stages is **file path + JSON schema**.

## Standard per-assignment tree

```
{assignment}/
├── ASSIGNMENT.md        # assignment-specific notes only
├── pre/
│   ├── scripts/
│   ├── data/
│   │   ├── submissions/        # LMS originals (gitignore)
│   │   ├── processed_outputs/  # {학번}_{이름NFC}.json (gitignore)
│   │   └── review_queue.csv    # unresolved preprocessing cases
│   ├── raw/                    # lecturer materials
│   ├── critique/
│   │   ├── flagged_cases.json
│   │   ├── findings.json
│   │   └── decisions.json
│   ├── rubric.json             # grading criteria
│   ├── rubric_meta.json        # totals, kill rules, assignment-level metadata
│   └── rubric_decisions.md     # conversion decisions and assumptions
├── grade/
│   ├── scripts/grade.py
│   └── runs/run{NN}/
│       ├── run_plan.md
│       ├── failure_report.md
│       ├── logs/{nohup.log, timing.jsonl, ...}
│       ├── responses/
│       │   ├── raw/{student_id}/q{NN}_{sub}.txt   # raw LLM output (gitignore)
│       │   └── parsed/{student_id}/q{NN}_{sub}.json
│       ├── merged/{student_id}.json
│       └── critique/
│           ├── flagged_cases.json
│           ├── findings.json
│           ├── decisions.json
│           └── critiqued_merged/{student_id}.json
└── post/
    ├── scripts/
    ├── reports/         # auto reports + static manual review UI (overwritable)
    └── final/           # human-edited SSOT + applied-score audit + LMS upload
```

- `run{NN}` = grading attempt unit (run01, run02, …). New number whenever settings change or a new attempt starts. User sets manually.
- `reports/` vs `final/`: auto output and review UI vs human-edited SSOT. `post/final/run{NN}_applied.csv` is the audit file that separates raw graded scores from LMS-facing final scores.
- `*_decisions.*`, `run_plan.md`, and `failure_report.md` are short handoff artifacts. They let another human or driver agent resume without re-deriving assumptions.

## Stage responsibilities

| Stage | Input | Output | Key scripts |
|---|---|---|---|
| pre | `raw/` (lecturer), LMS zip/ipynb | `rubric.json`, `data/processed_outputs/{student}.json` | `convert_rubric.py`, `preprocess_*.py`, `scrape_ai_links.py` (optional) |
| grade | `rubric.json`, processed_outputs, LLM endpoint | `parsed/q{NN}_{sub}.json`, `merged/{student}.json` | `grade.py` |
| post | `merged/`, `rubric.json`, roster CSV/XLSX | `reports/`, `final/`, applied-score audit, score-upload CSV/XLSX | `export_csv.py`, `export_html.py`, `export_manual_review.py`, `apply_final_scores.py`, `fill_final_scores.py` |

Details, CLI options, and schemas live in `docs/harness/{pre,grade,post}.md` and `docs/SCHEMA.md`.

## Grading unit indexing (★ convention)

Long rubric items get split via `sub_question`. The mapping between rubric and student response is:

- `rubric.json`: entries with `{question_index, sub_question, ...}` (e.g. `{5, "5-1"}`, `{5, "5-2"}`)
- `processed_outputs/{student}.json`: only the main `question_index` (student Q5 = `question_index 5`)
- `grade.py`: calls the LLM per `(question_index, sub_question)` pair; looks up the student response by `question_index` alone
- `parsed/q05_1.json`, `q05_2.json`, …
- `merged/{student}.json`: list of objects, each carries a `sub_question` field

The older flat-index style (Q5 = indices 5,6,7,8,9 with a separate lookup table) is deprecated.

---

## 한국어 요약

3단계 파이프라인: `pre` (강의자 자료·LMS 제출물 → rubric.json·processed_outputs) → `grade` (LLM 호출·캐싱 → parsed·merged) → `post` (CSV/HTML 산출·사람 편집·LMS 업로드 CSV).

**격리 원칙**: 각 단계는 다른 단계 코드를 import하지 않음. 단계 간 계약은 파일 경로 + JSON 스키마뿐.

**폴더 트리**: 위 영어 섹션의 트리 그대로.

**sub_question 인덱싱 (새 컨벤션)**: rubric은 `{question_index, sub_question}` 튜플, 학생 응답은 `question_index`만 사용. grade.py가 `(idx, sub)` 단위로 호출하고 `question_index`로 응답 lookup. 평탄 인덱스(Q5=5~9) + 별도 매핑 테이블 방식은 폐기.

**`run{NN}`**: 세팅 바뀌거나 새 시도마다 번호 증가. 사용자 수동.
