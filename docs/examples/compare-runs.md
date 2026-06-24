# Example: compare two runs

**You ask driver agent:** "How do per-student totals differ between `run01` and `run02`? I changed the model in run02 and want to see the impact."

**What driver agent does:**

1. Read `post/reports/run01.csv` and `post/reports/run02.csv` (or the merged JSONs if CSVs aren't built yet).
2. Join on student ID, compute `total_run02 - total_run01`.
3. Report: mean diff, distribution (how many improved / unchanged / dropped), and the top 10 biggest swings.
4. Optionally drill into one outlier: open both `merged/{student}.json` and diff per-question scores.

**Sample report:**

```
246 students compared (run01 → run02)
  improved:  98 (avg +6.2)
  unchanged: 71
  dropped:   77 (avg -4.8)
top swings:
  +18  student042   (Q11: 0→18, model now recognizes the chart description)
  -15  student137   (Q5:  20→5, model stricter on incomplete code)
```

**Important:** never silently overwrite scores from one run with another. Each run is its own audit trail; comparison is read-only.

---

## 한국어 요약

`run01` vs `run02` 점수 차이 보기. CSV 또는 merged JSON 조인 → 평균 차이·개선/유지/하락 카운트·top swing 리포트. 한 명 outlier는 per-question 디프. 런끼리 덮어쓰기 금지 — 비교는 read-only.
