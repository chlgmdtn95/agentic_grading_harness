# LLM endpoint operations

`grade.py` (Phase 3 batch) requires an **OpenAI-compatible chat-completions endpoint**. You can use either a local self-hosted endpoint or a hosted API provider — `grade.py` only needs `--api-base`, an auth token, and a model name.

## Two model tiers in this pipeline

This pipeline routes calls to two different models on purpose:

| Tier | Used in | Volume | Recommendation |
|---|---|---|---|
| **Batch model** | Phase 3 `grade.py` (N × M calls) | High | Local sLM (cheap, unlimited) OR LLM API if accuracy matters more than cost |
| **Critique model** | Phase 2/3 critique stages, run inside the `grade workflow` driver agent session | Low (~tens of cases) | Whatever driver agent is using — no separate setup needed |

Only the batch model is configured here. The critique runs in-session and does not need an endpoint of its own.

### Picking the batch model

`grade workflow` asks the user this in Phase 0. The tradeoff:

- **Local sLM**: $0/call, unlimited retries — but lower accuracy means more critique work downstream. Good for large classes where re-running is cheap.
- **LLM API**: higher per-call accuracy → fewer critique flags — but a full batch can cost real money. Good for small classes or one-shot grading.

Either way, the endpoint must be OpenAI-compatible.

## Minimal client check

```bash
# Replace <BASE>, <TOKEN>, <MODEL>:
curl <BASE>/models -H "Authorization: Bearer <TOKEN>"

curl <BASE>/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <TOKEN>' \
  -d '{"model":"<MODEL>","messages":[{"role":"user","content":"hi"}],"max_tokens":50}'
```

For local servers, the token is often any string (e.g. `lm-studio`); for hosted providers, use your real key.

## Reasoning models (`reasoning_content` field)

Some recent open-weight models — gemma-thinking variants, qwen-thinking, deepseek-r1, and similar — return the final answer in a non-standard `reasoning_content` field while `choices[0].message.content` comes back **empty**. A standard OpenAI client reads `content` only, so `grade.py` would mark every student `ok=false` with no signal that the endpoint was actually working.

**Always preflight your endpoint before launching Phase 3 batch.** Send one short test prompt and inspect both fields:

```bash
curl <BASE>/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <TOKEN>' \
  -d '{"model":"<MODEL>","messages":[{"role":"user","content":"return JSON: {\"ok\":true}"}],"max_tokens":200}' \
  | jq '.choices[0].message'
```

Check:
- Is `content` non-empty? → standard model, parse `content`.
- Is `content` empty but `reasoning_content` non-empty? → reasoning model. `grade.py` must fall back to `reasoning_content` when `content` is empty.
- Is the JSON answer at the end of `reasoning_content`, possibly after a `</think>` marker? → strip the thinking block, parse the tail.

Record which mode applies in `assignments/<slug>/ASSIGNMENT.md` under endpoint notes so re-runs and other driver agent sessions don't rediscover it.

## Match workers to server parallelism

- `grade.py --workers N` should equal the endpoint's parallelism cap.
- Local llama.cpp: `-np N`. Hosted APIs: rate-limit / TPM constraints determine N.
- Too many workers → queueing → `--timeout` exhaustion.
- Too few → wasted endpoint capacity.

## Timeout semantics

Do not rely on the HTTP client's timeout alone for local model calls. In Python, `urllib.request.urlopen(..., timeout=N)` is a socket connect/read timeout, not a guaranteed wall-clock cap for the whole LLM request. A local server can hold a connection in ways that make the observed elapsed time much larger than expected.

Generated `grade.py` scripts should enforce an outer wall-clock deadline around each request:

- run the actual HTTP call in a child process
- wait with a `time.monotonic()` deadline
- on timeout, `terminate()` the child, then `kill()` if it does not exit
- save the cache entry as `ok=false,error_kind="timeout"`
- do not silently retry those timeout cache entries on resume

This is separate from `--retry-timeout`, which is only for the one JSON-repair retry after malformed output.

## Setup your endpoint

Refer to the official documentation of your chosen tool:
- **llama.cpp**: https://github.com/ggerganov/llama.cpp
- **Ollama**: https://ollama.com/
- **vLLM**: https://github.com/vllm-project/vllm
- **LM Studio**: https://lmstudio.ai/
- **OpenAI**: https://platform.openai.com/docs/guides/text-generation
- **Anthropic**: https://console.anthropic.com/docs/api

Each tool has its own configuration. Key points:
- Record your `--api-base` URL and authentication token (or API key).
- Note the model name available on your endpoint.
- If using local self-hosted, start the server before running `grade.py`.
- For hosted APIs, ensure your quota/rate limits allow the number of `--workers` you plan to use.

## Safety

- **Do not restart the server or change options mid-grading.** All in-flight workers fail.
- When (re)starting, `pkill -f <server-process>` first to free the port.
- Switching models means a new `runNN`. Don't mix models within a single run.

## Health signals worth watching

- **Clustered `empty` responses on one endpoint** (0-byte / whitespace-only completions, often paired with connection reset) usually indicate a server-side issue — ctx overflow, model crash, OOM kill of the slot — not a student-content problem. If the same unit produces empty N times in a row, escalate to endpoint inspection rather than burning more retries.
- **Throughput collapse on one unit** while others finish normally often indicates a stuck slot — the server is still holding generation for a killed client. Streaming responses with a per-recv timeout help free the slot; see `docs/harness/grade.md` driver-agent notes.

---

## 한국어 요약

이 파이프라인은 **모델 두 단(tier)** 으로 갈림:

- **Batch 모델** (Phase 3 `grade.py`, N×M 호출): 비용의 99%가 여기. **사용자가 Phase 0에서 직접 선택** — 로컬 sLM 또는 LLM API.
- **Critique 모델** (Phase 2/3 critique): `grade workflow` 돌리는 driver agent 세션이 그대로 처리. 별도 endpoint 불필요.

여기 문서는 batch 모델 endpoint 운영 가이드.

`grade.py`는 **OpenAI 호환 chat-completions endpoint**만 있으면 됨:

- **로컬 sLM**: llama.cpp `llama-server`, Ollama, vLLM, LM Studio — 호출당 $0, 정확도 낮음 → critique 부담 ↑
- **LLM API**: OpenAI, Anthropic, Together, Groq 등 — 정확도 높음, 비용 발생

차이는 `--api-base`, 토큰, 모델명 셋팅만.

**확인**: `curl <BASE>/models` + `curl <BASE>/chat/completions ...`로 핑.

**워커 = 서버 슬롯 수 일치**: 로컬은 `-np N`, 호스팅은 rate limit이 슬롯 수. 워커가 슬롯보다 많으면 큐잉 → timeout.

**엔드포인트 구성**: 선택한 도구(llama.cpp, Ollama 등)의 공식 문서를 참고해 `--api-base`와 토큰/키를 기록하세요. 각 도구마다 설정이 다릅니다.

**안전**: 채점 중 서버 재시작·옵션 변경 금지. 모델 바꿀 거면 새 `runNN`.
