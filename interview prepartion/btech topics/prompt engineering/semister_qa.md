# Prompt Engineering — Semester Theory Question Bank (Answers)

## Module 1 — LLM and Prompt Fundamentals

### Q1 (Short-answer, 2 marks)

Define a large language model (LLM) and state why its responses can vary for the same prompt.

**Answer**

#### 1. Definition

A large language model (LLM) is a neural network, trained on massive amounts of text, that predicts the next token in a sequence given the tokens before it. By repeatedly predicting one token at a time, it can generate full responses — answering questions, writing text, summarizing, coding, and more — simply from an input prompt.

#### 2. Why its response can vary for the same prompt

An LLM does not always pick the single highest-probability next token. At each step, it produces a probability distribution over the entire vocabulary for what the next token could be, and then samples from that distribution rather than always choosing the top prediction. Because of this, running the same prompt more than once can produce different outputs.

| Reason | Explanation |
|--------|-------------|
| Probabilistic sampling | The model outputs a probability distribution over possible next tokens, not one fixed answer. A sampling strategy (e.g., temperature, top-k, top-p) picks from this distribution, so a different token can be chosen each time, even for an identical prompt. |
| Temperature setting | A non-zero temperature increases randomness in this sampling step on purpose, so the model is more likely to pick a less-probable token on one run than another. |
| Compounding effect over the sequence | Once one token differs early in the response, every subsequent token is predicted based on that different context, so the rest of the response can diverge further from a previous run. |
| Non-determinism in the serving system | Even with greedy decoding, some production LLM serving setups (e.g., certain batching or floating-point execution orders on GPUs) can introduce tiny numerical differences that occasionally shift which token is picked. |

#### 3. Final answer (exam-ready summary)

A large language model is a neural network that generates text by predicting the next token in a sequence, one token at a time, based on the tokens before it. Its response can vary for the same prompt because it samples the next token from a probability distribution (controlled by settings such as temperature, top-k, or top-p) rather than always picking the single most likely token — and once an early token differs, every following token is predicted from that different context, causing the full response to diverge.

---

### Q2 (Long-answer, 5 marks)

Explain how a large language model generates its response and discuss why identical prompts can produce different outputs across runs.

**Answer**

#### 1. How an LLM generates its response

An LLM generates a response one token at a time, in an autoregressive loop: each new token is predicted using the prompt plus every token generated so far, and then fed back in as additional context to predict the next one.

| Step | What happens |
|------|---------------|
| 1 | The input prompt is tokenized into a sequence of token IDs and converted to embeddings. |
| 2 | The model processes this sequence through its layers (attention + feed-forward blocks) to produce a probability distribution over the entire vocabulary for the next token. |
| 3 | A decoding/sampling strategy selects one token from this distribution (e.g., greedy = always pick the highest-probability token, or sampling with temperature/top-k/top-p). |
| 4 | The selected token is appended to the sequence, and the process repeats — the model now predicts the next token using the original prompt plus every token generated so far. |
| 5 | Generation stops when an end-of-sequence token is produced or a maximum token/length limit is reached. |

Formula (next-token prediction at each generation step t):

```
P(token_t | prompt, token_1, ..., token_(t-1))
```

The full response is simply the sequence of tokens chosen one at a time by repeating this step until stopping.

#### 2. Why identical prompts can produce different outputs across runs

| Reason | Explanation |
|--------|-------------|
| Sampling, not always picking the top token | At each step the model outputs a probability distribution, not a single fixed answer. Unless decoding is fully greedy/deterministic, a sampling strategy can choose a different, lower-probability token on different runs. |
| Temperature and top-k/top-p settings | These settings control how much randomness is allowed in sampling. A higher temperature spreads the probability mass more evenly, making it more likely that a different token gets picked between runs. |
| Compounding divergence | Once the model picks a different token at any step, that token becomes part of the context for every later step. Later predictions are conditioned on this now-different sequence, so the rest of the response can diverge substantially from a previous run, even though it started from the exact same prompt. |
| Serving-system level non-determinism | Even with greedy decoding, some production serving setups (e.g., GPU batching, parallel floating-point execution order) can introduce tiny numerical differences that occasionally change which token has the (technically) highest probability. |

