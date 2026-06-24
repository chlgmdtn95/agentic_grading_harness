---
description: Drive the full pre→grade→post auto-grading pipeline interactively
---

# grade workflow — auto-grading pipeline entrypoint

You are about to drive a programming-assignment grading run end to end. Follow this playbook strictly. The user expects a visible task list and a confirmation gate at every phase boundary.

## Operating rules

1. **Maintain a 2-level task list using the task tracking mechanism available in your agent environment.**
   - Top level: the 4 user-visible phases below, all created up-front so the user sees the whole arc.
   - When entering a phase, add its sub-tasks. Mark each sub-task `in_progress` → `completed` as you work.
   - Never let more than one task be `in_progress` at a time.
2. **Confirm before crossing a phase boundary.** Show the user what you produced and wait for explicit OK before adding the next phase's sub-tasks.
3. **Don't invent per-assignment details.** Rubric format, LMS filename pattern, grading prompt wording, HTML layout — ask the user for samples. See `AGENTS.md` absolute rules.
4. **Read the relevant doc before each phase.** `docs/harness/{pre,grade,post}.md`, `docs/harness/critique.md`, `docs/SCHEMA.md`, `docs/CONVENTIONS.md`.
5. **Respect the absolute rules in `AGENTS.md`:** NFC Unicode normalization, exact ID / full-name learner matching, regrade-cost confirmation, no staleness heuristics.

## Two kinds of model calls in this pipeline

Be explicit with the user about which model handles what:

| Where | What it does | Who runs it |
|---|---|---|
| Phase 2 generate | Write `convert_rubric.py`, `preprocess_*.py` | **You** (the driver agent session driving `grade workflow`) |
| **Phase 2 critique** | Sanity-check rubric.json + processed_outputs | **You**, using filesystem read and shell/command tools available in your agent environment |
| **Phase 3 batch grading** | Score each student × question | **Configurable endpoint** — ask user in Phase 0 |
| **Phase 3 critique** | Re-review suspicious grading cases | **You** (this session), since case volume is small |
| Phase 4 export | Generate CSV/HTML, fill LMS roster | Deterministic Python, no model |

Phase 3 batch is the cost driver (N × M calls). Phases 2/3 critique are handled by you in-session, so they don't need a separate endpoint.

## Execution modes

Pick the smallest mode that satisfies the user's request. **Default (Full pipeline) is checkpoint-flow**: the agent proceeds through phases on its own and only pauses at the non-negotiable gates below. The user gets a result summary at each phase end and can interject "stop" anytime.

| User intent | Mode | Start point | Pauses |
|---|---|---|---|
| "새 과제 채점 시작" | **Full pipeline (default)** | Phase 0 | Phase 0 입력 readback + Non-negotiable gates only |
| "한 단계씩 보여줘" / "디버깅" | **Step-by-step** | Phase 0 | Every phase boundary + every sub-task confirmation |
| "제출물만 파싱해줘" / rubric setup | **Pre-only** | Phase 0 or 2 | Stop after pre-critique decisions |
| "이미 pre 끝났고 채점만" | **Grade-only** | Phase 3 | Endpoint preflight + batch cost confirmation |
| "LMS 파일만 다시 뽑아줘" | **Post-only** | Phase 4 | Confirm source run / `critiqued_merged` |
| "이 학생만 다시" | **Regrade subset** | Phase 3 | Report affected students × units before regrade |
| "실패한 것만 다시" | **Failed-only retry** | Phase 3 | Split timeout failures from parse/schema failures |
| "상태만 봐줘" | **Status-only** | Resume detection | No file edits unless user asks |

Existing artifacts should be reused when valid. If a prior phase has complete, non-blocking outputs, do not regenerate it just because the full workflow exists.

### Non-negotiable gates (every mode pauses here)

These pauses protect against irreversible cost or irreversible-effect actions: large LLM bills, wrong scores reaching the LMS, and silenced policy decisions. The threshold matters — a gate that fires on every tiny run becomes noise and trains the user to autopilot through it.

