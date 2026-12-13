# Agentic AI — MCQ Quiz (Numerical)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.
>
> **A note on scope:** Agentic AI is not a classical university exam subject (unlike Data Structures or DBMS), so there are no UGC NET/GATE past-paper numericals to draw on. Every question below is an **original**, exam-style numerical problem built around realistic quantities from agent systems — token budgets, API/tool costs, latency, retrieval math, retry/backoff timing, and message counts — modeled on the kind of quantitative reasoning a technical interview on agentic systems would actually ask. Three syllabus modules (8, 12, 13) are mostly product/ecosystem knowledge or qualitative/ethical discussion with no meaningful numerical angle; they get little or no numerical coverage here, and that gap is flagged explicitly rather than padded with filler arithmetic.

---

## Module 1: Foundations of AI Agents

**1.** Loop cost budget. An agent's perceive-reason-act loop is capped at a maximum of 6 iterations. Each iteration consumes one LLM call costing $0.015 plus a fixed $0.005 tool-execution overhead. If the agent exhausts the full iteration budget, what is the total cost of the run?

A. $0.09
B. $0.12
C. $0.15
D. $0.18

<details>
<summary>Answer</summary>

**B — $0.12.** Cost per iteration `= $0.015 + $0.005 = $0.02`. Over 6 iterations: `6 × $0.02 = $0.12`.

</details>

**2.** Reactive vs. deliberative throughput. A reactive agent responds to each of 50 incoming events independently (no batching), averaging 200 ms per response. A deliberative agent instead batches events in groups of 10, spending 1.5 s to plan per batch plus 150 ms per event to execute the plan. For all 50 events, which agent finishes faster, and by how much?

A. Reactive finishes faster, by 5 s
B. Deliberative finishes faster, by 5 s
C. They finish in exactly the same time
D. Reactive finishes faster, by 2.5 s

<details>
<summary>Answer</summary>

**A — Reactive finishes faster, by 5 s.**

| Agent | Computation | Total time |
|---|---|---|
| Reactive | `50 × 0.2 s` | 10 s |
| Deliberative | `(50/10) × 1.5 s` planning `+ 50 × 0.15 s` execution `= 7.5 s + 7.5 s` | 15 s |

Difference: `15 − 10 = 5 s`, in the reactive agent's favor. (Batched planning isn't free — here its fixed per-batch planning overhead outweighs the simplicity it saves, a realistic reminder that "more deliberation" isn't automatically faster.)

</details>

---

## Module 2: LLMs as the Reasoning Engine

**3.** Few-shot token budget. A few-shot prompt uses a 50-token instruction, 4 examples of 30 tokens each, and a 20-token query. What is the total input token count sent to the model?

A. 170
B. 190
C. 210
D. 240

<details>
<summary>Answer</summary>

**B — 190.** `50 (instruction) + 4 × 30 (examples) + 20 (query) = 50 + 120 + 20 = 190`.

</details>

**4.** Chain-of-thought cost overhead. A direct-answer response uses 300 output tokens. The same task solved with chain-of-thought (CoT) reasoning produces 1,200 output tokens in total (reasoning plus final answer) — 4× the direct response. If output tokens cost $0.000015 each, how much more expensive is the CoT response than the direct one, for a single query?

A. $0.0045
B. $0.0090
C. $0.0135
D. $0.0180

<details>
<summary>Answer</summary>

**C — $0.0135.**

| Response | Tokens | Cost |
|---|---|---|
| Direct | 300 | `300 × 0.000015 = $0.0045` |
| CoT | 1,200 | `1200 × 0.000015 = $0.0180` |
| **Difference** | | `$0.0180 − $0.0045 = $0.0135` |

This is the standard trade-off CoT/reasoning prompting makes: better accuracy on harder tasks, paid for in extra output tokens (and therefore extra cost and latency).

</details>

**5.** Self-reflection loop cost. An agent uses a self-reflection loop: it generates an answer, critiques it, and regenerates once more only if the critique flags an issue. Across a batch of 40 queries, 25% require exactly one regeneration and the rest need none. If each generation (initial or regenerated) costs $0.01, what is the total generation cost for the batch?