#### 3. Final answer (exam-ready summary)

A large language model generates its response autoregressively: it repeatedly predicts a probability distribution over the next token given the prompt and all tokens generated so far, selects one token using a decoding strategy, appends it to the sequence, and repeats until a stopping condition is met. Identical prompts can produce different outputs across runs because this token selection is usually sampled from a probability distribution (shaped by settings like temperature, top-k, or top-p) rather than deterministically fixed, and because any single differing token early in generation changes the context for every token that follows, allowing the full response to diverge.

---

### Q3 (Long-answer, 10 marks)

Discuss the common failure modes in prompting — ambiguity, missing information, and unsupported claims — with a suitable example for each, and describe how a well-written prompt can reduce them.

**Answer**

#### 1. Concept

A prompt failure mode is a way in which the wording or structure of a prompt itself causes the model to produce an incorrect, incomplete, or unreliable response — even though the model is working as intended. Recognizing these modes lets a prompt engineer rewrite the prompt to prevent them, rather than blaming the model.

#### 2. The three common failure modes, with examples

| Failure mode | What it means | Example | Why it causes a problem |
|---------------|-----------------|---------|----------------------------|
| Ambiguity | The prompt can reasonably be interpreted in more than one way | "Write about the bank" — "bank" could mean a financial institution or a riverbank; the length, tone, and scope of "write about" are also undefined | The model must guess the intended interpretation, and may guess differently than the user meant |
| Missing information | The prompt omits details the model actually needs to produce a correct or specific answer | "Summarize this document" with no document attached, or "Write a function to sort the list" with no mention of the target programming language | The model either fabricates missing details, asks nothing and guesses, or produces a generic answer that does not fit the real requirement |
| Unsupported claims | The prompt asks for an answer that depends on facts the model is not given and cannot verify, or the model asserts facts without evidence | "What were our company's exact Q3 sales figures?" with no data provided | The model may hallucinate a plausible-sounding but fabricated answer instead of stating that it does not have the information |

#### 3. How a well-written prompt reduces each failure mode

| Failure mode | Prompt technique that reduces it |
|---------------|--------------------------------------|
| Ambiguity | State the intended meaning explicitly, define scope/audience/length, and give an example of the desired output format |
| Missing information | Supply all necessary context/data directly in the prompt (or via retrieval), and explicitly state any constraints (e.g., "in Python," "under 200 words") |
| Unsupported claims | Instruct the model to only use the provided context/sources, to cite evidence, and to explicitly say "not enough information" instead of guessing when data is missing |

#### 4. Final answer (exam-ready summary)

