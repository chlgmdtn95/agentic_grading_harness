# Conventions

Cross-cutting rules. First thing to check when writing a new script.

## Unicode normalization

Names containing non-ASCII characters (e.g. Korean, Japanese, accented Latin) can be stored in different Unicode normalization forms depending on the source. The classic trap:

- macOS APFS filesystem: **NFD** (decomposed)
- External CSV / stdin / LMS web exports: **NFC** (composed)
- Same visible string, different byte sequences → equality and dict lookups silently fail.

Rules:
- Pick one normalization form per project (usually **NFC**) and apply it everywhere you compare names or filenames.
- Normalize before file globbing, dict keys, `open(path)`, set membership, anything.

Reference Python: `unicodedata.normalize("NFC", s)`.

## Learner ID matching

- Key on the **tuple `(학번, NFC(이름))`** — both must agree. Solo ID match or solo name match is forbidden.
- Why dual-key:
  - LMS filename patterns often embed multiple ID-looking strings (e.g. a 6-digit LMS prefix + the real 10-digit student ID); single-ID matching cross-collides.
  - Same name (동명이인) cases exist; single-name matching attributes to the wrong person.
- **Never** fall back to last-N-digit suffix matching or substring matching. Real collision: IDs `<10-digit-id-A>` vs `<10-digit-id-C>` both end in `66`.
- If only one of (학번, 이름) can be extracted from a submission → row goes to `pre/data/review_queue.csv` for manual entry, never silent guess.
- Match failures: report to the user.

## runNN naming

- `grade/runs/run01`, `run02`, … one attempt per directory.
- Bump the number when grading settings change (model, temperature, workers, timeout, rubric) or when starting a fresh attempt.
- Continuing / resuming uses the **same** run (rely on the resume cache).
- Numbering is manual. Scripts do not auto-increment.

## Resume cache

- If `parsed/q{NN}_{sub?}.json` exists and `ok=true` → skip by default.
- Force regrade with `--no-resume`. Before doing so, report the affected count (students × questions) to the user and wait for confirmation.
- `ok=false` cache from JSON parse/schema failures may be retried automatically.
- `ok=false` cache from primary request timeouts must not be silently retried. Report affected count + previous elapsed times, then wait for user confirmation or changed settings.

## .gitignore (repo root)

Authoritative copy is the repo-root `.gitignore`. The categories below are the rationale, not a literal substitute — check the actual file before copying patterns elsewhere.

Categories the root `.gitignore` enforces:

- Python / venv / editor / OS noise (`__pycache__/`, `.venv/`, `.DS_Store`, `.claude/`, `.env*`).
- All per-assignment raw inputs and outputs: `assignments/*/pre/raw/`, `pre/data/`, `pre/critique/*.{csv,json}`, `grade/runs/`, `responses/raw/`, `post/reports/`, `post/final/*.{xlsx,csv,html}` and the `_archive_*/` backups, plus Excel lock files (`~$*.xlsx`).
- Carve-outs to keep in git: `assignments/*/CLAUDE.md`, `pre/rubric.json`, `pre/rubric_source.json`, `pre/scripts/`, `grade/{prompts,scripts}/`, `post/scripts/`.

Rule of thumb:

- **Commit**: `rubric.json`, `rubric_meta.json`, `parsed/`, `merged/`, `critique/{flagged_cases,findings,decisions}.json`, scripts, decision notes (`*_decisions.md`, `run_plan.md`, `failure_report.md`).
- **Ignore**: original student submissions (`submissions/`), preprocessing outputs (`processed_outputs/`), AI conversation scrapes, raw LLM responses, anything under `post/final/` that contains real scores or rosters.
- Keep raw student data local-only; commit only reproducible lightweight artifacts.

## Background execution

```bash
nohup caffeinate -i python3 grade/scripts/grade.py \
    --run-dir grade/runs/run01 --all --workers N \
    > grade/runs/run01/logs/nohup.log 2>&1 &
```

- `nohup`: SIGHUP-immune → safe to close the terminal.
- `caffeinate -i` (macOS): prevent idle sleep. On Linux use `systemd-inhibit` or equivalent.
- **Logout is dangerous**: a menu-bar logout sends SIGTERM → process dies. Closing the terminal window only is safe.
- Worker count should match the LLM endpoint's parallelism (e.g. llama-server `-np`).

## Path resolution / Korean CSV BOM

Two small gotchas that bite scripts written in this repo:

- **`pathlib.Path.relative_to()` fails on relative inputs.** If a script accepts a path from the CLI and calls `.relative_to(some_base)`, always `.resolve()` both sides first — otherwise a user-supplied `./foo/bar` against an absolute base raises `ValueError`. Pattern: `Path(arg).resolve().relative_to(base.resolve())`.
- **Korean Excel CSV exports include a UTF-8 BOM.** Reading with plain `encoding="utf-8"` leaves `\ufeff` glued to the first column name (`'\ufeff학번'`), silently breaking column lookups. Always read with `encoding="utf-8-sig"`. When writing CSV for Korean users, also write with `encoding="utf-8-sig"` so Excel doesn't mojibake.

## Risky-action guard

- Before deletion, force-regrade, or folder moves, **report affected count and wait for explicit confirmation**.
- `git push --force`, `git reset --hard`, `rm -rf` require explicit user approval.
- No staleness heuristics (mtime, score=0, "before commit X"). Only criteria the user explicitly named.

## Communication style (when driver agent uses this harness)

- Mirror the user's language (Korean if they write Korean, English if English).
- Keep it short (≤100 words, prefer tables and tight lists).
- When unclear, ask. Don't guess and move on.

---

## 한국어 요약

**유니코드 정규화**: macOS는 NFD, 외부 CSV·stdin은 NFC. 한 프로젝트에서 한 형식 (보통 NFC)으로 통일. 모든 이름·파일명 비교 전 `unicodedata.normalize("NFC", s)`.

**학습자 ID 매칭**: 기본은 `(학번, NFC(이름))` 튜플 매칭. 학번 단독·이름 단독·끝자리 fallback 금지 (충돌 사례 있음). 매칭 실패는 사용자에 보고.

**`run{NN}`**: 세팅 변경·새 시도마다 번호 ↑. 이어채점은 같은 run에서 resume 캐시 사용. 사용자 수동 번호 지정.

**resume 캐시**: `parsed/...json` 있고 `ok=true`면 skip. `--no-resume`은 영향 학생 수 보고 후 컨펌.

**.gitignore**: 실제 권위는 레포 루트 `.gitignore`. 원칙은 `submissions/`, `processed_outputs/`, raw LLM 응답, `post/final/*.{xlsx,csv,html}` 같이 학생 PII·점수 들어가는 산출물은 무시. `rubric.json`, `rubric_meta.json`, `parsed/`, `merged/`, `critique/*.json`, `logs/`, 스크립트, decision 노트는 커밋.

**백그라운드 실행**: `nohup caffeinate -i ... &`. 로그아웃은 SIGTERM → 죽음. 터미널만 닫기.

**위험 작업 가드**: 삭제·force regrade·폴더 이동 전 영향 수치 보고 + 컨펌. stale 휴리스틱 금지.