A. $0.40
B. $0.50
C. $0.60
D. $1.00

<details>
<summary>Answer</summary>

**B — $0.50.**

| Group | Count | Generations each | Total generations |
|---|---|---|---|
| Needs 1 regeneration (25% of 40) | 10 | 2 (initial + regenerated) | 20 |
| Needs no regeneration (75% of 40) | 30 | 1 | 30 |
| **Total** | 40 | | **50** |

Cost `= 50 × $0.01 = $0.50`.

</details>

**6.** ReAct trace length. Using the ReAct (Thought → Action → Observation) pattern, an agent runs 3 full cycles before producing a final answer. Only "Thought" and "Action" are LLM-generated steps (the "Observation" comes from the tool, not the model). How many LLM generations occur across the 3 cycles, and how many total trace entries appear (including the 3 Observations and the final answer)?

A. (6, 9)
B. (6, 10)
C. (9, 10)
D. (3, 10)

<details>
<summary>Answer</summary>

**B — (6, 10).** Each cycle contributes 2 LLM-generated steps (Thought, Action): `3 × 2 = 6` LLM generations. Each cycle also contributes 1 Observation, so the full trace has `3 cycles × 3 entries (Thought + Action + Observation) = 9` entries, plus the final answer `= 10` total trace entries.

</details>

---

## Module 3: Tool Use and Function Calling

**7.** Retry-until-fallback count. A tool router retries a failed tool call up to 3 times before falling back to asking the user. Across 60 tool calls: 50 succeed on the first attempt, 7 succeed on the second attempt, and 3 exhaust all 3 attempts and fall back. How many total tool-invocation attempts were made across this batch?

A. 60
B. 70
C. 73
D. 75

<details>
<summary>Answer</summary>

**C — 73.**

| Outcome | Calls | Attempts each | Total attempts |
|---|---|---|---|
| Succeed on attempt 1 | 50 | 1 | 50 |
| Succeed on attempt 2 | 7 | 2 | 14 |
| Fail all 3, fall back | 3 | 3 | 9 |
| **Total** | 60 | | **73** |

</details>

**8.** Schema-validation retries. A structured tool call must match a 5-field schema. In a sample of 200 calls, 12% fail validation on the first attempt (missing a field) and every failed call is retried exactly once, successfully. What is the total number of tool-call attempts (including retries) across all 200 calls?

A. 200
B. 212
C. 224
D. 236

<details>
<summary>Answer</summary>

**C — 224.** Failing calls: `12% × 200 = 24`, each needing 2 attempts (fail + successful retry) `= 48` attempts. Succeeding calls: `200 − 24 = 176`, each needing 1 attempt. Total: `176 + 48 = 224`.

</details>

**9.** Sequential tool-chain latency. Each tool call carries a fixed 150 ms network round-trip plus its own execution time. An agent chains 4 tool calls sequentially with execution times 300 ms, 450 ms, 200 ms, and 600 ms. What is the total wall-clock time for the chain (no parallelism)?

A. 1.55 s
B. 1.70 s
C. 2.15 s
D. 2.60 s

<details>
<summary>Answer</summary>

**C — 2.15 s.** Fixed overhead: `4 × 150 ms = 600 ms`. Execution time: `300 + 450 + 200 + 600 = 1,550 ms`. Total: `600 + 1,550 = 2,150 ms = 2.15 s`.

</details>

---

## Module 4: Memory in Agentic Systems

**10.** Context window budgeting. A model has a 32,000-token context window. The system prompt uses 500 tokens and retrieved memory uses 2,000 tokens. Each conversation turn (user + assistant combined) averages 350 tokens. How many **full** conversation turns fit in the remaining budget?

A. 82
B. 84
C. 86
D. 90

<details>
<summary>Answer</summary>