The three common prompt failure modes are ambiguity (the prompt allows more than one reasonable interpretation), missing information (the prompt lacks details the model needs), and unsupported claims (the prompt or the model's answer relies on facts that were never actually supplied or verified). A well-written prompt reduces all three by stating intent, scope, and format explicitly; supplying all necessary context and constraints directly; and instructing the model to rely only on given information, citing it where relevant and admitting uncertainty rather than fabricating an answer.

---

### Q4 (Long-answer, 5 marks)

Explain why a large language model is often described as a "next-token prediction machine," illustrating how this underlies its text-generation process.

**Answer**

#### 1. Concept

At its core, an LLM is trained to do exactly one thing: given a sequence of tokens, predict the probability distribution of the single next token. It is called a "next-token prediction machine" because every capability it appears to have — answering questions, writing essays, generating code, holding a conversation — is actually built entirely out of repeating this one operation over and over.

Formula (the model's core objective at each step t):

```
P(token_t | token_1, token_2, ..., token_(t-1))
```

#### 2. How this underlies the full text-generation process

| Step | What the "next-token machine" does |
|------|----------------------------------------|
| 1 | The prompt is tokenized; the model is given this sequence of tokens as its starting context |
| 2 | The model computes a probability distribution over its entire vocabulary for what the very next token should be |
| 3 | One token is selected from this distribution (greedy or sampled) and appended to the sequence |
| 4 | The model is run again on this new, longer sequence to predict the next token after that |
| 5 | Steps 2–4 repeat, one token at a time, until a stop condition (end-of-sequence token or length limit) is reached |

Illustration: when asked "The capital of France is", the model does not retrieve "Paris" as a fact from a lookup table — it predicts that the token "Paris" has the highest probability of following that sequence, based on patterns learned from training data, and outputs it one token at a time (possibly as sub-word tokens, e.g., "Par" + "is").

#### Example — Completing "The capital of India is"

A GPT-style LLM generates text **one token at a time**. At each step, it uses the text it already has to predict probabilities for the next token. After selecting a token, it adds that token to the sequence and repeats.

| Step | Text available to the model | Some possible next tokens | Token selected |
|------|-------------------------------|---------------------------------|--------------------|
| 1 | "The capital of India is" | New (85%), Delhi (10%), Mumbai (2%) | New |
| 2 | "The capital of India is New" | Delhi (98%), York (1%) | Delhi |
| 3 | "The capital of India is New Delhi" | . (90%), , (8%) | . |

*The probabilities and token splits are illustrative. Only a few candidates are shown at each step.*

The model generated `New`, then `Delhi`, then `.`. Together, they complete the sentence: "The capital of India is New Delhi."

**How the formula applies**

```
P(token_t | token_1, token_2, ..., token_(t-1))
```

At each step, this formula is evaluated with `token_1, ..., token_(t-1)` set to the growing sequence so far ("The capital of India is", then "...is New", then "...is New Delhi"), and the model picks the next token from the resulting probability distribution — exactly the next-token-prediction loop described above.

#### 3. Final answer (exam-ready summary)

A large language model is called a "next-token prediction machine" because its only trained objective is to predict the probability distribution of the next token given the tokens before it. Every text-generation task it performs — answering, summarizing, coding, conversing — is produced by repeatedly applying this single prediction step: predict the next token, append it to the sequence, and predict again, continuing one token at a time until the response is complete.

---

### Q5 (Long-answer, 5 marks)

Explain the three standard prompting roles — system, user, and assistant — and describe the distinct purpose of each in a conversation with an LLM.

**Answer**

#### 1. Concept

Modern LLM APIs structure a conversation as a sequence of messages, each tagged with a role. These roles tell the model who is "speaking" in each message, so it can distinguish standing instructions from the actual back-and-forth conversation.

#### 2. The three roles and their purpose

| Role | Who/what it represents | Purpose |
|------|---------------------------|---------|
| System | Instructions set by the application/developer, not the end user | Defines the model's persona, behavior rules, constraints, and overall task framing before any conversation starts (e.g., "You are a helpful customer support agent. Only answer questions about our product."). It sits "above" the conversation and typically takes priority over user messages. |
| User | The human (or calling application) interacting with the model | Carries the actual request, question, or input for this turn of the conversation (e.g., "How do I reset my password?"). This is the role that changes with every new turn. |
| Assistant | The model's own prior responses | Represents what the model has already said earlier in the conversation. Including past assistant messages in the context lets the model maintain continuity and refer back to what it said before, across a multi-turn conversation. |

#### 3. Worked example (sequence of roles in one exchange)

| Turn | Role | Content |
|------|------|---------|
| 1 | system | "You are a concise technical assistant." |
| 2 | user | "What is a REST API?" |
| 3 | assistant | "A REST API is..." (the model's generated answer) |
| 4 | user | "Give me one real example." |

At turn 4, the model conditions its answer on all prior messages (system + user + assistant + the new user message), which is why it can stay consistent with its defined persona and remember what it already said.

#### 4. More examples across different domains

The same three-role pattern — system sets the standing behavior, user gives the live request, assistant is the model's own reply — applies across very different applications:

**1. B.Tech exam tutor**

| Role | Content |
|------|---------|
| System | You are a B.Tech CSE tutor. For two-mark questions, give one definition and one short example. |
| User | Define LIFO. |
| Assistant | LIFO means Last In, First Out. If you push 10 and then 20 onto a stack, the first pop returns 20. |

**2. Laravel code reviewer**

| Role | Content |
|------|---------|
| System | Review Laravel code for avoidable database queries. Show one concrete fix. |
| User | My loop loads `$listing->organizer` for each listing. How can I reduce the queries? |
| Assistant | Load the relationship before the loop with `Listing::with('organizer')->get()`. Then access `$listing->organizer` from the loaded relationship. |

**3. Refund support assistant**

| Role | Content |
|------|---------|
| System | Use the store's 30-day refund window to answer eligibility questions. |
| User | I bought this 40 days ago. Can I get a refund under the standard policy? |
| Assistant | Your purchase is 10 days past the standard 30-day refund window. |

**4. Hindi translator**

| Role | Content |
|------|---------|
| System | Translate the user's text into natural Hindi. Return only the translation. |
| User | Your booking is confirmed. |
| Assistant | आपकी बुकिंग की पुष्टि हो गई है। |

**5. JSON data extractor**

| Role | Content |
|------|---------|
| System | Extract name and amount from the message. Return valid JSON only. |
| User | Asha paid ₹500. |
| Assistant | `{"name":"Asha","amount":500}` |

**6. Senior software engineer / bug-fix agent**

| Role | Content |
|------|---------|
| System | Act as a senior software engineer working in my existing project. Inspect the relevant code before making changes. Find the root cause, follow the project's conventions, and make the smallest correct fix. Verify the result through the normal user or API flow. If a check is blocked, state the exact blocker and what remains unverified. |
| User | Task: [bug or change in one sentence]. Project/module: [repository, folder, or feature name]. Current behavior: [what happens now, including the exact error]. Expected behavior: [what should happen instead]. How to reproduce: [steps, sample input, or command]. Constraints: [compatibility/scope requirements]. Trace the issue, implement the fix, and run the relevant checks. Finish with the root cause, files changed, and verification results. |
| Assistant | Root cause: The listing endpoint queried the organizer separately for each row. Changes: Added eager loading to the listing query. Verification: The listing endpoint test passed, and the response still includes the organizer for each listing. |

In every case, the system message fixes the task/behavior once (tutoring style, review focus, policy, translation target, extraction format, engineering workflow/standards), the user message supplies the specific input for that turn, and the assistant message is the model's resulting output — the same three-role structure, regardless of domain.

#### 5. Final answer (exam-ready summary)

The system role carries developer-set instructions that define the model's behavior and persona for the whole conversation; the user role carries the actual request or question at each turn; and the assistant role represents the model's own earlier responses, preserved in context so the conversation stays coherent across multiple turns. Together, these three roles let an LLM distinguish standing instructions from the live conversation and from its own past output.

## Module 2 — Prompt Design Patterns

### Q1 (Long-answer, 10 marks)

Compare zero-shot prompting, few-shot prompting, chain-of-thought prompting, and role prompting, and justify which technique is suitable for a given task scenario.

**Answer**

#### 1. Concept

These four are prompting techniques — different ways of structuring a prompt to get better, more reliable output from an LLM without changing the model itself. They are not mutually exclusive; in practice several are often combined in a single prompt.

| Technique | What it means |
|-----------|------------------|
| Zero-shot prompting | Asking the model to perform a task directly, with instructions only and no examples |
| Few-shot prompting | Including a small number of example input-output pairs in the prompt before asking the model to handle the real input |
| Chain-of-thought (CoT) prompting | Instructing the model to reason step by step before giving its final answer (e.g., "think step by step") |
| Role prompting | Assigning the model a specific persona or expertise (e.g., "You are a senior security auditor") to shape the style, depth, or framing of its response |

#### 2. Comparison

| Criterion | Zero-shot | Few-shot | Chain-of-thought | Role prompting |
|-----------|-----------|----------|---------------------|-------------------|
| Example requirement | None | Needs a few curated examples | None (just a reasoning instruction) | None (just a persona instruction) |
| Primary benefit | Fast, simple, lowest prompt length/cost | Teaches a specific output format or decision rule the model might not default to | Improves accuracy on multi-step reasoning/math/logic tasks | Shapes tone, vocabulary, and depth of expertise in the response |
| Token/cost overhead | Lowest | Higher (examples add tokens) | Moderate (longer reasoning output) | Low (just a short persona instruction) |
| Reliability on complex tasks | Lower — model may skip steps or guess | Higher for format-consistency, but not for reasoning depth | Higher — explicit reasoning reduces skipped steps/errors | Does not directly improve reasoning; improves framing/style |
| Best suited for | Simple, well-known tasks the model already handles well | Tasks needing a specific, non-obvious output format or decision rule | Tasks needing multi-step reasoning, arithmetic, or logical deduction | Tasks where tone, perspective, or domain framing matters |

#### 3. Justifying the suitable technique for a given scenario

| Scenario | Suitable technique | Why |
|----------|------------------------|-----|
| "Translate this sentence to French." | Zero-shot | Simple, well-defined task the model already handles reliably without examples |
| "Classify this support ticket as Billing/Technical/General, following our exact label format." | Few-shot | A few labeled examples teach the model the exact categories and output format expected, which plain instructions might not pin down |
| "A train leaves at 3 pm travelling at 60 km/h... what time does it arrive?" | Chain-of-thought | A multi-step arithmetic/logic problem benefits from the model reasoning through intermediate steps instead of jumping to an answer |
| "Review this code for security issues." | Role prompting (often combined with CoT) | Assigning a "senior security auditor" persona shapes the depth, vocabulary, and focus of the review; combining it with step-by-step reasoning can further improve thoroughness |

Note: these techniques are frequently combined — e.g., a role-prompted, few-shot, chain-of-thought prompt for a complex classification-with-justification task.

#### 4. More examples: Chain-of-Thought and Role prompting

**Chain-of-Thought prompting examples**

| # | Scenario | Example prompt |
|---|----------|--------------------|
| 1 | Stack operations | "An empty stack of capacity 3 attempts four pushes and then five pops. Show the stack size after each operation and count the overflows and underflows." |
| 2 | Insertion sort | "Sort [5, 2, 4, 1] using insertion sort. Show the key, shifts, and key comparisons for each pass, then sum the totals." |
| 3 | CPU scheduling | "Three processes arrive at time 0 with burst times of 5, 3, and 1 ms, in that order. Use FCFS. Draw the schedule, calculate each waiting time, and find the average." |
| 4 | Fibonacci recursion | "For fib(4) using naive recursion, draw the call tree. Count the nodes level by level and calculate the value returned." |
| 5 | Subnetting | "How many usable host addresses are in an IPv4 /26 subnet? Find the number of host bits, calculate the total addresses, and account for the network and broadcast addresses." |

Each of these asks the model to work through intermediate steps (stack state, sort passes, schedule timeline, call-tree levels, address-bit math) before arriving at the final number — this is what makes them chain-of-thought prompts rather than plain direct-answer requests.

**Role prompting examples**

| # | Persona | Example prompt |
|---|---------|--------------------|
| 1 | B.Tech professor | "Act as a Computer Science professor. Explain why binary search takes O(log n) using a sorted array of eight elements." |
| 2 | Technical interviewer | "Act as a CSE interviewer. Ask me one question about AVL rotations. Wait for my answer before giving feedback." |
| 3 | Laravel code reviewer | "Act as a senior Laravel developer reviewing my controller. Identify repeated database queries and suggest a focused fix." |
| 4 | Exam evaluator | "Act as a university examiner. Grade my five-mark answer on deadlock and show how the marks were awarded." |
| 5 | Technical writer | "Act as a documentation writer. Turn these setup notes into a GitHub README for a developer running the project for the first time." |

Each of these assigns the model a specific persona (professor, interviewer, reviewer, examiner, writer), which shapes the tone, depth, and focus of its response — the defining feature of role prompting, as distinct from just stating the task directly.

#### 5. Final answer (exam-ready summary)

Zero-shot prompting gives instructions with no examples and suits simple, well-known tasks; few-shot prompting adds example input-output pairs and suits tasks needing a specific, non-obvious output format or decision rule; chain-of-thought prompting instructs the model to reason step by step and suits multi-step reasoning, arithmetic, or logic tasks; and role prompting assigns a persona and suits tasks where tone, perspective, or domain expertise should shape the response. The suitable technique depends on the task's nature — reasoning complexity favors chain-of-thought, format/consistency needs favor few-shot, tone/framing needs favor role prompting, and simple tasks are handled well by zero-shot alone — and in practice these techniques are often combined rather than used in isolation.

---

### Q2 (Long-answer, 5 marks)

Explain the concept of a context window and describe the consequences of exceeding it during a long conversation.

**Answer**

#### 1. Concept

The context window is the maximum number of tokens an LLM can process at one time — covering the system prompt, all prior conversation turns (user and assistant messages), any retrieved/attached content, and the tokens the model is still allowed to generate as output. It is a fixed limit set by the model's architecture (related to how it was trained and the compute/memory cost of attention over long sequences), not something a prompt can override.

| Model (example) | Context window (tokens) |
|---------------------|------------------------------|
| An older/smaller model | 4,000 – 32,000 |
| A modern large model | 128,000 – 1,000,000+ |

#### 2. Why it matters in a long conversation

In a multi-turn conversation, every earlier user and assistant message typically needs to be resent as context so the model "remembers" the conversation so far. As the conversation grows, the total token count (system prompt + full history + new message + reserved output tokens) grows with it — and this total must stay within the context window.

#### 3. Consequences of exceeding the context window

| Consequence | Explanation |
|----------------|-----------------|
| Hard failure / API error | Many APIs simply reject the request if the input tokens exceed the model's context window, returning an error instead of a response |
| Silent truncation | Some systems automatically drop or truncate the oldest messages to fit within the limit, causing the model to "forget" earlier parts of the conversation without the user being told exactly what was dropped |
| Loss of earlier context/continuity | Once early turns are dropped or truncated, the model can lose track of facts, names, decisions, or instructions established earlier in the conversation, leading to inconsistent or contradictory responses |
| Reduced room for output | The context window is shared between input and output tokens; a very long input history leaves less room reserved for the model's own response, risking a truncated/incomplete answer |
| Increased cost and latency | Even before the hard limit is hit, resending a very long history on every turn increases token usage (cost) and processing time on every single call |

#### 4. Final answer (exam-ready summary)

A context window is the fixed maximum number of tokens — spanning system prompt, conversation history, retrieved content, and reserved output — that an LLM can process in a single call. In a long conversation, resending the full history on every turn causes the token count to keep growing, and exceeding the context window leads to either a request error or silent truncation of older messages, which causes the model to lose earlier context, respond inconsistently, have less room for its own output, and incur higher cost and latency — making context management (e.g., summarization or retrieval) necessary for sustained long conversations.

## Module 4 — Token Usage and Context Management

### Q1 (Long-answer, 10 marks)

Discuss the four factors — system prompt, user prompt, temperature, and max tokens — that an LLM API engineer must configure carefully when making a model call, and explain the role each factor plays.

**Answer**

#### 1. Concept

When calling an LLM through an API, the engineer does not just send text — the call is configured by a small set of parameters that together control what the model is told to do, how creative or predictable its output is, and how much output it is allowed to produce. Getting these four factors right is essential for correctness, cost, and reliability in a production system.

#### 2. The four factors and the role each plays

| Factor | What it controls | Role it plays | Risk of getting it wrong |
|--------|---------------------|-----------------|------------------------------|
| System prompt | The model's persona, behavior rules, and standing instructions for the whole conversation | Sets the overall task framing and constraints once, so every response stays consistent with the intended role and policy (e.g., "You are a support agent. Only answer product questions.") | Too vague → inconsistent behavior across calls; too restrictive → model refuses valid requests |
| User prompt | The actual request/question/input for this specific call | Carries the real task or query the response must address; this is what changes on every call | Ambiguous or missing-information prompts (see failure modes, Module 1 Q3) lead to incorrect or generic answers |
| Temperature | How much randomness is allowed when sampling the next token | Controls the balance between deterministic, focused output (low temperature) and more varied, creative output (high temperature) | Too low for creative tasks → repetitive/bland output; too high for factual/deterministic tasks → inconsistent or unreliable answers |
| Max tokens | The maximum number of tokens the model is allowed to generate in its response | Bounds the length of the output, controlling both cost (tokens are billed) and preventing runaway/incomplete generations | Too low → the response gets cut off mid-answer; too high → unnecessary cost and latency, or the model padding its answer |

#### 3. Formula/illustration for temperature

Temperature (T) rescales the logits before the softmax that produces the next-token probability distribution:

```
P(token_i) = softmax( logit_i / T )
```

- **Low T** (e.g., 0.0–0.3): the distribution sharpens toward the highest-probability token → consistent, deterministic-leaning output. Suitable for factual Q&A, code generation, data extraction.
- **High T** (e.g., 0.8–1.2): the distribution flattens, giving lower-probability tokens more chance of being picked → more varied, creative output. Suitable for brainstorming, creative writing.

#### 4. Final answer (exam-ready summary)

An LLM API engineer must configure four factors on every call: the system prompt, which sets the model's standing persona and rules; the user prompt, which carries the actual task for that call; temperature, which controls how deterministic versus random the token sampling is (low for factual/consistent tasks, high for creative tasks); and max tokens, which bounds how long the response can be, controlling both cost and the risk of a truncated answer. Misconfiguring any one of these can produce inconsistent behavior, wrong or incomplete answers, or unnecessary cost — so all four must be set deliberately for the task at hand, not left at arbitrary defaults.

## Module 5 — Research, Grounding, and RAG

### Q1 (Long-answer, 5 marks)

Explain how a limited context window is one of the reasons for using Retrieval-Augmented Generation (RAG) instead of supplying an entire document directly as context to the model.

**Answer**

#### 1. Concept

Retrieval-Augmented Generation (RAG) is an approach where, instead of sending an entire source document (or document collection) to the model as context, the system first retrieves only the most relevant passages for the current query and supplies just those to the model along with the prompt.

#### 2. The problem: the context window is limited

Every model has a fixed context window — the maximum number of tokens it can process in one call (Module 2, Q2). A single document, or a whole knowledge base, can easily contain far more tokens than this limit allows. Even when a document could technically fit, filling the context window with an entire document is wasteful and, for very long documents, can push out room needed for the conversation history and the model's own output.

#### 3. How RAG works around this limitation

| Step | What happens |
|------|---------------|
| 1 | The document collection is split into smaller chunks and stored, each with an embedding vector |
| 2 | When a query arrives, it is embedded and compared against the stored chunk embeddings to find the most relevant few chunks |
| 3 | Only those top-matching chunks (a small fraction of the full document/collection) are inserted into the prompt as context |
| 4 | The model generates its answer using just this focused, relevant context, instead of the entire source |

#### 4. Why this is better than supplying the full document

| Aspect | Supplying the entire document | Using RAG (retrieved chunks only) |
|--------|----------------------------------|----------------------------------------|
| Fits within context window | Fails outright for large documents/collections that exceed the limit | Only a small, relevant slice is sent, so it reliably fits regardless of the source's total size |
| Relevant-information density | Low — most of a long document is irrelevant to any single question, diluting the model's attention | High — only passages relevant to the specific query are included |
| Cost and latency | Higher — more input tokens are billed and processed on every call | Lower — far fewer tokens are sent per call |
| Scalability to large knowledge bases | Not possible — a whole knowledge base (many documents) cannot fit in any context window | Scales well — retrieval can search across any number of documents and still return just a few relevant chunks |
| Answer quality on long documents | Risk of "lost in the middle" — the model may miss details buried in a very long context | Improved — the model is given exactly the content it needs, already surfaced |

#### 5. Final answer (exam-ready summary)

A model's context window places a hard limit on how many tokens it can process at once, but a document or knowledge base can easily exceed that limit (or dilute the model's attention even when it technically fits). RAG solves this by retrieving only the most relevant chunks of the source material for the current query — using embedding-based similarity search — and supplying just those chunks as context, instead of the entire document. This keeps the input reliably within the context window, reduces cost and latency, scales to knowledge bases far larger than any context window could hold, and improves answer quality by giving the model focused, relevant content rather than a long document where important details could be missed.

## Module 6 — Coding, Tool Use, and Agents

### Q1 (Short-answer, 2 marks)

Define tool calling in the context of an LLM-based coding agent.

**Answer**

Tool calling is a mechanism that lets an LLM, instead of only generating plain text, request the execution of a specific external function (a "tool") — such as reading a file, running a command, or searching code — by outputting a structured request (the tool name plus its arguments). The calling system executes that tool and returns its result back to the model as additional context, which the model then uses to decide its next step. This is what lets a coding agent actually inspect, change, and verify a real project, instead of just describing what it would do.

---

### Q2 (Long-answer, 5 marks)

Explain, with a suitable example, how a prompt can direct a coding agent to inspect, edit, and verify a software project.

**Answer**

#### 1. Concept

A coding-agent prompt does not just ask for an answer in text — it instructs the model to work through a software task using tool calls, in a loop of inspecting the current state, making a change, and then verifying that the change is correct, rather than assuming its first edit is right.

#### 2. The three stages, with the tool calls they typically use

| Stage | Purpose | Typical tool calls |
|-------|---------|------------------------|
| Inspect | Understand the current state of the project before making any change | Read a file, search the codebase for a function/pattern, list directory contents |
| Edit | Apply the requested change precisely, based on what was found during inspection | Edit/replace specific lines in a file, create a new file |
| Verify | Confirm the change actually works and did not break anything else | Run the test suite, run a linter/type-checker, re-read the edited file to confirm the change looks correct |

#### 3. Worked example

Prompt: "Fix the bug where the `calculate_total()` function in `billing.py` does not apply the discount correctly. Verify the fix with the existing tests."

| Step | Agent action (tool call) | What it produces |
|------|------------------------------|------------------------|
| 1. Inspect | Read `billing.py` and locate `calculate_total()` | Sees that the discount is applied before tax instead of after |
| 2. Inspect | Search the codebase for other callers of `calculate_total()` | Confirms no other function depends on the current (buggy) order |
| 3. Edit | Edit the specific lines in `calculate_total()` to apply the discount after tax | The function's logic is corrected |
| 4. Verify | Run the existing test suite | Confirms the previously failing discount test now passes, and no other test broke |

#### 4. Final answer (exam-ready summary)

A prompt directs a coding agent by framing the task as a sequence of tool-call-driven stages: first inspect the project (reading/searching files to understand the current state), then edit the relevant code precisely based on that understanding, and finally verify the change (e.g., running tests or re-reading the edited file) to confirm correctness before considering the task complete. For example, a prompt asking the agent to fix a billing bug leads it to read `billing.py` and its callers, apply a targeted edit to the faulty function, and then run the test suite to confirm the fix works and nothing else broke.



