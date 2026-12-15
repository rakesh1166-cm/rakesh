# LLM Architecture and Internals — Semester Theory Question Bank (Answers)

## Module 1 — Language Modeling Foundations

### Q1 (Long-answer, 5 marks)

Explain how an n-gram language model estimates the probability of a sequence, and discuss why this approach fails to scale to large vocabularies and long contexts.

**Answer**

#### 1. Concept

An n-gram language model estimates the probability of a word sequence by applying the Markov assumption: the probability of the next word depends only on the previous (n-1) words, not the entire history. This keeps the model simple and makes counting from a training corpus feasible.

#### 2. Formula

Using the chain rule of probability, the probability of a full sequence w1, w2, ..., wm is:

```
P(w1, w2, ..., wm) = P(w1) x P(w2|w1) x P(w3|w1,w2) x ... x P(wm|w1...w(m-1))
```

The n-gram approximation truncates the conditioning context to the last (n-1) words:

```
P(wi | w1...w(i-1)) ≈ P(wi | w(i-n+1), ..., w(i-1))
```

Each conditional probability is estimated from corpus counts (Maximum Likelihood Estimation):

```
P(wi | w(i-n+1)...w(i-1)) = Count(w(i-n+1)...wi) / Count(w(i-n+1)...w(i-1))
```

#### 3. Worked example (trigram model, n = 3)

For the sentence "the cabinet is locked", a trigram model (n = 3, uses previous 2 words) estimates each word's probability as:

| Step | Context used (previous n-1 = 2 words) | Probability term estimated from corpus counts |
|------|----------------------------------------|------------------------------------------------|
| 1 | — (start of sequence) | P(the) |
| 2 | "the" | P(cabinet \| the) |
| 3 | "the cabinet" | P(is \| the, cabinet) |
| 4 | "cabinet is" | P(locked \| cabinet, is) |

Final sequence probability = product of all four terms above. Note that only the last 2 words are ever used as context, even though the full sentence may be longer.

#### 4. Why this approach fails to scale

| Problem | Explanation |
|---------|-------------|
| Limited context | An n-gram model predicts the next word using only the previous (n-1) words. A trigram model uses just the previous two words, so it can miss information that appears earlier in the sentence. Example: in "The keys to the cabinet beside the stairs are missing," a trigram model cannot connect "are" back to "keys," which is more than 2 words earlier. |
| Data sparsity | Many valid word sequences are rare or completely absent in the training data. An n-gram model has few or zero counts for those sequences, making their probabilities hard to estimate reliably (often needing smoothing techniques just to avoid zero probabilities). |
| Vocabulary/context blow-up | As n increases (to capture longer context) or vocabulary size grows, the number of possible n-grams grows exponentially (vocabulary_size^n), making the count table too large to store or estimate accurately from any realistic corpus. |

#### 5. Why neural language models overcome this

Neural language models (RNNs, and especially Transformers) learn distributed vector representations of words and relationships between them, instead of relying on raw co-occurrence counts. This gives three main benefits over n-gram models:

| Benefit | Explanation |
|---------|-------------|
| Longer context | A trigram model looks only at the previous 2 words. A Transformer can use information much earlier in the text — e.g., in "The keys to the cabinet beside the stairs are missing," it can connect "are" back to "keys." |
| Generalization to unseen phrases | A model that has learned patterns from "The customer booked a car" can apply similar patterns to "The traveller booked a bike," even if that exact sentence never appeared in training — something an n-gram model cannot do if the exact n-gram was never seen. |
| Context-dependent meaning (disambiguation) | A neural model can tell which sense of a word applies from its surrounding context — e.g., "bank" means a financial institution in "deposit money at the bank" but the side of a river in "sit on the river bank." |

#### 6. Final answer (exam-ready summary)

An n-gram model estimates sequence probability using the chain rule with a truncated (n-1)-word context, computing each conditional probability by Maximum Likelihood Estimation from corpus counts. This fails to scale because (a) the fixed, short context window misses long-range dependencies, and (b) data sparsity makes most longer n-grams rare or unseen, so their probabilities cannot be estimated reliably — and the count table itself grows exponentially with vocabulary size and n. Neural language models (particularly Transformers) solve this by learning dense vector representations that generalize across similar words and contexts, and by using attention to access much longer-range context than any fixed n-gram window.

