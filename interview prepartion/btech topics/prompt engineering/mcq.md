# Prompt Engineering — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, exam-pattern style. Prompt engineering isn't a formula-driven subject like OS or DBMS, so the numerical angle here is different: token counting, context-window budgeting, cost-per-call arithmetic, few-shot/retry overhead, RAG chunking math, and prompt-version comparison metrics — all genuinely quantitative ground this syllabus's own modules (and practice exercises) touch on.

---

## Module 1: LLM and Prompt Fundamentals

**1.** Using the rough heuristic "≈4 characters per token" for English text, a 600-character prompt is approximately how many tokens?

A. 150 tokens
B. 600 tokens
C. 100 tokens
D. 240 tokens

<details><summary>Answer</summary>

**A — 150.**

Token-count estimation lets you predict context-window usage and API cost before sending a prompt. The widely used rule of thumb for English text is that 1 token ≈ 4 characters, so dividing character count by 4 gives a quick token estimate.

**Formula:** `tokens ≈ characters / 4`

| Step | Value |
|---|---|
| Prompt length | 600 characters |
| Divide by 4 chars/token | 600 / 4 |
| Estimated tokens | **150** |

**Final answer: ≈150 tokens.**

</details>

**2.** An ambiguous prompt needs an average of 3 clarification round-trips before producing a usable answer, each taking 2 minutes of user waiting. A clear, well-specified prompt gets a usable answer in 1 round-trip. How much time does writing the clear prompt save?

A. 4 min saved
B. 6 min
C. 2 min
D. 0 min

<details><summary>Answer</summary>

**A — 4 min.**

Prompt clarity directly affects the number of clarification round-trips needed to reach a usable answer — an ambiguous prompt forces extra back-and-forth, each round-trip costing real user time.

**Formula:** `time = round-trips × time per round-trip`; `saved = ambiguous time − clear time`

| Prompt type | Round-trips | Time/round-trip | Total time |
|---|---|---|---|
| Ambiguous | 3 | 2 min | 6 min |
| Clear | 1 | 2 min | 2 min |

**Final answer:** Saved `= 6 − 2 = 4 min`.

</details>

---

## Module 2: Prompt Design Patterns

**3.** A zero-shot prompt uses 50 tokens. Each few-shot example adds 80 tokens. What is the total token count of a 3-shot prompt?

A. 290 tokens
B. 240 tokens
C. 130 tokens
D. 50 tokens

<details><summary>Answer</summary>

**A — 290.**

Few-shot prompting adds worked examples to steer the model's output format/behavior, but each example consumes tokens on top of the base (zero-shot) prompt — this is the "few-shot token tax."

**Formula:** `total tokens = base tokens + (number of examples × tokens per example)`

| Component | Tokens |
|---|---|
| Base (zero-shot) prompt | 50 |
| Example 1 | 80 |
| Example 2 | 80 |
| Example 3 | 80 |
| **Total** | **290** |

**Final answer: 290 tokens.**

</details>

**4.** At $0.01 per 1,000 input tokens, running the 290-token, 3-shot prompt (MCQ 3) across a 10,000-call batch job — what is the total input token cost?

A. $29.00
B. $2.90
C. $290.00
D. $0.29

<details><summary>Answer</summary>

**A — $29.00.**

Batch-job cost scales linearly with per-call token usage: total tokens processed is calls × tokens/call, and billing is normally quoted per 1,000 tokens.

**Formula:** `cost = (calls × tokens/call / 1,000) × price per 1,000 tokens`

| Step | Calculation | Result |
|---|---|---|
| Total tokens | 10,000 calls × 290 tokens | 2,900,000 tokens |
| Price-unit count | 2,900,000 / 1,000 | 2,900 units |
| Cost | 2,900 × $0.01 | **$29.00** |

**Final answer: $29.00.**

</details>

**5.** A large request is decomposed into 4 sequential sub-tasks, each needing its own prompt call averaging 120 input + 80 output tokens. What is the total token usage (input+output) across all 4 sub-tasks?

A. 800 tokens
B. 200 tokens
C. 480 tokens
D. 320 tokens

<details><summary>Answer</summary>

**A — 800.**

Task decomposition splits a large request into sequential sub-task prompts; each sub-task call has its own input+output token cost, and the costs add up across all sub-tasks.

**Formula:** `total tokens = number of sub-tasks × (input tokens + output tokens per sub-task)`

