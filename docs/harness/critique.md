# Critique stage

Self-review layer that runs **after generation** in Phase 2 (Pre) and Phase 3 (Grade). Catches problems before they propagate downstream — pre-critique protects the expensive Phase 3 batch from garbage input; grade-critique catches batch-grading mistakes before they reach the LMS.

## Why two critiques

| | Pre-critique | Grade-critique |
|---|---|---|
| Runs after | Phase 2 generate (rubric.json + processed_outputs) | Phase 3 batch (merged/) |
| Catches | Wrong schemas, parse misalignment, ID collisions, NFC mismatches | Sub-item overflow, total_score mismatch, sLM hallucination, statistical outliers |
| Cost of skipping | Wasted batch run (LLM money + wall-clock) | Wrong grades reaching the LMS |
| Driver model | The driver agent session running `grade workflow` | Same |
| Volume | Tens of flagged cases | Tens of flagged cases |

The driver model is **always the same driver agent session that is running `grade workflow`** — critique volume is small enough that no separate endpoint is needed. The batch endpoint (which may be a small local model) is not used for critique.

## Common 3-step shape

Both critiques have the same structure:

```
1. Rule-based detection  →  flagged_cases.json   (deterministic, fast)
2. Agentic review        →  findings.json        (LLM + tools, per case)   ← opt-in
3. User decision         →  decisions.json       (human accept/reject)
                         →  apply fixes / regenerate downstream artifact
```

**Default flow is Step 1 → Step 3.** Step 2 (per-case agentic review) is *opt-in* — only run it when the user explicitly asks, or when a single category clearly needs case-by-case judgment that rule output can't carry. Skipping Step 2 by default avoids the trap where the driver agent burns budget opening student submissions one by one when a categorical decision would have closed the whole batch.

**Within-run rule redefinition is forbidden.** If Step 1 produces noisy output, do not crack open student submissions inside the same run to refine NEG_HINT lists, tighten regexes, or otherwise reshape detection to look better. That's a change-the-rules-to-fit-the-data move. Noisy rules are acceptable; tuning detection precision is a separate cross-run job by a human.

**High-volume guard.** When Step 1 yields more cases than a human can scan one-by-one (rule of thumb: > ~50 flagged), the default critique report is **counts + distribution by `check_type` / severity / question** — *not* a case-by-case dump. Dumping individual cases is opt-in. This stops the driver from generating a 200-row checklist that nobody can act on.

**`error_kind` label accuracy is not critique's concern.** Group `ok=false` rows by their existing labels and report counts. Don't litigate whether a particular failure is "really" timeout vs json_parse — the user has to look at affected units either way. Improving the classifier is a separate task.

## Pre-critique

### Inputs
- `pre/rubric.json`, `pre/rubric_meta.json`
- `pre/data/processed_outputs/{학번}_{이름}.json`
- `pre/data/review_queue.csv` — every case `extract.py` / `preprocess.py` could not auto-decide (multiple submissions, weak name match, non-ipynb, kill-rule borderline, etc.). **Pre-critique is responsible for emptying this file** before Phase 3 entry.
- LMS roster (template from Phase 0 — SSOT for "who is enrolled")
- Original `pre/data/submissions/` for spot-checking

### Review queue flow

```
pre/data/review_queue.csv      ← preprocess가 자동 결정 못 한 모든 행
        ↓ (rule-based grouping by `reason`)
pre/critique/flagged_cases.json  ← 카테고리별 그룹
        ↓ (agentic review per category, recipes below)
pre/critique/findings.json       ← 처리 제안 (auto-fix / user-decision / approve)
        ↓ (user accept/reject)
pre/critique/decisions.json      ← 확정
        ↓ (apply)
review_queue.csv 행 제거 + processed_outputs 갱신
```

Phase 3 entry는 `review_queue.csv`가 **empty** + `decisions.json` non-blocking 일 때만 허용.

### Review queue 카테고리별 처리 레시피

`review_queue.csv`의 `reason` 컬럼이 카테고리. 각 카테고리는 처리 패턴이 다름:

| 카테고리 | 처리 |
|---|---|
| `weak_name_only` / `name_mismatch` | 외국 학생 한글↔병음 이중표기가 대부분. roster `(학번, 이름)` 매칭이 강하면 (학번 정확 + 이름 NFC 정규화 후 일치) auto-approve. notebook의 다른 이름은 `name_aliases[]`로 보존. 매칭 약하면 user-decision. |
| `non_ipynb` (zip / pdf / 기타) | zip이면 내부에 `.ipynb` 있는지 1단계 탐색해서 발견 시 정식 승격. 없거나 깨졌으면 미제출(0점) — Phase 4 `non_submitter` 버킷으로 처리. 둘 다 auto, 결과만 사용자 보고. |
| `multiple_submissions` | **절대 auto-pick 금지**. 후보 파일들의 비교 화면(파일명·크기·셀 수·각 question response 길이)을 user에게 표로 보여주고 한 개 선택. 선택은 `decisions.json`에 `{학번, chosen_path, reason}` 기록. **예외**: 후보들의 content-hash가 일치하면 (zip wrapper + standalone `.ipynb`처럼 동일 내용이 다른 컨테이너로 두 번 들어온 흔한 케이스), auto-resolve해서 사용자 게이트 없이 진행. `decisions.json`에 `decision: auto_accept_identical_content`와 비교한 hash를 기록. |
| `kill_rule_borderline` | K1/K2/K3 trigger가 애매한 케이스 (예: 링크 문자열은 있지만 URL 패턴 아님). 카테고리 별로 한 페이지에 모아 사용자가 yes/no 클릭만 하면 되게 제시 (LLM 호출 안 함 — driver session이 이미 룰 평가 완료). |
| 기타 (`reason=`...) | agentic review로 들어가고, 새 카테고리 발견 시 이 표에 추가. |

### Rule-based checks (Step 1)

**rubric.json**
- Every entry has `question_index`, `max_points`, and at least one rubric item
- `sum(sub_item.max_points) == question_max_points` for each question
- If sub_question used: 모든 `(question_index, sub_question)` 쌍이 유일하고, sub_question max 합 = main max
- No duplicate `question_index`
- Schema matches `docs/SCHEMA.md`
- Criteria text length > minimum threshold (e.g. 20 chars) — short criteria often = incomplete extraction

**processed_outputs**
- Every roster student has a `{student_id}.json` (and vice versa — flag orphans both ways)
- Every student has every `question_index` from rubric (or explicit `absent: true`)
- All `response` fields NFC-normalized
- File-name → student-ID resolution: never fall back to last-N-digits (see `AGENTS.md` absolute rules); flag any ambiguous mapping
- `response` length > minimum (else flag as possibly-empty)
- Image fields decoded to non-empty paths (if claimed)
- Code-run-result fields parsed without exception (if claimed)
- File content matches handling path. If an extension says zip/pdf/etc. but content is a readable notebook or another supported shape, flag it instead of letting extension-only classification become a policy zero.
- External evidence link requirements have extraction artifacts when the rubric/policy depends on them. Missing or invalid links are reviewable policy findings, not hidden ordinary 0-point rows.

### Agentic review (Step 2)

For each flagged case, the driver session uses these tools:

| Tool | Action |
|---|---|
| `read_raw_submission(student_id)` | Open the original LMS file from `pre/data/submissions/` |
| `read_parsed(student_id)` | Open `processed_outputs/{student_id}.json` |
| `read_rubric_item(idx, sub?)` | Open the relevant rubric entry |
| `auto_fix(action)` | Propose a deterministic fix (e.g. NFC re-normalize a name) |
| `flag_for_user(reason)` | Cannot decide — surface to user |
| `approve(reason)` | Re-confirm the case is actually fine |

Apply a self-imposed turn cap per case to prevent runaway; pick a value that matches the model and case complexity.

### User decision (Step 3)

Present `findings.json` as a checklist:

```
Pre-critique findings (8 items):

[A] auto-fix proposed:
  1. student "김민수" — roster NFC vs parsed NFD mismatch → normalize parsed
  2. rubric Q5 sub_question="5-3" missing max_points → infer 1pt from Q5 total

[B] user decision needed:
  3. student_id 20231234 vs 20221234 in submissions/ both map to "이지은"
     → which is real?
  4. Q7 in rubric.json has only 1 sub_item with max 3, but question max is 5

[C] approved (no action):
  5. student "박서연" has empty Q2 response but submission file is empty → genuine
```

User accepts/rejects/edits each item. Save to `pre/critique/decisions.json`.

### Apply (Step 3 cont.)

Re-run affected preprocessing for accepted auto-fixes. Block Phase 3 entry until either decisions resolve or user explicitly waives a finding.

## Grade-critique

