# grade/ stage blueprint

Grading: rubric × student response → LLM call → JSON parse → cache.

## Inputs

- `pre/rubric.json` — per-question grading criteria
- `pre/rubric_meta.json` — kill_rules, totals, bonus accounting (see `SCHEMA.md`)
- `pre/data/processed_outputs/{학번}_{이름}.json` — student responses + `kill_triggers[]` populated by preprocess
- An OpenAI-compatible LLM endpoint (see `docs/references/llm-endpoint.md`)

## Script: `grade.py`

```bash
python3 grade/scripts/grade.py --run-dir grade/runs/run01 --all --workers N
python3 grade/scripts/grade.py --run-dir grade/runs/run01 --name "Smith" --question 5 --no-resume
```

### CLI options
| Option | Default | Description |
|---|---|---|
| `--run-dir` | (required) | Output directory |
| `--all` | — | Grade every student |
| `--name PATTERN` | — | Substring match on student name (Unicode-normalized) |
| `--question N` | — | Only this `question_index` (includes all its sub_questions) |
| `--api-base` | (set per assignment) | OpenAI-compatible endpoint base URL |
| `--model` | auto-detect | First model loaded on the endpoint |
| `--temperature` | 0.1 | |
| `--max-tokens` | 8000 | Too low → JSON gets truncated and parsing fails. **Caps response only, not the request — see `--max-prompt-tokens` for input cap.** |
| `--max-prompt-tokens` | endpoint-dependent | Hard cap on input token count per request. Counted *before* calling the endpoint. If exceeded, abort the unit as `ok=false, error_kind=prompt_oversized` without sending. **Required defense against runaway cost on paid APIs (one student dumping a wordlist can cost $10+ per unit) and silent ctx overflow on local sLMs.** Driver agent sets this per-endpoint and records in `ASSIGNMENT.md` (typical: paid API → 50k, local sLM → `ctx_window - 4k`). |
| `--timeout` | 600 | Timeout for the primary LLM request only. **Raise to 900+ if any question has predicted response ≥ 3000 tokens, or if endpoint is a reasoning model** (those routinely take 200–400s per sub_question on local sLMs — real measurement: 319s for one 7-sub_item question). 600s default is tight. |
| `--retry-timeout` (singular, value) | 120 | Timeout value for the one JSON-repair retry after malformed/non-JSON output. Must stay shorter than `--timeout`; never reuse the primary timeout here. |
| `--retry-timeouts` (plural, flag) | off | Distinct option. Explicit user-approved retry of cached `ok=false,error_kind=timeout` units. Without this, timeout cache entries are reported and skipped. **One-letter spelling difference; do not confuse with `--retry-timeout` above.** |
| `--workers` | 1 | Match the endpoint's parallelism |
| `--no-resume` | off | Also re-grade `ok=true` cache entries |
| `--limit N` | — | First N students only (testing) |
| `--dry-run` | off | Print the assembled input; don't call the LLM |

## Behavior

For each student, first load policy flags from `processed_outputs[].kill_triggers`.

0. **Policy / kill-rule handling.** If the student has any `kill_triggers[]` entry with `status="auto"`:
   - Look up the rule in `rubric_meta.kill_rules` by `rule_id`.
   - Default behavior is **grade normally, then apply the policy zero in post/final**. This preserves the raw grading evidence for later review and lets final exports show both `graded_score` and `final_score`.
   - Save the trigger metadata alongside parsed/merged output where practical, e.g. `policy_flags:[{rule_id,effect,matched_value}]`, but do not overwrite the ordinary per-question grading record with zero-only placeholders.
   - Only short-circuit and skip LLM calls when the user explicitly chooses the cheaper path or the assignment policy says no underlying grading evidence is needed. In that opt-in mode, write `auto_zero=true`, `policy_zero=true`, and `kill_rule=<rule_id>` so post can distinguish "not graded by policy" from a normal 0.
   - Borderline (`status="borderline"`) should have been resolved during pre-critique. If any borderline remains at Phase 3 entry, fail loudly — don't auto-zero or auto-grade.

