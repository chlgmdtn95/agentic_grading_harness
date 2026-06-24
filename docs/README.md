# docs/

Working blueprints for the auto-grading pipeline. The repo entry point is `../AGENTS.md`.

| Path | Contents |
|---|---|
| `../ARCHITECTURE.md` | 3-stage pipeline flow at a glance |
| `SCHEMA.md` | rubric.json, processed_outputs, parsed, merged, timing.jsonl schemas |
| `CONVENTIONS.md` | Unicode normalization, learner ID matching, runNN, gitignore, background execution |
| `harness/pre.md` | Preprocessing stage blueprint |
| `harness/grade.md` | Grading stage blueprint |
| `harness/post.md` | Postprocessing stage blueprint |
| `harness/critique.md` | Pre- and grade-critique loops |
| `references/llm-endpoint.md` | Batch endpoint operations (local sLM or hosted API) |
| `examples/*.md` | Common agent task recipes |
| `templates/assignment.md` | Starter per-assignment `ASSIGNMENT.md` — Phase 1 of `docs/workflows/grade.md` copies and fills this |

---

## 한국어 요약

`docs/`는 자동 채점 파이프라인 작업 청사진. 진입점은 레포 루트의 `AGENTS.md`. 위 표대로 작업할 단계의 doc 먼저 읽기.