### Inputs
- `grade/runs/runNN/merged/{student}.json`
- `grade/runs/runNN/responses/parsed/`
- `pre/rubric.json`
- `pre/data/processed_outputs/`

### Rule-based checks (Step 1)

**Per-question integrity**
- `awarded_points <= max_points` for every sub_item
- `sum(sub_item.awarded_points) == total_score` (exact)
- `reasoning` field non-empty and length > minimum
- `grading_details` entries match rubric sub_items 1:1 (no missing, no extras)
- `ok: false` entries from `parsed/` — these need re-grading, not critique. Group them by stage-qualified error label such as `llm_json_parse`, `llm_timeout`, `llm_endpoint`, or `llm_schema`.

**Cross-student patterns**
- Statistical outliers per question (configurable, default ±2σ from mean)
- Near-duplicate response text (configurable similarity, default cosine ≥ 0.9) with score gap > threshold

Outlier flags are **statistical signal only — the default action is bulk keep**. Report counts and distribution shape, then move on unless the user asks to inspect cases. ±2σ on a left-skewed score distribution (most students at full marks) catches every legitimate low scorer; case-by-case review there has near-zero precision and burns a lot of budget for nothing. Open individual outliers only when the distribution is roughly symmetric *and* the user wants a closer look.

**sLM-specific (when batch used local sLM)**
- JSON shape errors that were patched during parsing — likely degraded reasoning
- Very short `reasoning` (sLMs often produce short justifications)
- `total_score` written as string instead of int
- **Reasoning ↔ score channel inconsistency**: sLMs sometimes write a fully positive or partial-credit `reasoning` but fill `awarded_points` with 0. The two channels are decoupled in generation, so the numeric field can silently disagree with the prose. Not a deterministic flag — false-positive rate is high on questions with binary / all-or-nothing rubrics where 0 is the legitimate outcome. Worth eyeballing manually: any case where a question's total_score is 0 across all sub_items **and** the student response is non-empty. If the case recurs at scale on a given assignment, consider promoting it to a rule.

**Failure clusters**
- Summarize failures by question/sub-question and `error_kind` before recommending retries.
- If one rubric unit has an unusually high parse/schema/failure rate, inspect whether preprocessing extracted the right unit and whether the prompt context matches the rubric before regrading broadly.
- Recommended fixes should state the exact retry scope: affected students, affected units, source failure criteria, and output log path.

**Policy zero / kill-rule review**
- Policy-triggered students remain reviewable, especially when the trigger came from missing or invalid external evidence.
- If the run preserved raw grading evidence, critique checks that reports can show both the raw graded score and final policy score.
- If the run explicitly short-circuited policy students, critique checks that `policy_zero=true` / `kill_rule` metadata explains why ordinary grading evidence is absent.

### Agentic review (Step 2)

Per flagged case, tools:

| Tool | Action |
|---|---|
| `read_response(student_id, q_idx)` | Re-read student answer |
| `read_rubric_item(q_idx, sub?)` | Re-read rubric |
| `read_similar_answers(q_idx, k=3)` | Pull k other students for calibration |
| `run_student_code(student_id, q_idx)` | (optional, programming assignments) actually execute |
| `propose_rescore({sub_item, awarded_points, reasoning})` | Terminal action — new score |
| `keep_original(reasoning)` | Terminal action — flag is false positive |

Loop cap: 10 turns per case.

### User decision (Step 3)

Same shape as pre-critique. Save accepted proposals to `grade/runs/runNN/critique/decisions.json`.

### Apply (Step 3 cont.)

Write `grade/runs/runNN/critique/critiqued_merged/{student}.json`. Phase 4 export uses `critiqued_merged/` when present, falling back to `merged/`.

**Never overwrite `merged/`.** It is the audit trail of what the batch model originally said.

### Final QA matrix

Before allowing Phase 4, produce a short matrix in the critique summary. This is the reviewer-style cross-check for the whole grading run, not just individual suspicious cases.

