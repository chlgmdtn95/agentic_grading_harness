# Example: find ungraded items

**You ask driver agent:** "Which students × questions still have `ok=false` after run02?"

**What driver agent does:**

1. Scan `grade/runs/run02/responses/parsed/*/q*.json` for `ok=false` entries.
2. Group by question → count per question, list affected students.
3. Report the totals first, then the breakdown. No regrading yet.

**Sample report:**

```
ok=false: 9 student-question pairs across 4 questions
  Q5  : 4 students (Kim, Park, Lee, Choi)
  Q11 : 3 students (Jung, Han, Oh)
  Q17 : 2 students (Yoon, Seo)
```

**Why this is a agent task, not a script:** the output shape depends on what you want to do next (regrade, manual review, ignore). driver agent reads the parsed files directly and answers the specific cut you asked for.

---

## 한국어 요약

`run02`에서 `ok=false`인 (학생, 문항) 목록 찾기. driver agent가 `parsed/*/q*.json` 스캔 → 문항별 카운트 + 학생 리스트. 다음 액션(재채점·수동검토·무시) 정해지면 그에 맞게 명령.