Then for each (student, question_index, sub_question?) tuple:

1. If `parsed/{student}/q{NN}_{sub?}.json` exists with `ok=true` → **skip** (resume).
   If it exists with `ok=false` and `error_kind="timeout"` → **do not silently retry**. Count these timeout failures, show previous elapsed times to the user, and wait for confirmation or changed settings before retrying. Implement this as an explicit flag such as `--retry-timeouts`.
2. Look up the student response in `processed_outputs.responses` by `question_index` alone. (Sub-questions share the same response.)
3. If response + code output + images are all empty → **auto-zero** (save with `auto_zero=true`, skip the LLM call).
4. **Count prompt tokens before sending.** If the assembled prompt exceeds `--max-prompt-tokens`, abort the unit as `ok=false, error_kind=prompt_oversized` and skip the API call. Record the measured token count in the failure record so the operator can decide whether to truncate the student's input upstream (Pre) or raise the cap. Do not silently retry.
5. LLM call → response field extraction (`content` first, fall back to `reasoning_content` when empty) → JSON parse → key normalization (defensive against models that emit slightly mistyped keys like `aw awarded_points`).
6. Success: save `{ok:true, parsed, raw:null, elapsed_sec}`.
7. If the response is non-empty but not parseable as JSON, retry **once** with a terse JSON-only repair prompt and `--retry-timeout`. The repair prompt should receive the raw model output and parser/schema error, and should not change scores except to make the JSON valid.
8. If the retry also times out or fails parsing, save `{ok:false, raw:<original_or_retry_output>, error:<exception>, error_kind:<timeout|json_parse|schema|endpoint|prompt_oversized|unknown>, elapsed_sec}`. Non-timeout failures may be retried on the next run; primary timeout and `prompt_oversized` failures require the confirmation gate above.
9. Append one line to `logs/timing.jsonl` immediately when the unit finishes.

After all students finish: collect `ok=true` parsed entries into `merged/{학번}.json` (note: filename uses ID only — see `SCHEMA.md` "Naming asymmetry").

If policy-triggered students were graded normally, include their policy flags in `merged/{student_id}.json` or an adjacent run-level policy file. Post needs this metadata to set `final_score=0` while preserving the raw graded score in audit columns.

## Output

```
grade/runs/run{NN}/
├── logs/{nohup.log, timing.jsonl, …}
├── responses/
│   ├── raw/{student_id}/q{NN}_{sub?}.txt      # raw LLM output (gitignore)
│   └── parsed/{student_id}/q{NN}_{sub?}.json  # parsed result (commit)
└── merged/{student_id}.json                    # ok=true only (commit)
```

## Background execution

See the `nohup` + `caffeinate -i` pattern in `docs/CONVENTIONS.md`.

Never edit `grade.py`, prompt files, rubric files, or endpoint settings while a batch process using them is still alive. Stop the process first, or leave the old run untouched and start a new `runNN` after edits. A live Python parent can spawn child workers that import the newly edited file, producing mixed-code results that look like real grading failures. If this happens, mark that run contaminated and create a fresh `runNN`; don't silently reuse its parsed cache.

## Pilot sequence (scale with batch size)

Run pilots by **grading unit**, not just by student count. A grading unit is one `(student, question_index, sub_question?)` endpoint call. If the script exposes `--limit N` as a student limit, then `--limit 1` may still execute many endpoint calls.

Scale the pilot to the batch — over-piloting a 26-call test wastes wall-clock, under-piloting a 5000-call production run wastes money.

| Total grading units in full batch | Pilot steps |
|---|---|
| ≤ 50 | 1. `--dry-run --limit 1 --question <small>` to inspect prompt. 2. One real unit (`--limit 1 --question <small>`). If both pass, launch the batch. |
| 51 – 500 | Add **one full student** (`--limit 1`) before the full launch — catches cross-question issues, kill-rule behavior, sub-question mapping. |
| > 500 | Add a **2–5 student small batch** (`--limit 2` or `--limit 5`) to estimate `ok=false` rate and elapsed distribution before reporting full-batch cost. |