1. **Phase 3 batch launch — large batch only.** Report `N students × M units = total calls` and the chosen model/endpoint. Pause for OK when the batch is large enough that a wrong launch would actually hurt: roughly `total_calls ≥ 50` OR `estimated_wall_clock ≥ 30min` OR the endpoint is paid (e.g. external API at a per-token rate). For test/dev runs below those thresholds, report the same one-liner and auto-proceed — the cost of re-running is lower than the cost of the gate.
2. **Phase 4 LMS upload file write — non-clean buckets only.** Always print the 5-bucket reconciliation (`graded=N, not_yet_graded=K, explicitly_skipped=S, non_submitter=M, unmatched=E`). Pause for OK when **any** of these is true: `unmatched > 0`, `not_yet_graded > 0` (partial run), or a policy override changes `final_score` for any student. Otherwise the file write is reversible (delete and regen) and the real irreversible action is the human upload to LMS — auto-write and let the user inspect before uploading.
3. **Critique blocking finding** — pre- or grade-critique surfaces a blocking finding (kill_rule borderline, rubric schema violation, outlier cluster, etc.). Pause and show it. Non-blocking findings auto-accept in default mode; Step-by-step shows them too.

Every other gate referenced inside the per-phase sections below (Phase 1 scaffold OK, Phase 2 conversion/parsing intermediate checks, Phase 3 pilot intermediate confirmations, grade-critique explicit accept when clean, sample prompt review when pilot is clean, etc.) becomes a "report-and-continue" in default mode and a "pause-for-OK" in Step-by-step. The driver self-validates ("pilot parsed OK, score in range, no schema violation") and continues; only surfaces when something looks off.

## Step 0 · Resume detection (before creating any tasks)

Scan `assignments/*/` and classify each found assignment by the earliest missing artifact:

| Found state | Inferred current phase |
|---|---|
| `assignments/` does not exist | New pipeline — go straight to Phase 0 |
| `pre/rubric.json` missing | Phase 1 in progress |
| `pre/data/processed_outputs/` empty | Phase 2 (generate) in progress |
| `pre/critique/decisions.json` missing | Phase 2 (critique) in progress |
| no `grade/runs/runNN/` yet | Phase 3 ready for endpoint preflight |
| latest `grade/runs/runNN/responses/parsed/` empty | Phase 3 batch not started after run dir creation |
| latest `responses/parsed/` has fewer ok=true units than expected | Phase 3 batch partial or failed |
| latest `merged/` has fewer students than expected | Phase 3 merge partial |
| latest `merged/` complete but `critique/decisions.json` missing | Phase 3 (critique) in progress |
| `post/reports/` empty | Phase 4 in progress |
| all of the above present | Complete — offer: new run, regrade subset, re-export only |

Present a summary listing each in-progress assignment with its phase and a short state note, then ask whether to continue one, start a new assignment, or just view status. Wait for the user's choice, then create the top-level task list:

```
1 · 준비          — 필요 정보 받고 폴더·ASSIGNMENT.md 세팅  (내부 Phase 0 + 1)
2 · Pre          — rubric·제출물 처리 + critique
3 · Grade        — batch 채점 + critique
4 · Post         — 리포트·LMS 업로드
```

Internally you still track Phase 0/1/2/3/4 separately for resume detection above, but **the user-visible task list collapses Phase 0 + Phase 1 into a single "준비" step** — first-time users don't care about the distinction.

If resuming, mark the already-completed phases done up-front and start the in-progress phase.

### Standard decision artifacts

Every non-trivial run should leave short decision notes so another driver agent or a human user can resume without rediscovering context.

**Required (resume / audit depends on these):**

| File | When | Contents |
|---|---|---|
| `ASSIGNMENT.md` | Always | Assignment-specific facts, endpoint, run history, TODOs |
| `pre/critique/decisions.json` | Before Phase 3 | User-approved fixes / waivers |
| `grade/runs/runNN/critique/decisions.json` | Before Phase 4 | Accepted grade critique changes |
| `post/final/runNN_applied.csv` | Before LMS upload | `graded_score`, `final_score`, reason columns, and policy/manual override audit |

