# pre/ stage blueprint

Preprocessing: turn lecturer materials and LMS submissions into the standard JSON shapes that `grade/` consumes.

## Inputs

- `pre/raw/` — lecturer originals (assignment PDF/MD, rubric source JSON, reference images)
- `pre/data/submissions/` — LMS bulk download (ipynb, zip, …)

## Scripts

### `convert_rubric.py`
Lecturer rubric source → `pre/rubric.json` + `pre/rubric_meta.json` (format in `SCHEMA.md`).

**Always do rubric analysis + user-confirmation _before_ writing this script.** Even when the source is already JSON, mapping decisions vary per assignment: which questions to split into `sub_question`, how to handle `deduction_rules` / `notes` / kill-rule strings, whether bonus questions cap or overflow. Driving this from heuristics alone produces inconsistent outputs. See `docs/workflows/grade.md` Phase 2 "Rubric 분석 + 결정안" for the table format and decision flow.

- Input format differs every assignment — the mapping logic must be tuned per course / per LMS export.
- Course artifacts outrank generic grading leniency. If assignment text, lecture notebooks, starter files, or examples require an exact return type, function name, output wording, fixture, or file shape, keep that exact requirement in `rubric.json` unless the user explicitly relaxes it.
- Record rubric mapping assumptions and later reversions in `pre/rubric_decisions.md`; do not rely on chat history as the only explanation for why a rubric item is strict or lenient.
- Long items get split here: assign `{question_index, sub_question}` tuples. Default heuristic: split if `sub_item ≥ 5` or predicted response tokens ≥ 4000, but always confirm with user.
- kill-rules (`"penalty": "과제 전체 0점"` style) → `rubric_meta.json` with `{trigger, description, effect}`. See `SCHEMA.md`.

### `preprocess_{assignment}.py`
LMS submissions → `pre/data/processed_outputs/{학번}_{이름NFC}.json` (filename includes name for review/debug — see `SCHEMA.md`).

**Simplicity-first principle.** Do not stack secondary matching heuristics in code. If first-pass dual-key `(학번, NFC(이름))` resolves to exactly one roster entry → auto-process. Otherwise (학번 missing, 0 candidates, 2+ candidates, header-vs-filename ID disagreement, etc.) → send to `review_queue.csv` and let the human resolve. A driver agent shepherding 20-50 review rows costs ~30 minutes; a wrong heuristic silently mis-attributes grades. Resist the temptation to add: id_mismatch resolution rules, name-only fallback chains, supplementary-file noise filters, multi-submission auto-picks. Each adds surface area for silent error.

Standard behavior:
1. Unzip everything in `submissions/` (in-memory or to a sibling directory). **Preserve the original zip files until `pre/critique/decisions.json` is fully resolved**, then bulk-delete. Premature deletion makes multi-candidate comparison impossible.
2. Non-ipynb files (PDF/HTML/images) are moved into `submissions/extras/`.
3. Each extracted ipynb is renamed to `{학번}_{이름}.ipynb`. Matching key is `(학번, NFC(이름))` — both must be present (see `CONVENTIONS.md`).
   - **Evidence sources (use both)**: (a) filename prefix (typical LMS pattern: `{name}_{user_id}_{...}` — exact pattern LMS-specific, ask user for examples; the `{name}` part may be romanized OR native script — Hangul/CJK/etc. — so character classes must include the target script), and (b) **notebook header markdown cells** — most templates have a cell like `학번:<10-digit-id-B>` `이름:<학생이름>` near the top. Read first few markdown cells with regex `학번\s*[:：]\s*(\S+)` / `이름\s*[:：]\s*(\S+)`.
   - Combine evidence: if filename gives only name (no 10-digit ID) but notebook header has both 학번 + 이름 matching roster, that **is** dual-key — no review_queue needed.
   - If filename and notebook disagree (different 학번 in header vs filename) → review_queue with reason `id_mismatch`.
   - If neither source has 학번 → review_queue with reason `weak_name_only` (preserved for the rare hand-edited template case).
4. Parse ipynb code cells + markdown cells; extract base64 images into `images: [...]`. Section-header regexes that locate `Q1 / Q2 / ...` boundaries should make the markdown `#` prefix **optional** — students frequently drop the heading marker, and a too-strict regex silently truncates the response.
5. Output per student: `[{question_index, response, "code run result", images}]`.