| Sub-task | Input tokens | Output tokens | Subtotal |
|---|---|---|---|
| 1 | 120 | 80 | 200 |
| 2 | 120 | 80 | 200 |
| 3 | 120 | 80 | 200 |
| 4 | 120 | 80 | 200 |
| **Total** | | | **800** |

**Final answer: 800 tokens.**

</details>

**6.** Generating 5 MCQs *with* one worked example in the prompt costs 450 tokens and achieves a 90% correctly-formatted rate (4.5 of 5). *Without* the example, it costs 280 tokens but only a 60% correct-format rate (3 of 5). What is the token cost per *correctly-formatted* question in each case?

A. With example ≈100 tokens/correct question; without ≈93.3 — slightly cheaper per correct output despite the lower raw format-success rate
B. With example = 90 tokens/correct; without = 60
C. Both are equal at 100 tokens/correct
D. With the example is always cheaper per correct output

<details><summary>Answer</summary>

**A — With example ≈100 tokens/correct; without ≈93.3 tokens/correct.**

Raw token cost per call isn't a complete efficiency metric when outputs can be malformed — "cost per correct output" normalizes for the success rate, revealing which approach is truly more economical.

**Formula:** `tokens per correct output = tokens per call / number of correctly-formatted outputs`

| Approach | Tokens/call | Correct outputs (of 5) | Tokens per correct output |
|---|---|---|---|
| With example | 450 | 4.5 (90%) | 450 / 4.5 = 100 |
| Without example | 280 | 3.0 (60%) | 280 / 3 ≈ 93.3 |

**Final answer:** With example ≈100, without ≈93.3 — skipping the example is marginally *cheaper per correct output* despite its lower raw success rate.

</details>

---

## Module 3: Structured Outputs and Reusable Templates

**7.** Writing a one-off prompt from scratch takes 10 minutes per subject. A reusable template (with `{subject}`, `{module}`, `{question_count}` variables) takes 30 minutes once to build, then 1 minute per subject to instantiate. Across 12 subjects, what is the total time for each approach, and the time saved?

A. One-off = 120 min; reusable = 42 min; saved = 78 min
B. One-off = 120 min; reusable = 120 min; saved = 0 min
C. One-off = 10 min; reusable = 30 min
D. Saved = 90 min

<details><summary>Answer</summary>

**A — One-off = 120 min; reusable = 42 min; saved = 78 min.**

Reusable prompt templates trade a one-time authoring cost for a much lower per-instance cost; this is the classic "build vs. repeat" tradeoff — the template pays for itself once total instances are large enough.

**Formula:** `one-off total = subjects × time/subject`; `template total = build time + subjects × instantiate time`

| Approach | Build cost | Per-subject cost (×12) | Total |
|---|---|---|---|
| One-off from scratch | 0 | 12 × 10 = 120 | 120 min |
| Reusable template | 30 | 12 × 1 = 12 | 42 min |

**Final answer:** Saved `= 120 − 42 = 78 min`.

</details>

**8.** A structured-JSON-output prompt is run 200 times; 14 outputs fail schema validation. What is the failure rate, and how many outputs need a retry?

A. 7% failure; 14 retries needed
B. 14% failure; 28 retries
C. 3.5% failure; 7 retries
D. 70% failure; 140 retries

<details><summary>Answer</summary>

**A — 7% failure; 14 retries needed.**

Schema-validation failure rate measures how often structured-output prompting (e.g., forcing JSON) produces a response that doesn't conform to the required schema — a key reliability metric for structured-output pipelines.

**Formula:** `failure rate = failed outputs / total outputs`; `retries needed = failed outputs × 1 (one retry each)`

| Step | Value |
|---|---|
| Failed outputs | 14 |
| Total outputs | 200 |
| Failure rate = 14 / 200 | 7% |
| Retries needed (1 per failure) | 14 |

**Final answer: 7% failure rate; 14 retries needed.**

</details>

**9.** Using the 7% failure rate (MCQ 8), if each retry costs one additional full API call (same 300-token average as the original) for an initial batch of 1,000 calls, how many extra tokens are spent on retries alone (1 retry per failure, no cascading failures)?

A. 21,000 extra tokens
B. 7,000
C. 70,000
D. 300

<details><summary>Answer</summary>

**A — 21,000 extra tokens.**

Retry overhead is the hidden extra token cost caused by a non-zero failure rate: every failed call that needs a retry effectively doubles the token spend for that one request.

**Formula:** `extra tokens = (batch size × failure rate) × tokens per retry call`