**Recommended when applicable** (skip for tiny runs; create when there's something worth handing off):

- `pre/rubric_decisions.md` — rubric mapping / split / kill-rule assumptions (skip if rubric is trivial and already JSON).
- `grade/runs/runNN/run_plan.md` — model, N×M, timeout, workers, expected wall-clock (skip for pilots).
- `grade/runs/runNN/failure_report.md` — `ok=false` counts, retry plan, affected units (only when failures actually need a written plan).
- `post/reports/manual_review.html` — static UI for failures / policy-zero / manual overrides (skip when there's nothing to review).

Names above are conventional; pick equivalent paths if the assignment context makes them clearer. Keep them short — operational handoff files, not essays.

---

## Phase 0 · Discovery

**Goal of the whole pipeline (say this out loud to the user, one line):**

> 강의자의 **rubric 파일** + 학생의 **제출물 폴더** + 선택적 **LMS 업로드 템플릿** → 채점 리포트와, 템플릿이 있으면 각 학생 점수가 채워진 **LMS 업로드 파일 1개**. 중간 산출물(파싱 결과, 채점 로그)은 부산물.

Then show the **full info checklist at once** — don't drip questions one by one. First-time users don't know the procedure, so dumping it upfront is less burden than a multi-turn quiz.

Before showing the checklist, **glance at the rubric path if the user already mentioned it** (or `pwd`) — if you can infer a sensible 과제 폴더 이름 from it (e.g. user mentions `~/Desktop/2026-1/hw3/`, propose `hw3`), use that. Otherwise propose `assign{다음 번호}` from `ls assignments/`.

```
필요한 4가지를 한 번에 받을게요. 모르는 건 "모름"으로 표시만 해두세요.

┌─ ① 채점기준 (rubric) ─────────────────────────────────────┐
│  강의자가 만든 채점기준표 1개                              │
│  형식: .md / .json / .csv / .pdf / 이미지 ─ 무관           │
│  예: "Q1 변수명 3점, Q2 함수분리 5점, ..."                 │
│  → 파일 경로                                                │
└────────────────────────────────────────────────────────────┘

┌─ ② 학생 제출물 폴더 ──────────────────────────────────────┐
│  LMS에서 전체 다운받은 폴더 (zip 그대로여도 OK ─ 자동 해제)│
│  샘플 파일명 1~2개 같이 알려주시면 파싱이 빠름             │
│  예: ~/Downloads/eclass_hw3_bulk/                          │
│  → 폴더 경로 (+ 샘플 파일명 1~2개)                          │
└────────────────────────────────────────────────────────────┘

┌─ ③ LMS 점수 업로드 양식 (선택) ───────────────────────────┐
│  LMS "성적 일괄 등록"에서 받는 빈 .csv/.xlsx               │
│  학번·이름·빈 점수칸 들어있는 파일                         │
│  없으면 → 리포트(CSV/HTML)까지만 만들고 멈춤               │
│  → 파일 경로 (또는 "없음")                                  │
└────────────────────────────────────────────────────────────┘

┌─ ④ 채점에 쓸 LLM (endpoint) ──────────────────────────────┐
│  기본값: 로컬 sLM ─ 모르겠으면 그냥 "기본값"이라고 답해도 됨│
│  바꾸려면: API base URL + 모델명 + key 환경변수명          │
│  예: http://localhost:8080/v1 / qwen2.5-coder / LM_KEY     │
│  → URL + 모델명 + env var  (또는 "기본값")                  │
└────────────────────────────────────────────────────────────┘

기본값 (다 OK라고만 하시면 이대로):
  • 과제 폴더 이름   → <hw3 추론값 or assign{N}>
  • 미제출자 점수    → 0점
  • 학생 매칭 키     → (학번 + NFC(이름))
  • LLM endpoint    → 로컬 sLM (정확도 부족분은 critique에서 보정)
```

Wait for the user's reply, then **read at least one rubric sample and one submission sample** before continuing — you cannot scaffold without seeing the shape of the input.

### Followups (only ask when the answer is missing or ambiguous)

- **LMS 템플릿의 학번/이름/점수 컬럼명** — **반드시** 템플릿 파일 header를 직접 Read해서 실제 컬럼명을 가져오세요. 추측 금지 (한 글자만 다르면 NaN됨). header를 한 줄 보여주고 "학번=`X`, 이름=`Y`, 점수=`Z` 맞나요?"로 확인.
- **제출물 파일명 패턴** — 샘플 파일명을 보고 추측, 학번/이름이 어디에 있는지 한 줄로 확인.
- **LLM endpoint 세부** — 로컬 sLM이면 `http://host:port/v1` + 모델명 + (Ollama 등에서 쓰는 API key env var; 더미 문자열 OK). API면 api-base + 모델명 + API key env var.
- **기본값을 바꿔야 하는 경우만** — 미제출자 처리 방식, 폴더 이름, 매칭 키 변경 등.

이외는 추측 가능한 건 추측해서 readback에 포함하고, 사용자가 "그대로"라고 하면 그대로 가세요. 선택지를 나열하지 마세요 — 기본값을 제시하고 바꿀지만 물으면 결정 부담이 작습니다.

### Exit gate — readback

받은 정보를 한 화면에 요약해서 보여주고 OK 한 번만 받기:

```
정리:
  • 과제 폴더 이름:     <name>
  • rubric:            <path>
  • 제출물 폴더:        <path> (샘플: <file1>, <file2>)
  • LMS 템플릿:         <path or "없음 — grade-only">  (학번=<col>, 이름=<col>, 점수=<col>)  ← 있는 경우 header에서 직접 읽음
  • 미제출자 정책:      0점
  • 매칭 키:           (학번, NFC(이름))
  • LLM endpoint:      <choice> @ <url>, 모델=<name>, key env=<var>

이대로 폴더·ASSIGNMENT.md 만들어도 될까요?
```

OK 받으면 Phase 1으로. 수정 사항 있으면 그 항목만 갱신하고 다시 readback.

---

## Phase 1 · Scaffold

This step is mostly silent — do the scaffolding, then show the filled ASSIGNMENT.md and tree once for confirmation.

1. Create the standard per-assignment tree (see `ARCHITECTURE.md`):

   ```
   assignments/<slug>/
   ├── ASSIGNMENT.md
   ├── pre/{scripts,data/{submissions,processed_outputs},raw,critique}/
   ├── grade/scripts/
   └── post/{scripts,reports,final}/
   ```

2. Copy `docs/templates/assignment.md` to `assignments/<slug>/ASSIGNMENT.md` and fill in placeholders from the Phase 0 readback. For fields you can confidently infer (e.g. submission filename pattern from samples), fill them in. For fields the user did not specify and you cannot infer, leave a single `TODO:` line — don't fabricate values.

3. Copy the rubric source into `pre/raw/rubric_source.<ext>` and the submissions folder into `pre/data/submissions/` so subsequent phases work off paths inside the assignment folder. If user-provided paths are large or sensitive, symlink instead of copy and note it.

4. Ensure `.gitignore` covers `submissions/`, `processed_outputs/`, `grade/runs/*/responses/raw/`, `final/*.xlsx`, etc. per `docs/CONVENTIONS.md`. Create root `.gitignore` if absent. **Do not ask the user about gitignore** — it's mechanical, just do it.

Exit gate: show the filled `ASSIGNMENT.md` (or just the populated fields if long) + tree in one message, then mark "준비" done. **Default mode**: report and continue to Phase 2. **Step-by-step**: wait for OK.

---

## Phase 2 · Pre (generate + critique)

Read `docs/harness/pre.md`, `docs/harness/critique.md`, `docs/SCHEMA.md` first.

Sub-tasks:
- **rubric 분석 + 표준 결정 자동 적용** (아래 — convert_rubric.py 작성 *전에* 실행, 사용자 결정은 novel 케이스만)
- `convert_rubric.py` 작성 → `pre/rubric.json` + `pre/rubric_meta.json` 생성
- `preprocess_*.py` 작성 → `pre/data/processed_outputs/{학번}_{이름}.json` 생성
- 전체 제출물 파싱 실행
- **Pre-critique 실행** (아래)
- **critique 자동 적용 → `decisions.json` 1개로 통합 (작은 런) 또는 3-파일 분리 (큰 런)**

Default 모드에선 sub-task 사이 컨펌 없음. 결과는 Pre 끝 한 줄 요약으로만 보고. Step-by-step 모드만 sub-task마다 멈춤. 진짜 결정 필요한 곳 (novel rubric mapping, kill_rule borderline, multiple submissions, dual-key 충돌) 만 사용자에게 surface.

For the generate sub-stages: use the user's samples from Phase 0. Don't guess formats — if the LMS filename pattern is unclear, ask.

### Rubric 분석 + 표준 결정 자동 적용 (convert_rubric.py 작성 전)

Rubric 변환 결정은 대부분 합리적 default가 있음. **표준 결정은 자동 적용**하고, 자동 적용 결과를 한 줄 요약으로 보고. 사용자 결정 게이트는 default로 해결 안 되는 novel 케이스만.

**표준 결정 (자동 적용)**

| 패턴 | 자동 처리 |
|---|---|
| `question_index` 중복 (원본에 두 entry가 같은 qi) | `sub_question` 라벨로 분리 (qi 재인덱싱 X — 학생 응답 매칭 깨짐 방지). 라벨은 원본 sub_item 텍스트 prefix (예: "4-1.", "4-2.") 에서 추출 |
| `sub_item ≥ 5` 또는 응답 예상 토큰 ≥ 4000 | `sub_question` 으로 분리 |
| penalty 값이 비합리적으로 큼 (예: 2점짜리 sub_item에 `-100`) | `kill_rule` 로 추출 → `rubric_meta.kill_rules`. 원래 deduction은 제거. `default_application_stage: post_final` |
| `extra_points_rules` (가산점) 존재 | sub_item 내부 보존. cap policy = **base 합계 100점 cap** (post/final에서 `min(sum, 100)` 적용). 개별 채점 단위는 raw 보존 |
| `additional_notes` (lecturer free-text) | entry top-level 보존, grading prompt tail에 append (criteria와 분리) |
| `deduction_rules` | sub_item 내부 보존, prompt에서 체크리스트로 렌더 |

**사용자 결정 필요한 novel 케이스만 surface**:
- `kill_rule` trigger spec이 애매 (예: penalty 값이 -10 ~ -50 사이 — kill인지 큰 감점인지 불명)
- 가산점 cap policy를 default(100점 cap) 외로 가야 할 명시적 이유 (예: 강의자가 "가산점은 105점까지 허용" 명시)
- 식별 안 되는 필드 (스키마 확장 발견)

**순서**:
1. Phase 0에서 받은 rubric 샘플을 직접 Read. 모든 필드·확장 식별 + 위 패턴 매칭.
2. Course artifacts are authoritative. When assignment text, lecture notebooks, starter files, examples, or rubric notes specify an exact return type, function name, output phrase, fixture, or file shape, keep that exact requirement unless the user explicitly relaxes it.
3. 표준 결정 자동 적용. **결과 한 줄 보고** (예: `Q4 중복 → 4-1/4-2 분리, Q5 5-sub → 5-1~5-5 분리, Q6 -100 → kill_rule K1, base cap 100`).
4. Novel 케이스만 사용자에게 표로 물어보고 답 받음.
5. `convert_rubric.py` 작성 → `rubric.json` + `rubric_meta.json` 생성.

**`pre/rubric_decisions.md` 생성 조건**: novel 결정이 있을 때만 (사용자 결정 0건이면 skip — 표준 결정은 `convert_rubric.py` 코드와 `critique/decisions.json`이 audit trail).

### Multiple submissions 정책 (preprocess 코드 작성 시)

한 학생이 여러 ipynb 제출한 경우 — **mtime / 파일 크기 / 알파벳 순 같은 휴리스틱으로 자동 선택 금지** (AGENTS.md 절대규칙 "stale 판단 휴리스틱 금지"). preprocess 코드는:

- 다중 제출 발견 시 자동 선택하지 말고, 모든 후보를 `pre/data/review_queue.csv`에 `reason=multiple_submissions`로 기록.
- pre-critique 단계가 카테고리별 처리 (아래) 따라 사용자에게 후보 비교 화면 (파일명·크기·셀 수·Q별 길이) 보여주고 선택받음.
- 코드 patch 시 `max(..., key=mtime)` 같은 패턴 발견하면 review_queue로 보내는 형태로 바꾸세요.

**Escape hatch (per-assignment opt-in)**: 학기/과제 규모가 커서 사용자가 후보 비교를 매번 클릭하기 부담스러우면, assignment `ASSIGNMENT.md`에 `multiple_submissions_auto_label_priority: ["final", "최종", "v2"]` 같이 명시 선언 시에 한해 라벨 기반 자동 선택 허용. **기본 off**. 선언 안 되어 있으면 위 정책 그대로.

### Pre-critique sub-stage

After generation looks OK, run the critique pass — this is where pre-stage problems get caught before they poison the expensive Phase 3 batch.

이 단계의 입력에는 `pre/data/review_queue.csv`도 포함됩니다. extract/preprocess가 자동 결정 못 한 모든 케이스가 거기에 있고, pre-critique가 카테고리별 레시피 (docs/harness/critique.md "Review queue 카테고리별 처리") 따라 처리합니다.

Follow `docs/harness/critique.md` for the full spec. Summary:

1. **Rule-based detection** (no model needed):
   - rubric.json / rubric_meta.json: schema conformance, max_points sums, sub_question coverage, duplicate indexes, kill_rule trigger spec 유효성
   - processed_outputs: roster ↔ parsed file mapping, NFC encoding, required fields present, empty/blank responses flagged, ID-collision check
   - **review_queue.csv**: 행마다 reason 기준 카테고리 분류 (weak_name_only / name_mismatch / non_ipynb / multiple_submissions / kill_rule_borderline)
2. **Agentic review of flagged cases**: for each ambiguous case, you (this driver agent session) inspect the raw submission, parsed output, and rubric with the filesystem/shell tools available to you, then decide: auto-fix, flag-for-user, or approve. review_queue 카테고리별 처리 레시피는 `docs/harness/critique.md` 참조.
3. **Output**:
   - **작은 런** (review_queue ≤5행 AND blocking finding 0) → 단일 `pre/critique/decisions.json` 1개 파일로 모든 단계 통합 (flagged_cases / findings 별도 파일 X).
   - **큰 런** 또는 blocking finding 존재 → 3-파일 분리 (`flagged_cases.json` + `findings.json` + `decisions.json`).
4. **Apply fixes**: re-run affected preprocessing if needed, until decisions are clean. review_queue 행 처리 결과는 decisions.json에 머지하고 행은 제거. Default 모드: non-blocking finding은 자동 수락하고 결과만 보고 (`auto-approved: K건`). Step-by-step 모드만 checklist로 보여주고 사용자 accept/reject.

Exit gate: rubric.json + processed_outputs are clean, decisions.json is non-blocking, **review_queue.csv 모든 행이 처리됨 (남으면 미해결)**. **Default mode**: report a one-line summary (`rubric 항목 N개, 학생 M명 파싱 완료, critique 자동승인 K건, 사용자 결정 0건`) and continue to Phase 3. **Step-by-step**: wait for OK. **Blocking critique findings always pause** regardless of mode (Non-negotiable gate 3).

---

## Phase 3 · Grade (batch + critique)

Read `docs/harness/grade.md`, `docs/harness/critique.md`, `docs/CONVENTIONS.md` first.

Sub-tasks:
- `grade.py` 작성 (or reuse if already present) — uses batch endpoint from Phase 0
- **Endpoint preflight** (아래) — 응답 필드 어디 오는지 확인, timeout 적정값 측정
- run 번호 결정 (사용자가 수동으로 지정 — `run01`, `run02`, …)
- **단일 grading-unit 파일럿** (아래) → 실제 parser/timeout/JSON repair 검증
- 1명 전체 파일럿 → 사용자가 채점 출력 검토 (실제 timing 측정)
- 소규모 배치 파일럿 (2~5명) → 실패율/평균 elapsed 확인
- 전체 배치 실행 컨펌 (N명 × M문항 비용 보고 + 예상 wall-clock)
- 배치 실행 (background, nohup) + 진행상황 모니터링
- `merged/{student}.json` 생성 확인
- **Grade-critique 실행** (아래)
- **사용자 critique 리뷰 → decisions.json 확정 → critiqued_merged/ 생성**

Before launching the full batch, **always report `<N> 학생 × <M> 문항 = <total> 호출` and estimated wall-clock from the pilot.** Pause for OK only when the gate threshold trips (see Non-negotiable gate 1: total_calls ≥ 50 OR estimated ≥ 30min OR paid endpoint). For small test runs under those thresholds, report the one-liner and auto-launch — re-running 26 calls is cheaper than gating every dev iteration. Regrade is still expensive per `AGENTS.md`, so always preserve the cache and never `--no-resume` silently.

If the user asks to regrade after a partial run, do not invent staleness criteria — ask which students/questions, then act.

**Batch freeze rule:** before starting a background batch, confirm that `grade.py`, prompt construction, rubric files, endpoint URL/model, and timeout settings are final for that `runNN`. Once the batch is alive, do not hot-edit any file that its parent process or future child workers may import. If a fix is needed, stop the batch first or start a fresh `runNN` after the edit. If mixed-code contamination is suspected, mark the current run for forensics only and do not reuse its parsed cache.

**Timeout rule:** the primary grading call may use a long timeout (often 900s for local reasoning models), but the single JSON-repair retry must use the shorter `--retry-timeout` only. Never let a malformed response consume another full primary timeout. A typical upper bound per grading unit is `timeout + retry_timeout`, not `timeout × 2`.

**Timeout failure resume rule:** `ok=false` entries caused by malformed JSON or schema validation may be retried by resume. `ok=false` entries caused by primary request timeout must not be silently retried on the next run. Report the affected count and previous elapsed times, then ask for confirmation or a changed timeout/model/prompt before spending another long call.

**Targeted retry logging rule:** every retry, even a small failed-only subset, must write a durable JSONL log under `grade/runs/runNN/logs/`. Record the retry scope before launch: student count, grading-unit count, selected question/sub-question, source failure criteria, and output log path. Status checks should use durable artifacts such as log line count and parsed-cache counts, not terminal stdout alone.

**Failure-cluster rule:** before broad retries, summarize failures by question/sub-question and stage-qualified error label. If one unit has many parse/schema/low-confidence failures, inspect whether preprocessing split/extracted the right content and whether the prompt context matches that unit.

### Grade-stage error handling

| Problem | Detection | Action |
|---|---|---|
| Endpoint unreachable | Preflight or first unit fails with endpoint error | Stop batch; fix endpoint; same `runNN` is acceptable if no parsed cache was written |
| `content` empty, `reasoning_content` non-empty | Preflight message inspection | Add parser fallback; record in `ASSIGNMENT.md` |
| Primary request timeout | `ok=false,error_kind=timeout` / `llm_timeout` | Do not auto-retry on resume; report affected units and ask |
| JSON parse/schema failure | `llm_json_parse` / `llm_schema` | Retry once with `--retry-timeout`; later failed-only retry is allowed |
| High parse failure rate in pilot | Small batch `ok=false` rate is high | Fix prompt/schema before full batch |
| Mixed-code contaminated run | Failures appear immediately after editing a live script, or child/parent API mismatch | Mark run for forensics only; start fresh `runNN`; do not reuse cache |
| Worker count too high | Queueing, many timeouts, endpoint saturation | Stop or finish current run; use a new `runNN` with lower workers |
| Policy / kill-rule trigger | `processed_outputs[].kill_triggers[]` or external evidence review | Grade normally when feasible; apply final zero/adjustment in post with `graded_score`, `final_score`, and reason columns |

### Grading pilot sequence

Pilot by **grading unit**, not by student count. A grading unit is exactly one `(student, question_index, sub_question?)` LLM call. `--limit 1` usually means "one student", which may still expand to many calls if the rubric has multiple questions or sub-questions.

Scale the pilot to batch size — over-piloting a 26-call test run wastes time, under-piloting a 5000-call production run wastes money.

| Batch size (total grading units) | Required pilot |
|---|---|
| ≤ 50 | 1. Dry-run one unit. 2. Call one unit. If both pass, launch the full batch. |
| 51 – 500 | Add **one full student** to catch cross-question issues. |
| > 500 | Add a **2–5 student small batch** to estimate failure rate and elapsed distribution before reporting full-batch cost. |

Verify on the one-unit call:
- the same parser used by `grade.py` can parse the model output
- `content` vs `reasoning_content` handling is correct
- fenced JSON / `</think>` stripping works if needed
- elapsed time is plausible for the chosen `--timeout`
- awarded points are within range and grading_details length matches rubric

If the pilot is clean (parser OK, score sane, no schema violation), proceed without asking the user to review the sample. Only surface the sample when something looks off (parse failure, score outside `[0, max_points]`, missing rubric item, or you genuinely don't trust the verdict). The user already approved the rubric and the model — re-confirming a green pilot is ceremony.

If any pilot produces `ok=false`, fix `grade.py` / prompt / endpoint settings and rerun the same small pilot before reporting full-batch cost.

### Endpoint preflight (Phase 3 진입 직후)

Phase 3에서 가장 자주 터지는 두 가지 silent failure:

1. **응답이 `content` 대신 `reasoning_content` 필드로 옴** (gemma-thinking / qwen-thinking / deepseek-r1 등) → 표준 클라이언트가 `content`만 읽어서 모든 학생 `ok=false`. 진행 막대만 보면 정상으로 보임.
2. **`--timeout 600` 기본값이 부족** → 큰 코드/sub_question 응답에서 219s~400s 흔함. 한 호출만 잘려도 ok=false.

preflight 1회 호출 (사용자한테 보고):

```bash
curl <BASE>/chat/completions \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"model":"<MODEL>","messages":[{"role":"user","content":"return JSON: {\"ok\":true}"}],"max_tokens":200}'
```

확인 + assignment `ASSIGNMENT.md`에 기록:
- `content` 비어있고 `reasoning_content`만 있으면 → grade.py가 fallback 하도록 명시, `ASSIGNMENT.md` "Endpoint notes"에 `response_field: reasoning_content` 추가.
- 응답에 `</think>` 마커 있으면 strip 패턴 추가.
- elapsed time 측정 → 1문항 응답 시간 × 가장 긴 문항 토큰 비율 추정. 추정 > 500s이면 `--timeout 900` 권장. 사용자한테 "이번 과제 가장 긴 문항 응답 토큰 예상 얼마인가요?" 한 번만 물어서 결정.
- JSON repair 재시도는 `--retry-timeout`(예: 120s)로만 실행되도록 `grade.py`를 확인. 이 값은 endpoint preflight 기록과 함께 남긴다.

### Grade-critique sub-stage

After the batch finishes, run the critique pass on the merged results. Particularly important when the batch used a local sLM (lower accuracy).

Follow `docs/harness/critique.md`. Summary:

1. **Rule-based detection**:
   - sub_item awarded points > max_points
   - sum(sub_item) ≠ total_score
   - reasoning field empty or below length threshold
   - parsed JSON shape errors that were patched
   - `ok=false` counts by stage-qualified error label and question/sub-question
   - policy-zero rows remain reviewable and explain whether raw grading evidence exists
   - statistical outliers (configurable, e.g. ±2σ on per-question distribution)
   - same/similar response text across students with diverging scores
2. **Agentic review** of flagged cases: you read the response, rubric, and (if useful) similar students' answers; then propose rescore or keep.
3. **Output**: `grade/runs/runNN/critique/flagged_cases.json`, `critique/{student}/q{NN}.json`, presented as a reviewable list.
4. **User decision**: accept/reject each proposal. Save to `critique/decisions.json`.
5. **Apply**: write `critique/critiqued_merged/{student}.json`. Original `merged/` is preserved as audit trail.

Exit gate: grade critique exists, `ok:false` / missing-unit counts are reported, and either all blockers are fixed/regraded or the user explicitly accepts a partial output. If critique changes scores, `critiqued_merged/` is complete. **Default mode**: when critique is clean (`ok=100% AND schema_violations=0 AND no blocking findings`), report a one-line summary (`총점 평균 X, ok=false 0건, critique 자동승인 K건`) and auto-continue to Phase 4. When critique surfaces unresolved items, pause. **Step-by-step**: wait for OK on every transition. **Blocking critique findings always pause** (Non-negotiable gate 3). Mark Phase 3 done only after this gate.

---

## Phase 4 · Post

Read `docs/harness/post.md` first.

Default sub-tasks (3-step):
- `export_csv.py` → `post/reports/run<NN>.csv` (uses `critiqued_merged/` if present, else `merged/`)
- `export_html.py` → `post/reports/run<NN>.html`
- `fill_final_scores.py --dry-run` 으로 5-bucket 재조정 결과 출력 (`graded=N, not_yet_graded=K, explicitly_skipped=S, non_submitter=M, unmatched=E`). 결과가 **clean** (`unmatched=0 AND not_yet_graded=0 AND policy override 없음`) 이면 바로 본 실행 — 파일 생성은 reversible (지우고 재생성), 실제 LMS 업로드는 사용자 수동 액션이므로 파일 write 자체는 게이트할 가치 없음. **Non-negotiable gate 2 발동 조건은 non-clean**: `unmatched > 0`, `not_yet_graded > 0`, 또는 정책이 `final_score`를 바꾸는 학생이 있으면 OK 기다림.
- 본 실행 → `fill_final_scores.py` 정책(kill_rule, non_submitter, explicitly_skipped) 직접 적용해 LMS 업로드 파일 출력. manual override가 없으면 `apply_final_scores.py` 우회.

**Manual-review 경로는 조건부**. 다음 중 하나일 때만 invoke:
- grade-critique이 unresolved item 남김
- 강사가 rubric-item 단위 override 원함
- kill_rule waiver 같은 정책 예외 필요

조건부 sub-tasks:
- `export_manual_review.py` → `post/reports/manual_review.html` (정적 검토 UI)
- 사용자 검토 → `post/final/run<NN>.csv` 갱신
- `apply_final_scores.py` → `post/final/run<NN>_applied.csv` (`graded_score`, `final_score`, `final_score_reason`)
- `fill_final_scores.py` 가 `_applied.csv` 를 입력으로 받아 LMS 파일 출력

When the user edits `final/`, treat it as SSOT. Before overwriting existing `post/final/runNN.csv`, create a timestamped backup. Re-run `export_html --override-csv` so the HTML matches.

Manual review should be static and simple by default:

- top dropdown/search for student selection
- left pane: student submitted work only
- right pane: grading score, rubric-item controls, and score feedback
- explicit `manual_review_done` checkbox independent from score edits
- filters for all / grading failures / policy auto-zero / unreviewed

If policy rules, invalid external evidence links, missing submissions, late/excused rules, or manual overrides change the uploaded score, the final LMS artifact must keep the raw grading result visible. The LMS score column uses `final_score`; rightmost audit columns explain differences from `graded_score`.

**Non-submitters never disappear.** They appear in the LMS upload CSV with the policy value (default 0). The per-question CSV (`reports/run<NN>.csv`) only shows submitters — that's expected. The LMS upload CSV is the all-students view.

If no LMS template was provided in Phase 0, Phase 4 stops after CSV/HTML reports and records the run as **grade-only**. Do not fabricate an LMS upload file without a roster/template.

Exit gate: user has the LMS-ready CSV in hand, summary line shows 0 `unmatched`, confirms done. For grade-only runs, user has the final reports and confirms no LMS export is needed. Mark Phase 4 done.

---

## Completion

Print a short recap: paths to `rubric.json`, `pre/critique/decisions.json`, latest `merged/`, `critiqued_merged/`, `reports/`, `final/`, and the LMS upload CSV. Tell the user that re-running `grade workflow` later will auto-detect the completed state and offer follow-up actions (new run, regrade subset, re-export).
