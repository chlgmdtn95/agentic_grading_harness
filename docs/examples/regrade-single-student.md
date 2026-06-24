# Example: regrade a single student/question

**You ask driver agent:** "Regrade student `student001` on Q5 — the LLM mis-scored sub_question 5-2."

**What driver agent does:**

1. Confirm the cache file exists: `grade/runs/run02/responses/parsed/student001/q05_2.json`.
2. Report what's currently cached (score, ok flag, elapsed_sec).
3. Run:

```bash
python3 grade/scripts/grade.py \
    --run-dir grade/runs/run02 \
    --name "student001" --question 5 \
    --no-resume
```

4. After completion, re-merge: regenerate `merged/student001.json` so downstream `export_csv` / `export_html` picks up the new score.

**Watch for:**

- `--no-resume` overwrites the existing `ok=true` cache. Confirm with the user before running.
- `--question 5` re-grades all sub_questions under question_index 5 (e.g. 5-1, 5-2). To target only 5-2, scope the script call to the single sub or revert 5-1 manually after.

---

## 한국어 요약

특정 학생 단일 문항 재채점: `--name --question --no-resume`. 캐시 덮어쓰므로 컨펌 후 실행. `--question 5`는 5-1, 5-2 둘 다 재채점되니 sub만 바꾸려면 scope 조정 또는 5-1 수동 복구.