**Multiple submissions per student**: do not auto-pick by mtime / file size / alphabetical order — this violates the "stale 판단 휴리스틱 금지" rule in `AGENTS.md`. Record every candidate as a row in `pre/data/review_queue.csv` with `reason=multiple_submissions`. The pre-critique stage shows candidate diffs to the user and records the chosen file in `pre/critique/decisions.json`.

### `scrape_ai_links.py` (optional)
Scrape student-shared AI-chat URLs (e.g. ChatGPT / Claude shared links) into plain text. Requires Playwright in its own venv.

```bash
pip install playwright && playwright install chromium
python3 pre/scripts/scrape_ai_links.py \
    --links-csv pre/data/ai_links.csv \
    --output-dir pre/data/ai_conversations \
    --workers 3
```

If a rubric or course policy depends on external evidence links, extraction must produce review artifacts before any policy score is applied:

- link-level CSV: student ID/name, URL, domain, source path, extraction status, and review note
- student-level summary CSV: link count, joined links, source path, and short excerpt/context
- static HTML: clickable links, invalid/missing filters, and a single combined valid/invalid view

Do not validate private or shared links over the network unless the user explicitly requests it and defines the invalid condition, such as "does not open within N seconds", 403/404, or login/permission required.

## Outputs

- `pre/rubric.json` — grading criteria (commit)
- `pre/data/processed_outputs/{student_id}.json` — per-student responses (gitignore)
- `pre/data/ai_conversations/` — AI conversation scrapes (gitignore)
- `pre/review_queue.{csv,json}` — cases needing human review (e.g. non-ipynb submissions) (commit)

## Watch for

- **Students who only submitted non-ipynb formats**: classified into `extras/` and auto-skipped by grading. They land in the review queue — surface them to the user.
- **Mislabeled files**: inspect file content when extension and content disagree (for example JSON notebook content with a `.zip` suffix). Route unresolved cases to `review_queue.csv`; do not let extension-only classification silently become a final zero.
- **ID suffix collisions**: preserve the full student ID. Never fall back to the last 2 digits (real collision exists).
- **Unicode normalization**: normalize student IDs and filenames before any comparison (`unicodedata.normalize("NFC", s)` in Python).
- **macOS APFS NFD trap**: filesystem-iterated filenames (e.g. `Path.iterdir()`, `os.listdir()`) return Hangul/CJK in **NFD** form on macOS. They look identical to NFC visually but fail equality and character-class regex matches. Normalize to NFC immediately upon reading from the filesystem, before any comparison or regex match.
- **Supplementary file suppression**: when a student also submits an evidence bundle (AI-chat PDF zip, screenshots archive, etc.) alongside the real `.ipynb`, do not surface the bundle as a separate `review_queue` row if dual-key matching already succeeded for the real submission. Only flag it when no canonical submission exists for that student.
- **Undecodable / unrecognized formats must never reach the LLM.** Examples: RTF or DOCX disguised with another extension, files whose declared encoding (BOM / `ansicpg…`) decodes to garbage, binary blobs, truncated archives. **Detect by content, not by extension** — sniff the first bytes (`{\rtf`, `PK\x03\x04`, `%PDF`, UTF-16 BOM, etc.) before trusting any suffix. If conversion to plain text fails or yields non-language output (mojibake, control bytes, glyph-only sequences), route the student to `review_queue.csv` with `reason=format_unknown` and stop. **Do not feed raw or partially-decoded content downstream**: grading LLMs can hallucinate plausible scoring rationale on garbled input — the resulting score looks normal and the failure is invisible at audit time.

## After preprocessing

Run **pre-critique** before moving to grading — pre errors get amplified into wrong scores at full batch scale. See `docs/harness/critique.md`. Output lands in `pre/critique/`; Phase 3 is gated on `pre/critique/decisions.json` being resolved.

---

## 한국어 요약

전처리: 강의자 자료와 LMS 제출물 → 표준 JSON.

- **`convert_rubric.py`**: 강의자 채점기준표 → `rubric.json`. 형식은 과제마다 다름 → 사용자에 샘플 1개 요청 후 매핑 작성. 긴 문항 분리(`{question_index, sub_question}`)도 여기서.
- **`preprocess_{과제명}.py`**: 압축 풀고 zip 삭제, ipynb 외는 `submissions/extras/`로 분류, ipynb는 `{student_id}.ipynb`로 이름 통일, 코드/마크다운 셀 파싱, base64 이미지 분리.
- **`scrape_ai_links.py`** (옵션): Playwright로 AI 대화 링크 스크랩.

**점검**: ipynb 미제출 학생은 review queue. 학번 끝자리 fallback 금지. NFC 정규화 필수.