**B — 84.** Remaining budget `= 32,000 − 500 − 2,000 = 29,500` tokens. Full turns `= ⌊29,500 / 350⌋ = ⌊84.28...⌋ = 84` (the leftover ~100 tokens aren't enough for one more full turn).

</details>

**11.** Brute-force vector search. A vector database holds 10,000 stored embeddings (dimension 768). A query retrieves the top-5 most similar chunks by cosine similarity, using a brute-force linear scan with no index. How many similarity comparisons (query vs. one stored vector each) are performed per query?

A. 5
B. 768
C. 5,000
D. 10,000

<details>
<summary>Answer</summary>

**D — 10,000.** A brute-force (unindexed) scan must compare the query against **every** stored vector once to find the true top-5 — the dimensionality (768) affects the cost of each individual comparison, not how many comparisons are made, and the "top-5" is just how many results are returned after all 10,000 comparisons are ranked. This O(n) scan cost is exactly why approximate nearest-neighbor indexes (HNSW, IVF, etc.) exist for large-scale vector search.

</details>

**12.** Memory compression ratio. A 12,000-token conversation history is summarized down to 800 tokens by a context-compression step. What is the compression ratio (original : compressed)?

A. 10 : 1
B. 12 : 1
C. 15 : 1
D. 20 : 1

<details>
<summary>Answer</summary>

**C — 15 : 1.** `12,000 / 800 = 15`.

</details>

---

## Module 5: Planning and Task Decomposition

**13.** Tree-of-Thoughts node count. A Tree-of-Thoughts search explores a branching factor of 3 at each of 3 levels deep (the root itself isn't counted as a level). How many leaf nodes exist at the deepest level?

A. 9
B. 18
C. 27
D. 81

<details>
<summary>Answer</summary>

**C — 27.** With branching factor `b = 3` and depth `d = 3`: leaves at the deepest level `= b^d = 3³ = 27` (level 1 has 3 nodes, level 2 has 9, level 3 has 27).

</details>

**14.** Plan-and-execute cost. A planner decomposes a task into 5 sub-goals (1 initial LLM planning call to produce them). Each sub-goal needs, on average, 1 LLM call ($0.02) plus 2 tool calls ($0.005 each). What is the total cost to execute the full plan, including the initial planning call?

A. $0.15
B. $0.17
C. $0.19
D. $0.25

<details>
<summary>Answer</summary>

**B — $0.17.** Per sub-goal: `$0.02 + 2 × $0.005 = $0.03`. For 5 sub-goals: `5 × $0.03 = $0.15`. Plus the initial planning call: `$0.15 + $0.02 = $0.17`.

</details>

---

## Module 6: Retrieval-Augmented Generation (RAG) for Agents

**15.** Chunking with overlap. A 50,000-character document is split into chunks of 1,000 characters each, with a 200-character overlap between consecutive chunks. How many chunks are produced?

A. 50
B. 56
C. 63
D. 70

<details>
<summary>Answer</summary>

**C — 63.**

**Formula:** with chunk size `C` and overlap `o`, each new chunk advances the window by a step of `C − o`. Number of chunks `= ⌈(L − C) / (C − o)⌉ + 1`.

| Term | Value |
|---|---|
| Step size | `1000 − 200 = 800` |
| `(L − C)` | `50,000 − 1,000 = 49,000` |
| `(L − C) / step` | `49,000 / 800 = 61.25` |
| `⌈61.25⌉ + 1` | `62 + 1 = 63` |

</details>

**16.** Retrieval precision and recall. A RAG system retrieves the top 10 chunks for a query. Of these, 6 are actually relevant, and the corpus contains 8 relevant chunks in total. What are this retrieval's precision and recall, respectively?

A. 60%, 75%
B. 75%, 60%
C. 60%, 60%
D. 80%, 75%

<details>
<summary>Answer</summary>

**A — 60%, 75%.** Precision `= relevant retrieved / total retrieved = 6/10 = 60%`. Recall `= relevant retrieved / total relevant in corpus = 6/8 = 75%`.

</details>

**17.** Hybrid search score fusion. A hybrid search combines a normalized BM25 keyword score and a cosine-similarity vector score (both 0–1) as `final = 0.4 × keyword + 0.6 × vector`. For a chunk with keyword score 0.5 and vector score 0.8, what is its final hybrid score?

A. 0.56
B. 0.62
C. 0.68
D. 0.74

<details>
<summary>Answer</summary>

**C — 0.68.** `0.4 × 0.5 = 0.20`; `0.6 × 0.8 = 0.48`; `0.20 + 0.48 = 0.68`.

</details>

---

## Module 7: Multi-Agent Systems

**18.** Orchestrator message count. An orchestrator coordinates 4 worker agents. For each of 3 tasks, it sends exactly 1 instruction message to the assigned worker and receives exactly 1 result message back. How many total messages are exchanged across all 3 tasks?

A. 3
B. 4
C. 6
D. 8

<details>
<summary>Answer</summary>

**C — 6.** Each task exchanges 2 messages (1 out, 1 back): `3 tasks × 2 = 6`.

</details>

**19.** Fully-connected mesh channels. In a mesh of 5 agents where every agent can message every other agent directly (no orchestrator), how many unique communication channels (unordered pairs) exist?

A. 5
B. 10
C. 15
D. 20

<details>
<summary>Answer</summary>

**B — 10.** Number of unordered pairs `= C(5,2) = 5×4/2 = 10`. This `O(n²)` growth in channels is exactly why large multi-agent systems favor an **orchestrator** (Module 7's "manager pattern") over a full mesh — an orchestrator keeps communication at `O(n)` channels instead.

</details>

**20.** Role-based pipeline call count. A planner → coder → reviewer pipeline processes 8 tasks. Each task requires 1 planner call, 2 coder calls (initial code + one revision), and 1 reviewer call. What is the total number of agent calls across all 8 tasks?

A. 24
B. 28
C. 32
D. 40

<details>
<summary>Answer</summary>

**C — 32.** Calls per task: `1 (planner) + 2 (coder) + 1 (reviewer) = 4`. For 8 tasks: `8 × 4 = 32`.

</details>

---

## Module 8: Agent Frameworks and the Ecosystem

> **Coverage note:** this module is almost entirely product/ecosystem knowledge (LangChain vs. LangGraph vs. CrewAI vs. AutoGen, MCP, Claude Agent SDK/Assistants-style platforms) — "which framework does X" and "what does MCP standardize" are conceptual-only questions with no numerical angle, so they're excluded from this file by design. Only one genuinely numerical question fits here.

**21.** Manager-pattern delegation count. A CrewAI-style crew has 1 manager agent and 4 worker agents; workers never communicate directly with each other. The manager makes exactly 1 delegation call per worker per task. For 6 tasks where every worker is used every time, how many manager→worker delegation calls occur in total?

A. 6
B. 10
C. 24
D. 30

<details>
<summary>Answer</summary>

**C — 24.** `4 workers × 6 tasks = 24` delegation calls.

</details>

---

## Module 9: Evaluation and Reliability of Agents

**22.** Task success rate. An agent is evaluated on 250 tasks and succeeds on 215 of them. What is its task success rate?

A. 84.0%
B. 86.0%
C. 88.0%
D. 90.0%

<details>
<summary>Answer</summary>

**B — 86.0%.** `215 / 250 = 0.86 = 86.0%`.

</details>

**23.** Average cost per run. Across 100 runs, the total compute cost for the batch is $1.50. What is the average cost per run, in cents?

A. 0.5¢
B. 1.0¢
C. 1.5¢
D. 2.0¢

<details>
<summary>Answer</summary>

**C — 1.5¢.** `$1.50 / 100 runs = $0.015/run = 1.5 cents/run`.

</details>

**24.** Hallucination rate. A hallucination-detection evaluation flags 18 responses as hallucinated out of 300 total responses. What is the hallucination rate, and how many responses are non-hallucinated?

A. 6%, 282
B. 6%, 288
C. 12%, 264
D. 18%, 282

<details>
<summary>Answer</summary>

**A — 6%, 282.** Rate `= 18/300 = 6%`. Non-hallucinated `= 300 − 18 = 282`.

</details>

---

## Module 10: Agent Orchestration and Workflows

**25.** Exponential backoff total wait. A workflow step retries on failure using exponential backoff starting at 1 second and doubling each time (1 s, 2 s, 4 s, 8 s), up to a maximum of 4 retries. If every retry fails until the 4th one succeeds, what is the total wait time (sum of all backoff delays) before the step completes?

A. 7 s
B. 8 s
C. 15 s
D. 16 s

<details>
<summary>Answer</summary>

**C — 15 s.** Delays before each of the 4 retries: `1 + 2 + 4 + 8 = 15` seconds. (This is the geometric-series identity `2⁰+2¹+2²+2³ = 2⁴−1 = 15` — the same pattern used for the dynamic-array-resize cost question in the Data Structures MCQ file.)

</details>

**26.** Expected workflow execution time. A deterministic workflow has 6 sequential states, each taking a fixed 2 seconds, plus one conditional branch state that adds an extra 3 seconds only 30% of the time (long-run average). What is the expected total execution time for one run?

A. 12.0 s
B. 12.9 s
C. 13.5 s
D. 15.0 s

<details>
<summary>Answer</summary>

**B — 12.9 s.** Baseline: `6 × 2 s = 12 s`. Expected extra from the conditional branch: `0.30 × 3 s = 0.9 s`. Total expected time: `12 + 0.9 = 12.9 s`.

</details>

---

## Module 11: Security and Governance for Agentic AI

**27.** Rate-limit completion time. An autonomous agent is rate-limited to 20 tool calls per minute. A task requires 95 tool calls, executed as fast as the rate limit allows (the limit resets every 60 seconds). What is the minimum whole number of minutes needed to complete all 95 calls?

A. 4
B. 5
C. 6
D. 8

<details>
<summary>Answer</summary>

**B — 5.** `95 / 20 = 4.75` minutes' worth of calls at the limit rate — since only whole minutes of rate-limit windows are available, 4 full minutes cover `4 × 20 = 80` calls, and the remaining `95 − 80 = 15` calls need a 5th (partial) minute. Total: **5 minutes**.

</details>

**28.** Cost-cap guardrail. A guardrail caps an autonomous run at $5.00. Each LLM call costs $0.08 and each tool call costs $0.02. If a run makes an equal number of LLM calls and tool calls, what is the maximum number of each type it can make without exceeding the cap?

A. 40
B. 45
C. 50
D. 55

<details>
<summary>Answer</summary>

**C — 50.** Let `n` = number of each call type (LLM calls and tool calls, in equal amounts). Total cost `= n × $0.08 + n × $0.02 = n × $0.10`. Setting `0.10n ≤ 5.00` gives `n ≤ 50`. At `n = 50`: cost `= 50 × $0.10 = $5.00`, exactly at (not over) the cap.

</details>

---

## Module 12: Applications and Case Studies

> **Coverage note:** most of this module is scenario/case-study knowledge (comparing a coding agent, a support agent, and an RPA-style automation agent) with no calculation involved — only a throughput-style question fits a numerical format.

**29.** Support-agent throughput. A customer-support agent averages 45 seconds per conversation and runs continuously for an 8-hour shift with no idle time. Approximately how many conversations can it handle in one shift?

A. 480
B. 560
C. 640
D. 720

<details>
<summary>Answer</summary>

**C — 640.** Shift length: `8 × 3600 = 28,800` seconds. Conversations: `28,800 / 45 = 640`.

</details>

---

## Module 13: Future Directions and Ethical Considerations

> **Flagged gap:** this module (alignment, controllability, emergent multi-agent behavior, economic/workforce impact, the regulatory landscape) is purely conceptual and forward-looking — there is no meaningful numerical question to ask here that wouldn't be an arbitrary, made-up statistic. No numerical MCQs are included for this module; it is better assessed with discussion/essay-style questions (see `question_answer.md` if one exists for this subject, or treat this module as theory-only in interviews).
