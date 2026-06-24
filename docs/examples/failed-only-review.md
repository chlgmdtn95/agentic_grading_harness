# Example: build a manual-review CSV of failures

**You ask driver agent:** "I want to manually re-grade only the `ok=false` items from run02. Give me a CSV I can fill in by hand."

**What driver agent does:**

1. Find all `ok=false` parsed files in `run02`.
2. For each, pull the student name, question_index/sub_question, the LLM's raw output (truncated), and the rubric max points.
3. Write a CSV with columns:

```
student, question, sub, max_points, llm_raw_excerpt, manual_score, manual_reasoning
```

`manual_score` and `manual_reasoning` are empty — you fill them in.

4. After you fill the CSV, ask driver agent to merge it back into `post/final/run02.csv` (or directly into the parsed cache so the next merge picks it up — your call).

**Watch for:**

- Don't write manual scores straight into `parsed/`. Keep them in `post/final/` as the human SSOT; the `--override-csv` flag in `export_html.py` applies them at display time.
- If the LLM raw output is huge, truncate to ~500 chars in the review CSV — full raw is still in `responses/raw/`.

---

## 한국어 요약

`ok=false`만 모아 수동 검토용 CSV (student/question/sub/max/raw_excerpt/manual_score/manual_reasoning) 생성. 채워서 `post/final/`에 두고 `export_html --override-csv`로 적용 — `parsed/` 직접 수정 금지.