| Step | Calculation | Result |
|---|---|---|
| Extra (retried) calls | 1,000 × 0.07 | 70 calls |
| Tokens per retry call | — | 300 tokens |
| Extra tokens | 70 × 300 | **21,000** |

**Final answer: 21,000 extra tokens.**

</details>

---

## Module 4: Token Usage and Context Management

**10.** A model has a 128,000-token context window. A conversation has already consumed 95,000 tokens of history. How much budget remains for the new prompt plus the response?

A. 33,000 tokens
B. 95,000 tokens
C. 128,000 tokens
D. 23,000 tokens

<details><summary>Answer</summary>

**A — 33,000.**

A model's context window is a fixed token budget shared by conversation history, the new prompt, and the response. Remaining budget is what's left after subtracting tokens already consumed by history.

**Formula:** `remaining budget = context window size − tokens already consumed`

| Step | Value |
|---|---|
| Context window | 128,000 tokens |
| History consumed | 95,000 tokens |
| Remaining budget | **33,000 tokens** |

**Final answer: 33,000 tokens remain for prompt + response.**

</details>

**11.** The full question bank for a subject is 45,000 tokens; just the relevant section is 3,200 tokens. At $0.01 per 1,000 input tokens, what is the cost difference per call between using the full bank as context versus using only the relevant excerpt?

A. ≈$0.42 saved per call using the excerpt
B. ≈$0.45
C. ≈$0.032
D. ≈$0.013

<details><summary>Answer</summary>

**A — ≈$0.42 saved per call.**

This compares "context stuffing" (sending an entire document as context) against sending only the relevant excerpt — a core cost-control idea behind retrieval-based context selection (and RAG, covered later).

**Formula:** `cost = (tokens / 1,000) × price per 1,000 tokens`; `savings = full-context cost − excerpt cost`

| Context used | Tokens | Cost |
|---|---|---|
| Full question bank | 45,000 | 45 × $0.01 = $0.45 |
| Relevant excerpt only | 3,200 | 3.2 × $0.01 = $0.032 |

**Final answer:** Savings `= $0.45 − $0.032 ≈ $0.42` per call using the excerpt.

</details>

**12.** A prompt asks for 5 numerical MCQs, averaging 180 tokens each (question+options+explanation). What minimum output token budget should be requested to avoid truncation, with a 10% safety margin?

A. ≈990 tokens
B. 900 tokens
C. 180 tokens
D. 1,800 tokens

<details><summary>Answer</summary>

**A — ≈990 tokens.**

Output-budget planning means requesting enough max-output tokens to avoid truncation; a safety margin on top of the expected average absorbs normal variance in response length.

**Formula:** `requested budget = (items × avg tokens/item) × (1 + safety margin)`

| Step | Calculation | Result |
|---|---|---|
| Base output (no margin) | 5 × 180 | 900 tokens |
| Apply 10% safety margin | 900 × 1.1 | **990 tokens** |

**Final answer: ≈990 tokens.**

</details>

**13.** Generating 10 usable MCQs costs 3,000 input + 1,800 output tokens on the first attempt, but 1 of the 10 outputs fails validation and needs a retry costing 300 input + 180 output tokens. What is the total token spend per usable result (total tokens / 10)?

A. 528 tokens/result
B. 480 tokens/result
C. 500 tokens/result
D. 5,280 tokens/result

<details><summary>Answer</summary>

**A — 528 tokens/result.**

Total token spend per usable result accounts for both the original generation cost and any retry cost needed to fix validation failures, giving a true "all-in" efficiency figure rather than just the first-attempt cost.

**Formula:** `tokens per result = (initial input + initial output + retry input + retry output) / usable results`

| Component | Input | Output |
|---|---|---|
| Initial attempt | 3,000 | 1,800 |
| Retry (1 failed item) | 300 | 180 |
| **Total tokens** | | **5,280** |

**Final answer:** `5,280 / 10 results = 528 tokens/result`.

</details>

**14.** A 1,000,000-token conversation history must be trimmed to fit within a 50,000-token budget for the next call. What percentage of the original history can be retained?

A. 5%
B. 50%
C. 0.5%
D. 95%

<details><summary>Answer</summary>

**A — 5%.**

Context trimming (summarizing or dropping old turns) is required when conversation history exceeds the available budget; the retainable percentage tells you how aggressively history must be cut.

**Formula:** `retained % = target budget / original history size`

| Step | Value |
|---|---|
| Original history | 1,000,000 tokens |
| Target budget | 50,000 tokens |
| Retained % = 50,000 / 1,000,000 | **5%** |