| Check | Pass condition | If failed |
|---|---|---|
| Parsed cache completeness | Every expected unit has a parsed file, or an accepted waiver | Run failed-only retry or ask user to accept partial output |
| `ok=false` accounting | Counts by `error_kind` reported | Write `failure_report.md` before Phase 4 |
| Failure clusters | Counts summarized by question/sub-question and stage-qualified error label | Inspect preprocessing/prompt for clustered units before broad retry |
| Rubric alignment | Every `grading_details[]` matches rubric sub_items 1:1 | Reparse/regrade affected units |
| Score arithmetic | Every total equals sum of sub_item scores and is within max | Fix deterministic arithmetic or regrade |
| Policy/kill-rule application | Policy-triggered students are reviewable; raw graded score is preserved when feasible; final-score reason is recorded | Fix grade/post metadata before LMS export |
| Manual review readiness | `manual_review.html` can show submitted work and per-rubric score controls for every `needs_review` row | Keep Phase 4 blocked or regenerate review UI |
| Outlier review | Statistical/near-duplicate flags reviewed or explicitly waived | Keep Phase 4 blocked |
| Source selection | Post will read `critiqued_merged/` if present, else `merged/` | Record source in post output summary |

## Folder layout summary

Big runs use the 3-file split (flagged_cases → findings → decisions) for audit traceability. **Small runs collapse to a single `decisions.json`** — the intermediate files are overhead when there are only a handful of cases.

| Run size | Pre critique | Grade critique |
|---|---|---|
| `review_queue ≤5` AND blocking finding 0 | `decisions.json` only | same |
| larger or has blocking findings | full 3-file split | same |

```
pre/
├── ...
└── critique/
    ├── flagged_cases.json     (큰 런만)
    ├── findings.json          (큰 런만)
    └── decisions.json         (항상)

grade/runs/runNN/
├── responses/
├── merged/                       (original — never overwrite)
└── critique/
    ├── flagged_cases.json     (큰 런만)
    ├── findings.json          (큰 런만)
    ├── decisions.json         (항상)
    └── critiqued_merged/         (post stage reads this if present)
```

## Configurability

Per-assignment overrides live in `assignments/<slug>/ASSIGNMENT.md`:
- Outlier threshold (default ±2σ)
- Reasoning length minimum (default 20 chars)
- Similarity threshold for near-dup detection (default 0.9 cosine)
- Whether `run_student_code` tool is enabled (default off, on for programming assignments)
- Per-question opt-out (e.g. "Q1 is binary — skip outlier check")

## When to skip critique

Critique is recommended, not mandatory. Skip cases:
- Tiny pilot run (<5 students) where manual eyeballing is faster
- Re-running an already-critiqued run with no upstream changes
- User explicitly opts out (record reason in the run notes or `ASSIGNMENT.md`)

---

## 한국어 요약

생성 직후에 도는 자가 검증 레이어. **Phase 2 직후 (pre-critique)** 와 **Phase 3 직후 (grade-critique)** 두 번 동작. 둘 다 같은 3-step 구조: **룰 기반 탐지 → 에이전트 케이스별 검토 → 사용자 accept/reject**.

**중요한 분리**: critique를 도는 LLM은 `grade workflow` 진행중인 driver agent 세션 자체. Phase 3 batch에 쓰는 (보통 로컬 sLM) endpoint는 critique에 사용하지 않음. 케이스 수가 적어서 강한 모델 써도 비용 무시 가능.

**Pre-critique가 더 중요한 이유**: pre에서 망가지면 Phase 3 비싼 배치가 GIGO됨. rubric 합산 오류, 학생-파일 매칭 실수, NFC/NFD 인코딩 불일치는 여기서 잡아야 함.

**Grade-critique가 잡는 것**: sub_item 합 ≠ total_score, 최대점 초과, sLM 환각, 학생 간 일관성 (비슷한 답 점수 격차), 통계 outlier. sLM은 reasoning은 칭찬·부분점수 평가인데 awarded_points만 0인 channel inconsistency가 가끔 나오므로, "응답 있는데 통째 0점" 케이스는 한 번 눈으로 훑는 게 안전.

**원본 merged 는 절대 덮어쓰지 않음**. `critiqued_merged/` 새 폴더에 쓰고 post 단계가 우선적으로 읽음. 감사 추적용.

**기본 흐름은 Step 1 → Step 3**. Step 2 (케이스별 agentic review) 는 옵트인. 사용자가 명시 요청하거나 분명히 case-by-case 판단이 필요한 카테고리에서만. 룰 결과가 노이지해도 same-run 안에서 패턴 재정의/제출물 까기 금지 — change-the-rules-to-fit-the-data가 됨. flagged > ~50 이면 기본 보고는 카운트/분포만, case dump는 옵트인. outlier는 통계만 보고 bulk keep이 기본 — 좌편향 점수 분포에서 ±2σ는 정상 저득점자만 잡음. `error_kind` 라벨 정합성은 critique 관심사 아님.