On the one-unit call verify: parser success, `content` vs `reasoning_content` handling, fenced/`</think>` stripping, elapsed within `--timeout`, awarded points in `[0, max_points]`, `grading_details` length matches rubric.

If the pilot is clean, do not ask the user to review the sample before launching — the rubric and model were already approved upstream, and a clean pilot is the verification. Surface the sample only when the pilot output looks off (parse failure, out-of-range score, missing rubric item, or you genuinely don't trust the verdict).

Do not treat a one-student pilot as a one-call pilot unless the rubric has exactly one grading unit.

## After grading

1. List `ok=false` students × questions → report to user.
2. Summarize failures by `error_kind` and by question/sub-question before retrying. If failures cluster on one rubric unit, inspect whether preprocessing split/extracted the right unit before spending broad regrades.
3. Every retry, including a small targeted retry, must write its own durable log under `grade/runs/runNN/logs/` with scope, affected students × units, source failure criteria, and latest status. Do not rely on terminal stdout as the only progress record.
4. Run **grade-critique** before the post stage — especially important when the batch ran on a local sLM. See `docs/harness/critique.md`. Output lands in `grade/runs/runNN/critique/`; original `merged/` is preserved as audit trail.
5. Do not move to post until grade-critique has reported `ok=false` / missing-unit counts and the user has either fixed/regraded blockers or explicitly accepted partial output.
6. Move to the post stage (`docs/harness/post.md`). Post reads `critiqued_merged/` when present, else `merged/`.

**On natural completion, write a `run-dir/STATUS.done` sentinel.** Any external supervisor (watchdog, cron auto-revive) must check the sentinel before relaunching — without it, a finished batch can be silently restarted and contaminate the run. The sentinel records completion timestamp + total units; partial/aborted runs leave it absent.

## Prompt skeleton (minimum required slots)

The full prompt wording is **not specified** here — design it for the specific model and assignment, ask the user to review one sample before launching the batch. But the following slots are mandatory and the response schema is fixed (downstream parser depends on it).

**System message** (one paragraph): role ("you are a programming assignment grader"), language requirement (match user's locale), JSON-only output instruction.

**User message** must contain (in this order):
1. `question_text` + `points` (current question/sub_question)
2. `rubric[]` rendered as a checklist (sub_item + max_points + criteria)
3. `deduction_rules[]` rendered as a numbered list ("If condition C → penalty P") — only if non-empty
4. Student response: `response`, optionally `code run result`, optionally images (model-dependent — data URL vs HTTP URL)
5. `additional_notes` (from rubric entry top) appended last — clearly separated from rubric so the model doesn't treat notes as criteria

**Response JSON schema** (parser uses these keys verbatim):

```jsonc
{
  "question_index": 5,
  "sub_question": "5-1",        // omit if not applicable
  "total_score": 4,             // int, ≤ points
  "grading_details": [          // one entry per rubric sub_item, same order
    { "sub_item": "Function isolated",     "awarded_points": 3, "max_points": 3, "reasoning": "…" },
    { "sub_item": "Single responsibility", "awarded_points": 1, "max_points": 2, "reasoning": "…" }
  ],
  "final_feedback": "1-2 sentence summary to show the student"
}
```

`grading_details[]` length must match `rubric[]` length; the parser flags mismatch in critique. `total_score` must equal `sum(grading_details[].awarded_points)`.

## Notes for driver agent implementing `grade.py`

- The exact prompt wording (system message phrasing, ordering nuances, few-shot examples) is **not specified here** — tune for the specific model and ask the user to review one sample before running on the full batch.
- For multimodal questions (image inputs), the endpoint may accept `image_url` as data URL or HTTP URL — verify which your endpoint supports.
- **Response field fallback**: parse `choices[0].message.content` first. If empty, **fall back to `reasoning_content`** (reasoning-model variants put the answer there with empty `content`). If `reasoning_content` ends with a `</think>` marker followed by the JSON answer, strip the thinking block. Without this fallback, reasoning-model endpoints silently produce `ok=false` for every student. See `docs/references/llm-endpoint.md` "Reasoning models".
- **Client timeout may not reach the server during non-streaming generation.** The server doesn't necessarily check the socket while producing a single-shot response, so a killed client can leave the slot busy until natural completion, queuing subsequent requests behind zombie work. Symptom: timeout failures cluster on a single unit while overall throughput collapses. One way to make client-cancel propagate is to use streaming — per-chunk writes fail fast on closed sockets and free the slot.
- **Subprocess-based timeout enforcement can stall depending on environment** (OS / `multiprocessing` start method / I/O strategy — see streaming note above)**.** Even with an outer wall-clock wrapper around the LLM call, `terminate() → kill()` does not always pull a worker out of certain blocking I/O states immediately, so the parent's join can hang far past the deadline (recorded `elapsed_sec` ends up many multiples of the configured timeout). With streaming responses, a short per-recv socket timeout (inter-chunk gap) catches stalls without relying on the kill chain — chunks normally arrive sub-second, so a per-recv timeout of tens of seconds reliably surfaces stuck generations while the outer wrapper stays as a safety net.
- **Retry bound**: malformed JSON may trigger one repair retry, but that retry must use `--retry-timeout`, not `--timeout`. This bounds worst-case wall time per grading unit to roughly `timeout + retry_timeout`; do not loop until valid JSON.
- **Outer wall-clock timeout required**: `urllib.request.urlopen(..., timeout=N)` is not a reliable whole-request cap; it is socket-level connect/read timeout behavior. Wrap each LLM request in a child process and enforce an outer `time.monotonic()` deadline. On timeout, call `terminate()`, then `kill()` if needed, and save `error_kind="timeout"`.
- **Avoid threadpool for `workers=1`**: run jobs sequentially in the main process when `--workers <= 1`. Only use `ThreadPoolExecutor` for `--workers > 1`. On macOS, `ThreadPoolExecutor(max_workers=1)` plus `multiprocessing.get_context("spawn")` inside the worker thread can make timeout/debug behavior much harder to reason about.
- **Timeout failure cache**: distinguish primary request timeouts from parse/schema failures with `error_kind`. Resume should not automatically spend another full primary timeout on the same `(student, question)` without reporting the affected count and getting user confirmation.
- **Stage-qualified errors**: use error labels that tell the operator where to look: `pre_parse` / `pre_review` for preprocessing, `llm_json_parse`, `llm_timeout`, `llm_endpoint`, `llm_schema`, and `policy_auto_zero` for grading/post policy effects. Keep the raw internal exception too.
- **Progress visibility**: if using concurrent workers, prefer `submit()` + `as_completed()` over ordered `map()` so one slow unit does not hide completed work. Print per-unit results with flushing and append `timing.jsonl` as each unit finishes.
- **Raw preservation**: on `ok=false`, preserve the model text that caused the failure when available, plus an `error` string. Do not overwrite a useful raw response with only `JSONDecodeError`.
- **Schema validation before normalization**: check `len(grading_details) == len(rubric)` before zipping or normalizing. Extra model-emitted rows should be flagged, not silently discarded.
- **Endpoint preflight** before launching full batch: send one short prompt, inspect which field carries the answer, then run the actual `grade.py` parser on one real grading unit. Record response-field behavior and parser quirks in `assignments/<slug>/ASSIGNMENT.md`.
- **Sub-question cost scales N×.** When one question is split into N sub_questions, the student's response body (code, output, images) is re-sent on every sub_question call because sub_questions share the same response. A heavy submission therefore costs N× to grade that question. Decide the split with this in mind — splitting a question into 9 sub_items can multiply cost on the longest submissions by 9. Pre-stage should surface predicted prompt size per student so the operator can decide whether a split is worth it.
- **Order students by predicted prompt size descending** when launching the batch. Two wins: throughput becomes more uniform (heaviest students don't all land in one time slice and stall the queue late), and worst-case timeouts surface in the first hour instead of the last, giving the operator time to react before the run is mostly done.

### Request timeout — required properties

The grade script must enforce these properties; the exact wiring is left to the implementer.

- **Outer wall-clock cap per request.** HTTP client timeout alone (e.g. `urllib`'s socket timeout) is not enough; wrap each LLM call so a deadline measured with `time.monotonic()` decides when to give up.
- **Hard kill on overrun.** On deadline, attempt graceful termination first, then a hard kill if the worker is still alive. Raise/record `error_kind="timeout"`; do not silently retry on resume.
- **Robust IPC for terminated workers.** Use a transport that survives one side being killed (a one-way `Pipe` is a safe default on CPython; a `Queue` can dangle when the worker dies mid-write).
- **Avoid threadpool overhead for `workers <= 1`.** Run jobs sequentially in the main process for single-worker mode; use `ThreadPoolExecutor` only for `workers > 1`. This keeps timeout/debug behavior obvious on macOS.

Verification used during F1 hardening: a local slow HTTP server with `timeout=2` returned `TimeoutError wall-clock timeout after 2 seconds elapsed≈2.0`.

**Environment-specific verification belongs in the per-assignment file `assignments/<slug>/ASSIGNMENT.md` — `Environment verification` section** (created from `docs/templates/assignment.md` in Phase 1). The harness defines the requirement (timeout → fail → next student); the actual kill mechanism, preflight stall-test result, prompt-size cap, and any liveness layer vary by OS / endpoint / batch size and are recorded per-assignment by the driver agent during Phase 3 preflight.

### Optional outer liveness layer

In environments where the in-process kill chain has been observed to stall (certain OS + IPC + blocking-syscall combinations — see streaming note above), an **external watchdog process** alongside the batch can act as a safety net: periodically inspect the worker process tree and SIGKILL any worker that has been alive past `timeout × small_multiplier` (typical: 1.1×). The watchdog is environment-specific implementation, but the contract is generic:

- It must not run inside the same Python process tree as the batch (it has to survive the failure mode it's catching).
- Its threshold is process lifetime, not LLM call elapsed time — so the threshold should be a small multiple of `--timeout`, accepting that the actual kill lags polling cadence.
- A `STATUS.done` sentinel must short-circuit it: do not relaunch / SIGKILL on a finished run.

Record in `assignments/<slug>/ASSIGNMENT.md` whether a watchdog is in use, the threshold, and polling interval — driver agents resuming the run must not be surprised by external kills.

### Status reporting during long runs

When reporting periodic batch progress (hourly heartbeat, "is it still alive" checks), call shell tools directly. **Avoid routing the check through a separate cached / indexed lookup layer (e.g. delegating to a sub-process that may serve stale filesystem reads).** Counts and `PID alive?` must come from the live filesystem and `ps` at report time, not from any layer that can lag. Status lines should be *derived* from the inspection result — never use hardcoded `batch:alive` / `batch:done` strings, because the canary is precisely the case where derivation disagrees with the assumption.

---

## 한국어 요약

각 (학생, question_index, sub_question?) 단위로 LLM 호출 → 파싱 → 캐싱.

**옵션 표 핵심**:
- `--workers`는 endpoint 슬롯 수와 일치 (안 맞으면 큐잉 → timeout 위험)
- `--timeout`은 1차 요청 전용, 기본 600s, 큰 코드 문항은 900s 권장
- `--retry-timeout`은 JSON 복구 재요청 전용, 기본 120s. 재요청은 1회만 하고 1차 timeout을 재사용하지 않음
- `--max-tokens` 8000 권장 (잘리면 JSON 파싱 실패)
- `--no-resume`은 영향 학생 수 보고 후 컨펌

**동작**: resume 캐시 확인 → 응답 lookup (question_index만) → 전체 비면 auto_zero → LLM 호출 → JSON 실패 시 짧은 재요청 1회 → 키 정규화 → 파싱 성공 시 `ok=true` 저장, 실패 시 `raw`/`error` 보존하고 다음 실행에서 재시도.

**프롬프트 템플릿**: docs에 없음. 모델별로 설계 후 샘플 1개 사용자 검토 받고 풀배치 실행.