**Final answer: 5% of the original history can be retained.**

</details>

**15.** Each conversation turn adds 250 tokens (user message + assistant response) to the cumulative history that must be resent every turn (most chat APIs are stateless). Starting from a persistent 500-token system prompt, after how many turns does the cumulative context first exceed 10,000 tokens?

A. 39 turns
B. 40 turns
C. 38 turns
D. 10 turns

<details><summary>Answer</summary>

**A — 39 turns.**

In a stateless chat API, every call resends the full history, so cumulative context grows linearly with turn count. Finding when this crosses a threshold is a simple linear-inequality problem.

**Formula:** `context after turn n = system prompt + n × tokens per turn`; solve for `context > threshold`

| Turn n | Context = 500 + 250n | Exceeds 10,000? |
|---|---|---|
| 38 | 500 + 9,500 = 10,000 | No (exactly at, not over) |
| 39 | 500 + 9,750 = 10,250 | **Yes** |

**Final answer: at turn 39 the context first exceeds 10,000 tokens.**

</details>

**16.** Using the same 250-tokens/turn growth, and the fact that each turn resends *everything* before it, the total cumulative tokens sent across all calls through turn 10 is `Σ(500+250k)` for `k=1` to `10`. What is this cumulative total?

A. 18,750 cumulative tokens sent
B. 2,500 (just turn 10's context size)
C. 25,000
D. 3,000

<details><summary>Answer</summary>

**A — 18,750 cumulative tokens sent.**

Because a stateless API resends the growing history on every turn, the *cumulative* tokens sent across all turns is a sum of an arithmetic sequence — not just the size of the final turn's context.

**Formula:** `Σ(k=1 to n) [system prompt + k × tokens/turn] = n × system prompt + tokens/turn × Σk`

| Component | Calculation | Value |
|---|---|---|
| System-prompt term | 10 turns × 500 | 5,000 |
| Growth term | 250 × Σk(1..10) = 250 × 55 | 13,750 |
| **Cumulative total** | 5,000 + 13,750 | **18,750** |

**Final answer: 18,750 cumulative tokens sent through turn 10.**

</details>

**17.** Processing 1,000 queries using the full 45,000-token document as context each time costs `1,000×45,000 = 45,000,000` input tokens. Using a relevant 3,200-token excerpt instead costs `1,000×3,200 = 3,200,000` tokens. What is the total token savings, and the reduction factor?

A. ≈41.8 million tokens saved; ≈14.1× reduction
B. ≈3.2 million tokens saved; ≈1× reduction
C. ≈45 million tokens saved; ≈100× reduction
D. ≈14 million tokens saved; ≈3× reduction

<details><summary>Answer</summary>

**A — ≈41.8 million tokens saved; ≈14.1× reduction.**

This quantifies the token-efficiency gain of using a targeted excerpt instead of stuffing the full document into context on every query — the savings compound across a large query volume.

**Formula:** `savings = full-context total − excerpt total`; `reduction factor = full-context total / excerpt total`

| Context strategy | Tokens per query | Tokens for 1,000 queries |
|---|---|---|
| Full 45,000-token document | 45,000 | 45,000,000 |
| 3,200-token excerpt | 3,200 | 3,200,000 |

**Final answer:** Savings `≈41.8 million tokens`; reduction factor `= 45,000,000/3,200,000 ≈ 14.06×`.

</details>

**18.** A conversation using 95,000 of its 128,000-token budget (MCQ 10) is at what utilization percentage, and is it past a common 90% truncation/summarization trigger threshold?

A. ≈74.2% utilized — below the 90% trigger
B. ≈90% — at the trigger
C. ≈95% — over the trigger
D. ≈100% — full

<details><summary>Answer</summary>

**A — ≈74.2% utilized, below the 90% trigger.**

Context-window utilization expresses consumed tokens as a share of the total budget; many systems auto-trigger summarization or truncation once utilization crosses a safety threshold (commonly ~90%) to avoid hitting the hard limit mid-response.

**Formula:** `utilization % = tokens consumed / context window size`

| Step | Value |
|---|---|
| Tokens consumed | 95,000 |
| Context window | 128,000 |
| Utilization = 95,000 / 128,000 | ≈74.2% |
| 90% trigger threshold | not reached |

**Final answer: ≈74.2% utilized — below the 90% truncation/summarization trigger.**

</details>

---

## Module 5: Research, Grounding, and RAG

**19.** A 500-page document collection averages 600 words/page (300,000 total words), chunked into RAG passages of 250 words each. How many chunks result?

A. 1,200 chunks
B. 500 chunks
C. 300 chunks
D. 2,400 chunks

<details><summary>Answer</summary>

**A — 1,200 chunks.**

RAG chunking splits a document collection into fixed-size passages that get embedded and indexed individually, so the chunk count depends on total word count divided by chunk size.

**Formula:** `number of chunks = total words / words per chunk`

| Step | Value |
|---|---|
| Pages | 500 |
| Words/page | 600 |
| Total words (500×600) | 300,000 |
| Chunk size | 250 words |
| Chunks = 300,000 / 250 | **1,200** |

**Final answer: 1,200 chunks.**

</details>

**20.** A RAG system retrieves the top-k=5 most relevant chunks out of the 1,200 total chunks (MCQ 19) per query. What percentage of the total knowledge base does a single query's retrieval represent?

A. ≈0.42%
B. ≈4.2%
C. ≈5%
D. ≈42%

<details><summary>Answer</summary>

**A — ≈0.42%.**

Top-k retrieval pulls only a small, most-relevant slice of the full knowledge base per query — this ratio illustrates how selective RAG retrieval is compared to the total indexed content.

**Formula:** `retrieval share % = k (chunks retrieved) / total chunks in index`

| Step | Value |
|---|---|
| Retrieved chunks (k) | 5 |
| Total chunks | 1,200 |
| Share = 5 / 1,200 | **≈0.417% ≈ 0.42%** |

**Final answer: ≈0.42% of the knowledge base is retrieved per query.**

</details>

**21.** 5 retrieved chunks of 250 words each (MCQs 19–20), using the rough "1 word ≈ 1.3 tokens" ratio, how many tokens does the retrieved context consume?

A. 1,625 tokens
B. 1,250 tokens
C. 962 tokens
D. 3,250 tokens

<details><summary>Answer</summary>

**A — 1,625 tokens.**

Retrieved-context token cost determines how much of the model's input budget RAG results consume; word counts must be converted to tokens using a language-specific ratio (≈1.3 tokens/word for English).

**Formula:** `tokens = (chunks × words per chunk) × tokens per word`

| Step | Calculation | Result |
|---|---|---|
| Total words retrieved | 5 × 250 | 1,250 words |
| Convert to tokens | 1,250 × 1.3 | **1,625 tokens** |

**Final answer: 1,625 tokens.**

</details>

**22.** A research response cites 8 distinct sources for its claims; manual fact-checking confirms 6 of the 8 citations accurately support the claim they're attached to. What is the citation accuracy rate?

A. 75%
B. 25%
C. 6%
D. 8%

<details><summary>Answer</summary>

**A — 75%.**

Citation accuracy measures how reliably a grounded/RAG response's cited sources actually support the claims attached to them — a core trust metric distinct from overall answer correctness.

**Formula:** `citation accuracy = accurately-supporting citations / total citations`

| Step | Value |
|---|---|
| Accurate citations | 6 |
| Total citations | 8 |
| Accuracy = 6 / 8 | **75%** |

**Final answer: 75% citation accuracy.**

</details>

**23.** A RAG query pulls in 5 source documents; 3 agree on one answer, 2 disagree. Using a simple majority-vote heuristic, which answer is selected, and what's the agreement percentage?

A. The majority (3-source) answer is selected; 60% agreement
B. The minority answer is selected; 40% agreement
C. No decision — it's a tie
D. All 5 are averaged together

<details><summary>Answer</summary>

**A — The majority (3-source) answer is selected; 60% agreement.**

Majority voting is a simple ensembling heuristic for resolving disagreement across multiple retrieved sources: whichever answer the most sources support is taken as the consensus.

**Formula:** `agreement % = sources supporting majority answer / total sources`

| Group | Sources | Share |
|---|---|---|
| Majority answer | 3 | 3/5 = 60% |
| Minority answer | 2 | 2/5 = 40% |

**Final answer:** The 3-source (majority) answer is selected, with 60% agreement.

</details>

**24.** Processing 10,000 queries using RAG's 1,625-token retrieved context (MCQ 21) per query costs `10,000×1,625 = 16,250,000` tokens. Using the full 300,000-word collection (≈390,000 tokens at the 1.3 ratio) as context for every query instead costs `10,000×390,000 = 3,900,000,000` tokens. What is the reduction factor from using RAG instead of full-context stuffing?

A. ≈240× fewer tokens using RAG
B. ≈24× fewer
C. ≈2,400× fewer
D. ≈10× fewer

<details><summary>Answer</summary>

**A — ≈240× fewer tokens using RAG.**

This compares RAG's selective retrieval against naively stuffing the entire document collection into every query's context — showing the massive token-efficiency advantage RAG provides at scale.

**Formula:** `reduction factor = full-context total tokens / RAG total tokens`

| Strategy | Tokens per query | Tokens for 10,000 queries |
|---|---|---|
| RAG (1,625-token retrieved context) | 1,625 | 16,250,000 |
| Full collection (≈390,000 tokens) | 390,000 | 3,900,000,000 |

**Final answer:** Reduction factor `= 3,900,000,000 / 16,250,000 = 240×` fewer tokens with RAG.

</details>

**25.** A RAG pipeline takes 200 ms for retrieval (vector search) plus 1,800 ms for generation (the LLM call). What percentage of total pipeline latency is spent on retrieval alone?

A. 10%
B. 90%
C. 20%
D. 1%

<details><summary>Answer</summary>

**A — 10%.**

A RAG pipeline's total latency is the sum of its retrieval stage (vector search) and generation stage (LLM call); breaking down which stage dominates latency guides where optimization effort should go.

**Formula:** `retrieval share % = retrieval time / (retrieval time + generation time)`

| Stage | Latency |
|---|---|
| Retrieval (vector search) | 200 ms |
| Generation (LLM call) | 1,800 ms |
| **Total** | **2,000 ms** |

**Final answer:** Retrieval share `= 200 / 2,000 = 10%` of total pipeline latency.

</details>

**26.** 1,200 chunks (MCQ 19), each embedded as a 1,536-dimensional vector stored as 32-bit floats (4 bytes/dimension). What is the total storage for the embedding index?

A. ≈7.4 MB
B. ≈1.2 MB
C. ≈6.1 KB
D. ≈73 MB

<details><summary>Answer</summary>

**A — ≈7.4 MB.**

Vector-embedding storage cost depends on embedding dimensionality and the numeric precision used per dimension; multiplying by the number of indexed chunks gives the total index size — an important capacity-planning number for RAG systems.

**Formula:** `index size = (chunks) × (dimensions × bytes per dimension)`

| Step | Calculation | Result |
|---|---|---|
| Bytes per vector | 1,536 dims × 4 bytes | 6,144 bytes |
| Total bytes | 1,200 chunks × 6,144 | 7,372,800 bytes |
| Convert to MB | 7,372,800 / 1,048,576 | **≈7.4 MB** |

**Final answer: ≈7.4 MB total embedding-index storage.**

</details>

---

## Module 6: Coding, Tool Use, and Agents

**27.** A coding agent completes a task via 4 steps: read `syllabus.txt` (1 tool call), identify missing MCQs (1 reasoning step, no external call), update `mcq.md` (1 tool call), check for duplicates (1 tool call). How many total *tool calls* (excluding pure reasoning) does this workflow make?

A. 3 tool calls
B. 4
C. 1
D. 2

<details><summary>Answer</summary>

**A — 3 tool calls.**

In agentic workflows, a distinction is drawn between *tool calls* (external actions like file reads/writes) and pure *reasoning steps* (internal model deliberation with no external side effect) — only the former count toward tool-call budgets/metrics.

**Formula:** `tool calls = count of steps that invoke an external action`

| Step | Type | Counts as tool call? |
|---|---|---|
| Read `syllabus.txt` | Tool call | Yes |
| Identify missing MCQs | Reasoning only | No |
| Update `mcq.md` | Tool call | Yes |
| Check for duplicates | Tool call | Yes |

**Final answer: 3 tool calls** (reasoning steps are excluded).

</details>

**28.** An agent makes 20 tool calls in a session; 15% fail and need exactly 1 retry each (succeeding the second time). How many total tool-call invocations occur (originals + retries)?

A. 23
B. 20
C. 3
D. 35

<details><summary>Answer</summary>

**A — 23 total invocations.**

Tool-call failure/retry rates in agent sessions add overhead invocations beyond the originally planned calls; total invocations = original calls plus the retries triggered by failures.

**Formula:** `total invocations = original calls + (original calls × failure rate)`

| Step | Calculation | Result |
|---|---|---|
| Original tool calls | — | 20 |
| Failed calls needing retry | 20 × 0.15 | 3 |
| **Total invocations** | 20 + 3 | **23** |

**Final answer: 23 total tool-call invocations.**

</details>

**29.** A workflow requires human approval for consequential actions. 3 of 10 total actions are consequential, and each approval adds an average 90-second human-review wait. What is the total additional latency from approval gates across the whole workflow?

A. 4.5 min extra
B. 10 min
C. 90 sec
D. 1.5 min

<details><summary>Answer</summary>

**A — 4.5 min extra.**

Human-in-the-loop approval gates add latency to agentic workflows for consequential actions; total added latency is the number of gated actions times the average human-review wait per gate.

**Formula:** `extra latency = consequential actions × review wait per approval`

| Step | Value |
|---|---|
| Consequential actions | 3 (of 10) |
| Review wait each | 90 sec |
| Extra latency = 3 × 90 | 270 sec |
| Convert to minutes | 270 / 60 |

**Final answer:** `270 sec = 4.5 min` extra latency from approval gates.

</details>

**30.** A 5-step tool workflow resends all prior steps' tool results as context for each new step. Each step's own new output adds 400 tokens for the next step, and the initial prompt is 600 tokens. What is the input token count for the 5th (final) step?

A. 2,200 tokens
B. 3,000 tokens
C. 2,600 tokens
D. 1,600 tokens

<details><summary>Answer</summary>

**A — 2,200 tokens.**

In multi-step tool-use workflows that resend all prior results as context, the input size for step *n* grows with the accumulated outputs of every prior step — similar to the stateless chat-history growth pattern.

**Formula:** `input at step n = initial prompt + (n − 1) × tokens added per prior step`

| Step reached | Prior steps' outputs accumulated | Input tokens |
|---|---|---|
| 1 | 0 | 600 |
| 5 | 4 × 400 = 1,600 | 600 + 1,600 = 2,200 |

**Final answer: 2,200 input tokens for step 5.**

</details>

---

## Module 7: Prompt Testing and Improvement

**31.** Prompt A scores correct on 42 of 50 test problems (84%). Prompt B scores correct on 46 of 50 (92%). What is the improvement from A to B, in percentage points?

A. 8 pp
B. 4.76%
C. 46%
D. 92%

<details><summary>Answer</summary>

**A — 8 pp.**

Prompt-version comparison (A/B testing) measures how a prompt change affects accuracy; the improvement is expressed in *percentage points* (a direct subtraction of percentages), which is distinct from a *relative/percentage* change.

**Formula:** `improvement (pp) = accuracy B% − accuracy A%`

| Prompt | Correct | Total | Accuracy |
|---|---|---|---|
| A | 42 | 50 | 84% |
| B | 46 | 50 | 92% |

**Final answer:** `92% − 84% = 8 percentage points` improvement.

</details>

**32.** Prompt A's error rate is 16% (8 wrong of 50). Prompt B's error rate is 8% (4 wrong of 50). What is the *relative* error reduction from A to B?

A. 50% relative reduction
B. 8%
C. 16%
D. 100%

<details><summary>Answer</summary>

**A — 50% relative reduction.**

Relative error reduction compares the *proportional* drop in errors rather than the absolute percentage-point change — it can make the same improvement look far more dramatic, which is why it's reported alongside (not instead of) absolute pp changes.

**Formula:** `relative reduction % = (error rate A − error rate B) / error rate A`

| Prompt | Error rate |
|---|---|
| A | 16% |
| B | 8% |

**Final answer:** `(16 − 8) / 16 = 50%` — the error rate is halved, even though the absolute improvement was just 8 percentage points (MCQ 31).

</details>

**33.** Prompt A averages 350 tokens/call; Prompt B (more context/examples) averages 520 tokens/call. For a 5,000-call workload, what is the additional token cost of using Prompt B over Prompt A?

A. 850,000 extra tokens
B. 170,000
C. 2,600,000
D. 1,750,000

<details><summary>Answer</summary>

**A — 850,000 extra tokens.**

Richer prompts (more context/examples) often raise accuracy but also raise per-call token usage; the extra cost of switching prompt versions scales with workload volume, so it must be weighed against the accuracy gain.

**Formula:** `extra tokens = (tokens/call B − tokens/call A) × number of calls`

| Prompt | Tokens/call |
|---|---|
| A | 350 |
| B | 520 |

**Final answer:** Extra per call `= 520 − 350 = 170`; total extra `= 5,000 × 170 = 850,000 tokens`.

</details>

**34.** Prompt A gets 84% of 5,000 calls correct (4,200 correct) using 350 tokens/call (1,750,000 total tokens). Prompt B gets 92% correct (4,600 correct) using 520 tokens/call (2,600,000 total tokens). What is the token cost *per correct answer* for each?

A. A ≈416.7 tokens/correct; B ≈565.2 — A is cheaper per correct answer despite its lower raw accuracy
B. A = 350; B = 520 (same as per-call cost)
C. Both are equal
D. B is always cheaper per correct answer

<details><summary>Answer</summary>

**A — A ≈416.7 tokens/correct; B ≈565.2 tokens/correct.**

"Tokens per correct answer" is a cost-adjusted accuracy metric: it combines raw token cost and correctness rate into one number, so a prompt with higher accuracy isn't automatically the more cost-efficient choice.

**Formula:** `tokens per correct = total tokens used / number of correct answers`

| Prompt | Total tokens | Correct answers | Tokens/correct |
|---|---|---|---|
| A | 1,750,000 | 4,200 (84%) | 1,750,000/4,200 ≈ 416.7 |
| B | 2,600,000 | 4,600 (92%) | 2,600,000/4,600 ≈ 565.2 |

**Final answer:** A ≈416.7, B ≈565.2 — despite B's higher raw accuracy, A is cheaper per correct output.

</details>

**35.** A common informal heuristic calls for at least 30 test cases per prompt version for a reasonably reliable comparison (not a formal statistical power calculation). The team tested 50 cases per version (MCQs 31–34's 50-problem set). Does this meet the minimum guideline?

A. Yes — 50 ≥ 30, meets the informal minimum
B. No — 50 < 30
C. Exactly at the minimum
D. Cannot be determined

<details><summary>Answer</summary>

**A — Yes, 50 ≥ 30, meets the informal minimum.**

Test-set size matters for trusting a prompt-comparison result: too few test cases make accuracy differences noisy and unreliable. An informal rule of thumb (≥30 cases) is a sanity floor, though it's no substitute for a rigorous statistical significance test.

**Formula:** `meets guideline if test cases per version ≥ 30`

| Step | Value |
|---|---|
| Test cases used | 50 |
| Informal minimum | 30 |
| 50 ≥ 30? | Yes |

**Final answer: Yes — 50 ≥ 30 satisfies the informal minimum** (though still not a formal significance test).

</details>

**36.** Prompt A averages 1.2 s response time; Prompt B (longer, more detailed) averages 2.1 s. For a user workflow making 8 sequential calls per session, what is the total session latency difference between using A throughout versus B throughout?

A. 7.2 sec extra for B
B. 0.9 sec
C. 16.8 sec
D. 9.6 sec

<details><summary>Answer</summary>

**A — 7.2 sec extra for B.**

Response-time differences between prompt versions compound across a multi-call session — a seemingly small per-call latency gap becomes a noticeable total delay once it's multiplied across sequential calls in a real user workflow.

**Formula:** `total latency difference = (latency B − latency A) × number of sequential calls`

| Prompt | Latency/call |
|---|---|
| A | 1.2 sec |
| B | 2.1 sec |

**Final answer:** Per-call difference `= 2.1 − 1.2 = 0.9 sec`; across 8 calls `= 8 × 0.9 = 7.2 sec extra for B`.

</details>

**37.** A team scores each prompt version on a composite metric: `accuracy% − (tokens/100)`. Prompt A: `84 − 3.5 = 80.5`. Prompt B: `92 − 5.2 = 86.8`. Which prompt scores higher on this composite metric, and does the extra token cost get justified under this weighting?

A. Prompt B scores higher (86.8 vs. 80.5) — the accuracy gain justifies the token cost under this particular weighting
B. Prompt A scores higher
C. They are tied
D. The metric cannot be scored

<details><summary>Answer</summary>

**A — Prompt B scores higher (86.8 vs. 80.5).**

Composite scoring metrics combine multiple competing factors (here, accuracy and token cost) into a single number using a weighting formula — useful for ranking prompt versions, but the ranking is only as meaningful as the chosen weights.

**Formula:** `composite score = accuracy% − (tokens/100)`

| Prompt | Accuracy% | Tokens/call | Token penalty (tokens/100) | Composite score |
|---|---|---|---|---|
| A | 84 | 350 | 3.5 | 84 − 3.5 = 80.5 |
| B | 92 | 520 | 5.2 | 92 − 5.2 = 86.8 |

**Final answer:** B scores higher (86.8 > 80.5) under this weighting — but the result is weighting-dependent; a heavier token-cost penalty could flip the comparison in A's favor.

</details>