---

### Q2 (Long-answer, 10 marks)

Discuss how sequence-to-sequence models with attention (Bahdanau/Luong) addressed the limitations of plain RNN encoder-decoder models, and explain how this idea became a precursor to the Transformer.

**Answer**

#### 1. Limitation of a plain RNN encoder-decoder

A sequence-to-sequence (seq2seq) model converts one sequence into another, such as an English sentence into a Hindi sentence.

In a plain RNN encoder-decoder, the encoder reads the input one token at a time and passes only its final hidden state to the decoder. The decoder must then generate the entire output, one token at a time, using only that single fixed-size summary.

The problem: all the information needed for the whole translation must pass through one summary vector. For a long sentence, details from earlier words are difficult to retain by the time the decoder needs them. This is called the fixed-length context bottleneck.

Simple analogy: this is like reading a whole paragraph, closing the book, and then translating it purely from memory — the longer the paragraph, the more detail is lost.

#### 2. How attention solves the bottleneck

With attention, the decoder is no longer limited to one fixed summary. Instead, it can access all of the encoder's hidden states (one per source position) and build a fresh, focused summary at every output step. At each output step, the decoder:

| Step | Operation | Purpose |
|------|-----------|---------|
| 1 | Score relevance | Score how relevant each source position's encoder state is to the current prediction |
| 2 | Softmax | Convert the raw scores into weights that sum to 1 |
| 3 | Weighted sum | Combine the encoder states using these weights to produce a context vector for this step |
| 4 | Predict | Use this context vector (along with the decoder's own state) to predict the next output token |

Formula (general attention at decoder step t):

```
score(t, i)   = relevance of encoder state h_i to decoder state s_t
alpha(t, i)   = softmax_i( score(t, i) )              (attention weights, sum to 1)
context(t)    = sum over i of [ alpha(t, i) x h_i ]   (context vector for step t)
```

Worked example: translating "The student reads a book" into "विद्यार्थी किताब पढ़ता है":

| Decoder is generating | Attends most strongly to source word |
|------------------------|----------------------------------------|
| विद्यार्थी | student |
| किताब | book |
| पढ़ता है | reads |

This ability to learn which source positions matter at each output step — rather than using a fixed alignment — is called soft alignment. Each output step gets a different, purpose-built context vector instead of one shared summary for the whole sentence.

#### 3. Bahdanau vs. Luong attention

| Feature | Bahdanau attention | Luong attention |
|---------|---------------------|-------------------|
| Common name | Additive attention | Often called multiplicative attention |
| How relevance is scored | A small neural network combines the decoder state and encoder state to produce a score | Common scoring methods use a dot product, or a learned matrix applied before the dot product |
| Decoder state typically used | Previous decoder state | Current decoder state |

Both methods still produce a different context vector for each output step; their primary difference is only in how the relevance score is calculated.

#### 4. How this became a precursor to the Transformer

Bahdanau and Luong showed that one position can retrieve relevant information from other positions simply by scoring them and taking a weighted sum — attention does not require recurrence to work. The Transformer generalizes this idea in two ways:

| Transformer mechanism | What it carries forward from RNN attention |
|---------------------------|-------------------------------------------------|
| Self-attention | Lets tokens attend to other tokens in the same sequence (e.g., an encoder can relate "reads" to "student" even with several words between them) — attention used within one sequence, not just across source/target |
| Cross-attention (encoder-decoder Transformer) | Lets the decoder attend to encoder outputs, directly carrying forward the source-to-target alignment idea from Bahdanau/Luong attention |

Key architectural shift: Bahdanau/Luong attention was still bolted onto an RNN — the encoder and decoder were still recurrent, and attention only supplemented them. The Transformer removes recurrence entirely and makes attention (plus feed-forward layers and positional information) the only mechanism for exchanging information between positions. Because there is no recurrence, all sequence positions can be processed in parallel during training (unlike an RNN, which must process tokens one at a time in order). During inference, an autoregressive Transformer still generates output tokens one at a time, since each new token depends on the ones already generated.

#### 5. Final answer (exam-ready summary)

Plain RNN seq2seq compresses the entire input into a single fixed-size summary vector, creating a bottleneck where long-range detail is lost. Bahdanau and Luong attention remove this bottleneck by letting the decoder compute a fresh, weighted context vector from all encoder states at every output step (soft alignment) — differing mainly in how the relevance score is computed (additive vs. dot-product/multiplicative). This proved that attention alone can route information between positions without recurrence. The Transformer builds directly on this insight: self-attention exchanges information within a sequence, and cross-attention exchanges information between encoder and decoder, while recurrence is removed entirely — enabling full parallel processing during training.

---

### Q3 (Long-answer, 5 marks)

Define a large language model (LLM), and explain how the attention mechanism helps it understand longer context.

**Answer**

#### 1. Definition

A large language model (LLM) is a neural network, typically built from stacked Transformer blocks and trained on massive amounts of text, that learns to predict the next token in a sequence given the tokens before it. "Large" refers both to the number of parameters (often billions) and the scale of training data. Once trained, this next-token prediction ability generalizes to a wide range of language tasks — answering questions, summarizing, translating, writing code, and more — simply by conditioning the model on an appropriate prompt.

Formal view: an LLM models P(w1, w2, ..., wm) using the chain rule, same as a basic language model (Module 1, Q1), but instead of a fixed short n-gram context, it conditions each prediction on the entire preceding sequence (up to its context-window limit):

```
P(w1, w2, ..., wm) = product over t of P(wt | w1, w2, ..., w(t-1))
```

#### 2. The problem: understanding longer context

To predict a word correctly, a model often needs information from far earlier in the text, not just the last few words. For example, in "The keys to the cabinet beside the stairs are missing," correctly predicting "are" (not "is") requires linking back to "keys," which is several words earlier. A fixed, short context window (as in n-gram models, Module 1 Q1) or a single compressed summary (as in plain RNN encoder-decoders, Module 1 Q2) cannot reliably capture this.

#### 3. How attention helps

The attention mechanism lets every token directly look at, and weigh the relevance of, every other token in the sequence — not just nearby ones — when building its representation. At each position t, the model:

| Step | Operation | Purpose |
|------|-----------|---------|
| 1 | Score | Compute a relevance score between the current token's Query and every other token's Key |
| 2 | Softmax | Convert scores into attention weights that sum to 1 |
| 3 | Weighted sum | Combine every token's Value vector using these weights to get a context-aware representation |

Formula (scaled dot-product self-attention):

```
Attention(Q, K, V) = softmax( (Q x K^T) / sqrt(d_k) ) x V
```

Because this computation connects every position to every other position directly (not step-by-step through a chain, as in an RNN), the "distance" between any two tokens in the sequence is effectively constant — attention can link "are" to "keys" just as easily whether they are 2 words apart or 20 words apart.

| Property | Fixed-window/RNN context | Attention-based context |
|----------|---------------------------|----------------------------|
| How far back information can come from | Limited to window size (n-gram) or degraded by distance (RNN) | Any position in the context window, with equal "reach" |
| Path length between two tokens | Grows with distance (RNN: one step per token) | Constant — one attention computation, regardless of distance |
| Relevance to each token | Fixed/implicit | Learned per-token-pair relevance (attention weights) |

#### 4. Worked example

For the sentence "The keys to the cabinet beside the stairs are missing," when the model processes "are," self-attention assigns a high weight to "keys" (the true subject) and lower weights to closer but less relevant words like "stairs," "beside," or "cabinet" — so the correct long-range dependency is captured regardless of the words in between.

#### 5. Final answer (exam-ready summary)

A large language model is a Transformer-based neural network trained on large-scale text to predict the next token given all preceding tokens, a capability that generalizes to many language tasks. It understands longer context because its core mechanism, self-attention, lets each token directly score and weigh the relevance of every other token in the sequence, regardless of distance, and combine information from the most relevant ones. This removes the fixed-window limitation of n-gram models and the degrading-memory problem of RNNs, allowing the model to correctly use information from far earlier in a sequence.

## Module 2 — Tokenization and Embeddings

### Q1 (Long-answer, 5 marks)

Differentiate between tokenization and embedding, and explain the purpose each one serves in a Transformer-based LLM.

**Answer**

#### 1. Concept

Tokenization and embedding are two separate, sequential steps that convert raw text into a form a Transformer can compute with.

- **Tokenization** is a text-processing step: it breaks raw text into discrete units called tokens (words, sub-words, or characters) and maps each token to a fixed integer ID from a vocabulary. It produces no learned numbers — it is a lookup/splitting operation.
- **Embedding** is a model step: it takes each token ID and looks it up in a learned embedding matrix to produce a dense vector that captures the token's meaning. These vectors are learned during training and are updated by backpropagation like any other model parameter.

#### 2. Difference, side by side

| Aspect | Tokenization | Embedding |
|--------|--------------|-----------|
| What it operates on | Raw text (string) | Token IDs (integers) |
| Output | A sequence of token IDs | A sequence of dense vectors (one per token ID) |
| Is it learned? | No — fixed vocabulary/merge rules decided once (e.g., via BPE) before training | Yes — the embedding matrix is a trainable parameter, updated during training |
| When it runs | Pre-processing, before the model sees the input (and again on the output side to decode IDs back to text) | Inside the model, as the very first layer of the network |
| Purpose | Converts unbounded text into a finite, fixed vocabulary of discrete units the model can index | Converts each discrete token ID into a continuous vector that encodes meaning and can be processed by attention/feed-forward layers |

#### 3. How they connect (pipeline view)

```
raw text --(tokenization)--> token IDs --(embedding lookup)--> dense vectors --> (+ positional info) --> Transformer blocks
```

Formula: for a token ID `t`, its embedding is a row lookup from the embedding matrix E of shape (vocab_size x d_model):

```
embedding(t) = E[t]      (a vector of size d_model)
```

Worked example: the word "unhappiness" might be tokenized (via BPE) into sub-word tokens `["un", "happi", "ness"]` with token IDs, say, `[501, 7342, 88]`. Embedding then converts each ID into its own d_model-sized vector, e.g. `E[501]`, `E[7342]`, `E[88]` — these vectors (not the IDs) are what actually enters the Transformer's attention layers.

#### 4. Purpose each serves

| Component | Purpose in a Transformer-based LLM |
|-----------|--------------------------------------|
| Tokenization | Makes an unbounded vocabulary of human language tractable: a finite set of tokens means a finite, fixed-size lookup table and a manageable sequence length. Without it, the model would have no defined, countable input units to operate on. |
| Embedding | Gives each token a meaningful, trainable numeric representation. Raw integer IDs carry no notion of similarity (ID 501 is not "closer" to ID 502 in meaning); embeddings place semantically related tokens closer together in vector space, which is what lets attention and the feed-forward layers compute meaningful relationships. |

#### 5. Final answer (exam-ready summary)

Tokenization is a fixed, pre-processing step that splits raw text into discrete units and maps them to integer token IDs, making an unbounded vocabulary finite and indexable. Embedding is a learned, in-model step that converts each token ID into a dense vector capturing its meaning, which is what the Transformer's attention and feed-forward layers actually operate on. Tokenization defines what the units are; embedding defines what those units mean to the model — together they form the first stage of the pipeline: text → token IDs → embeddings → (+ positional information) → Transformer blocks.

#### 6. Quick clarification: who actually "converts text into numbers"?

Both do, but at different stages and in different senses:

- **Tokenization** converts text into numbers first — but these are just arbitrary index numbers (token IDs) from a vocabulary lookup table, e.g., "cat" → 4821. These numbers carry no meaning; 4821 is not "closer" to 4822 in any semantic sense. It is a splitting + lookup operation, not learned.
- **Embedding** then converts those token IDs into the numbers that actually carry meaning — a dense vector of floats (e.g., 768 or 4096 dimensions) learned during training, where semantically similar tokens end up with similar vectors.

So strictly: tokenization produces IDs (meaningless numbers), embedding produces vectors (meaningful numbers). When people loosely say "tokenization converts text to numbers," they mean the ID step; when they say the model "understands" text numerically, they mean the embedding step — that is the one the Transformer's attention/math actually operates on.
