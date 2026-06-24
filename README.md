# Agentic Auto-Grading Harness

A documentation-only harness for batch-grading programming assignments with an LLM, driven by any capable coding/automation agent. This folder contains no root executable code; instead it locks down the conventions, schemas, and stage contracts that let a driver agent generate per-assignment scripts.

## What this is

A 3-stage pipeline blueprint:

```
pre/   →   grade/   →   post/
parse student work + rubric    LLM grading with resume cache    CSV/HTML reports + LMS upload
```

Per assignment, you keep one folder (e.g. `assignments/assign1/`) holding all three stages. Run grading attempts as `grade/runs/run01`, `run02`, …

Full pipeline overview: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Who is this for

Teaching assistants, instructors, or course staff who need to grade tens-to-hundreds of programming submissions with an LLM, while keeping a clear audit trail (raw LLM output cached, manual edits tracked as a separate SSOT).

## Inputs you bring

1. **Lecturer rubric** — in whatever form your course publishes it (JSON, table, prose, markdown). Your driver agent will help write a `convert_rubric.py` that translates your specific format into [`rubric.json`](docs/SCHEMA.md).
2. **Student submissions** — the bulk download from your LMS (zip / ipynb / etc.).
3. **An OpenAI-compatible LLM endpoint** — either local (llama.cpp, Ollama, vLLM, LM Studio) or a hosted provider. See [`docs/references/llm-endpoint.md`](docs/references/llm-endpoint.md).
4. *(optional)* **LMS roster CSV** — the file you'll paste final scores back into.

## Quickstart (first-time user workflow)

1. Drop this content into a new repo and point your driver agent at `AGENTS.md`.
2. Follow [`docs/workflows/grade.md`](docs/workflows/grade.md).
3. Bring the workflow inputs: lecturer rubric, student submissions, batch LLM endpoint, and optionally an LMS upload template.
4. Let the workflow scaffold `assignments/<slug>/ASSIGNMENT.md` and scripts under `assignments/<slug>/pre`, `grade`, and `post`.
5. Test the full pipeline on 1–2 students before the full batch.

Common agent task recipes in [`docs/examples/`](docs/examples/).

## One item, end-to-end

Following a single rubric item through every artifact, to show how the stages connect.

**1. `pre/rubric.json`** — one entry from the lecturer's rubric:

```json
{
  "question_index": 1,
  "question_text": "Introduce your program",
  "points": 5,
  "rubric": [
    {"sub_item": "Topic stated",       "max_points": 2, "criteria": "..."},
    {"sub_item": "Motivation present", "max_points": 3, "criteria": "..."}
  ]
}
```

**2. `pre/data/processed_outputs/student001.json`** — that student's parsed response:

```json
[{"question_index": 1, "response": "I built a password validator …", "code run result": "", "images": []}]
```

**3. `grade/runs/run01/responses/parsed/student001/q01.json`** — grade.py's LLM call result, cached:

```json
{
  "ok": true,
  "parsed": {
    "question_index": 1,
    "total_score": 4,
    "grading_details": [
      {"sub_item": "Topic stated",       "awarded_points": 2, "max_points": 2, "reasoning": "..."},
      {"sub_item": "Motivation present", "awarded_points": 2, "max_points": 3, "reasoning": "..."}
    ],
    "final_feedback": "..."
  },
  "raw": null, "elapsed_sec": 12.3
}
```

**4. `grade/runs/run01/merged/student001.json`** — `ok=true` entries collected after the batch finishes (post stage consumes this).

**5. `post/reports/run01.csv`** — flat student × question matrix:

```
student,    Q1, Q2, ..., total
student001, 4,  ...,    ...
```

**6. `post/final/run01.csv`** — same shape, but human-edited (override scores). `export_html --override-csv` uses it; `fill_final_scores.py` maps it to the LMS roster.

Full schema details in [`docs/SCHEMA.md`](docs/SCHEMA.md).

## Working With A Driver Agent

This harness locks down the **framework**: folder layout, JSON schemas, conventions (Unicode normalization, runNN, resume cache, gitignore).

It does **not** lock down per-assignment implementation details. When details vary by your context — rubric source format, LMS filename patterns, LLM prompt wording, HTML report layout — the driver agent should **ask you** for samples or preferences before writing code.

If the driver agent tries to invent these details without asking, push back. The harness is intentionally agnostic so it stays reusable across courses, LMSes, and agent tools.

## Repository layout

```
.
├── AGENTS.md          # canonical entry point for any driver agent
├── CLAUDE.md          # Claude Code compatibility shim
├── ARCHITECTURE.md    # pipeline overview + folder tree
├── README.md          # (this file)
└── docs/
    ├── SCHEMA.md
    ├── CONVENTIONS.md
    ├── harness/{pre,grade,post}.md
    ├── references/llm-endpoint.md
    └── examples/*.md
```

---

## 한국어 요약

임의의 coding/automation agent로 LLM 자동 채점 파이프라인을 만들 때 쓰는 **문서 전용 하네스**. 루트 실행 코드 없음 — 컨벤션·스키마·단계 계약만 명세해서 agent가 과제별 스크립트를 직접 짜게 함.

**3단계**: `pre/` (전처리) → `grade/` (LLM 채점·캐싱) → `post/` (CSV/HTML·사람 편집·LMS 업로드). 자세한 그림은 [`ARCHITECTURE.md`](ARCHITECTURE.md).

**대상**: 프로그래밍 과제 수십~수백명 분량 LLM으로 채점하면서 raw 출력·수동 편집을 분리해 추적해야 하는 조교/강사.

**필요한 입력**:
1. 강의자 rubric (형식 무관 — driver agent가 `convert_rubric.py` 만들어 [`rubric.json`](docs/SCHEMA.md)로 변환)
2. LMS bulk 제출물
3. OpenAI 호환 LLM endpoint (로컬 또는 호스팅, [`docs/references/llm-endpoint.md`](docs/references/llm-endpoint.md))
4. (선택) LMS 제출명단 CSV

**Quickstart**:
1. 이 내용을 새 레포에 넣고 driver agent를 거기 가리키기.
2. rubric 샘플 + 학생 제출물 1~2개 + endpoint 정보 준비.
3. driver agent한테 `convert_rubric.py`·`preprocess_*.py`를 **사용자 형식 기준으로** 작성 요청.
4. driver agent한테 `grade.py`를 [`docs/harness/grade.md`](docs/harness/grade.md) 기반으로 스캐폴드 요청.
5. 1~2명으로 풀 테스트 후 전체 배치.

**driver agent와 협업 원칙**: 하네스는 프레임워크만 잠금. rubric 형식·LMS 파일명·프롬프트 문구·HTML 레이아웃 같은 컨텍스트별 디테일은 agent가 사용자에게 샘플을 요청해야 함. 추측으로 진행하면 사용자가 막을 것.

**한 항목 end-to-end**: `rubric.json`의 Q1 한 개 → `processed_outputs/student001.json`의 응답 → `parsed/student001/q01.json` (LLM 채점 결과) → `merged/student001.json` (ok=true만) → `post/reports/run01.csv` (학생×문항) → `post/final/run01.csv` (사람 편집·LMS 매핑용). 위 영문 섹션의 6단계 예시 참조.
