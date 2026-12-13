# Deep Learning — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring university-exam and deep-learning-interview numerical patterns (forward/backprop traces, CNN output-size/parameter-count formulas, RNN/LSTM parameter math, attention-score calculations, compression-ratio math) — not claimed citations to specific papers. Modules with little genuine numerical content (applications survey, the current LLM/foundation-model landscape) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Neural Network Foundations

**1.** A perceptron has inputs `[1,2,3]`, weights `[0.5,-0.2,0.1]`, bias=0.3. What is the weighted sum?

A. 0.7
B. 0.4
C. 1.0
D. 0.3

<details><summary>Answer</summary>

**A — 0.7.** `1×0.5 + 2×(-0.2) + 3×0.1 + 0.3 = 0.5 - 0.4 + 0.3 + 0.3 = 0.7`.

</details>

**2.** Using the weighted sum from MCQ 1 (0.7) with a step activation (output=1 if sum>0, else 0), what is the perceptron's output?

A. 1
B. 0
C. 0.7
D. -1

<details><summary>Answer</summary>

**A — 1.** `0.7 > 0`.

</details>

**3.** For input `z=1`, what is `sigmoid(z) = 1/(1+e^-z)`?

A. ≈0.731
B. 0.5
C. ≈0.881
D. ≈0.269

<details><summary>Answer</summary>

**A — ≈0.731.** `1/(1+e^-1) = 1/1.368 ≈ 0.731`.

</details>

**4.** For inputs `z=[-3, 0, 5]`, what is `ReLU(z) = max(0,z)` elementwise?

A. [0, 0, 5]
B. [-3, 0, 5]
C. [0, 0.5, 5]
D. [-3, 0, 0]

<details><summary>Answer</summary>

**A.** ReLU zeroes out negatives and keeps non-negatives unchanged.

</details>

**5.** What is `tanh(0)`?

A. 0
B. 1
C. 0.5
D. -1

<details><summary>Answer</summary>

**A — 0.** `tanh` passes through the origin.

</details>

**6.** Softmax of logits `[2,1,0]` for 3 classes. What are the approximate output probabilities?

A. ≈[0.665, 0.245, 0.090]
B. ≈[0.5, 0.33, 0.17]
C. ≈[0.33, 0.33, 0.33]
D. ≈[1, 0.5, 0]

<details><summary>Answer</summary>

**A.** `e²≈7.389, e¹≈2.718, e⁰=1`, sum≈11.107. Dividing each by the sum gives `≈[0.665, 0.245, 0.090]`.

</details>

**7.** An MLP has an input layer of 10 neurons, 1 hidden layer of 20 neurons, and an output layer of 5 neurons (fully connected, with biases). What is the total parameter count?

A. 325
B. 200
C. 250
D. 300

<details><summary>Answer</summary>

**A — 325.** Input→hidden: `(10×20)+20 = 220`. Hidden→output: `(20×5)+5 = 105`. Total `= 220+105 = 325`.

</details>

**8.** Predictions=[2,4,6], targets=[3,4,5]. What is the MSE loss?

A. ≈0.667
B. 2
C. 1
D. 0.33

<details><summary>Answer</summary>

**A.** Errors `=[-1,0,1]`, squared `=[1,0,1]`. `MSE = 2/3 ≈ 0.667`.

</details>

**9.** For a true class=1 and predicted probability=0.8, what is the binary cross-entropy loss (`-log(p)`)?

A. ≈0.223
B. 0.8
C. 0.2
D. ≈1.609

<details><summary>Answer</summary>

**A — ≈0.223.** `-ln(0.8) ≈ 0.223` (using natural log).

</details>

---

## Module 2: Training Neural Networks

**10.** Forward propagation through a single ReLU neuron: input `x=2`, weight `w=3`, bias `b=-1`. What is the output?

A. 5
B. 6
C. 4
D. -1

<details><summary>Answer</summary>

**A — 5.** `z = 3×2-1 = 5`. `ReLU(5) = 5`.

</details>

**11.** For `L=(y-ŷ)²` with `y=5`, `ŷ=w×x`, `x=2`, `w=3` (so `ŷ=6`), find `dL/dw` via the chain rule (`dL/dŷ × dŷ/dw`).

A. 4
B. 2
C. 6
D. -2

<details><summary>Answer</summary>

**A — 4.** `dL/dŷ = -2(y-ŷ) = -2(5-6) = 2`. `dŷ/dw = x = 2`. `dL/dw = 2×2 = 4`.

</details>

**12.** Using the gradient from MCQ 11 (`=4`), current `w=3`, learning rate=0.1, what is `w` after one update?

A. 2.6
B. 3.4
C. 2.0
D. 3.0

<details><summary>Answer</summary>

**A — 2.6.** `w_new = 3 - 0.1×4 = 2.6`.

</details>

**13.** A dataset has 10,000 samples. How many weight updates occur per epoch using (a) batch gradient descent, (b) SGD, and (c) mini-batch with batch size=100?

A. Batch=1; SGD=10,000; Mini-batch=100
B. Batch=10,000; SGD=1; Mini-batch=100
C. All equal 10,000
D. Batch=100; SGD=10,000; Mini-batch=1

<details><summary>Answer</summary>

**A.** Batch GD uses the whole dataset per update (1 update/epoch). SGD updates per sample (`10,000` updates/epoch). Mini-batch updates per batch: `10,000/100=100`.

</details>

**14.** Momentum update: `v_t = β×v_(t-1) + (1-β)×gradient`, `β=0.9`, `v_(t-1)=2`, gradient=5. What is `v_t`?

A. 2.3
B. 2.0
C. 0.5
D. 4.5

<details><summary>Answer</summary>

**A — 2.3.** `0.9×2 + 0.1×5 = 1.8+0.5 = 2.3`.

</details>

**15.** RMSProp's squared-gradient running average: `s_t = β×s_(t-1) + (1-β)×gradient²`, `β=0.9`, `s_(t-1)=4`, gradient=3 (gradient²=9). What is `s_t`?

A. 4.5
B. 4.0
C. 9.0
D. 3.6

<details><summary>Answer</summary>

**A — 4.5.** `0.9×4 + 0.1×9 = 3.6+0.9 = 4.5`.

</details>

**16.** Adam's first moment at step `t=1`, `β1=0.9`, gradient=10: raw `m_1 = (1-β1)×gradient = 1`. What is the bias-corrected `m̂_1 = m_1/(1-β1^1)`?

A. 10
B. 1
C. 0.9
D. 0.1

<details><summary>Answer</summary>

**A — 10.** `1/(1-0.9) = 1/0.1 = 10` — the bias correction compensates heavily at the very first step, since the raw moment starts at 0.

</details>

**17.** Step-decay learning rate: initial LR=0.1, decay factor=0.5 every 10 epochs. What is the LR at epoch 25 (having passed 2 full decay intervals)?

A. 0.025
B. 0.05
C. 0.0125
D. 0.1

<details><summary>Answer</summary>

**A — 0.025.** `0.1 × 0.5² = 0.1×0.25 = 0.025`.

</details>

**18.** A dataset has 50,000 samples, batch size=250. How many iterations per epoch, and how many total iterations over 20 epochs?

A. 200/epoch; 4,000 total
B. 50,000/epoch; 1,000,000 total
C. 250/epoch; 5,000 total
D. 20/epoch; 200 total

<details><summary>Answer</summary>

**A.** `50,000/250 = 200` iterations/epoch. `200×20 = 4,000` total.

</details>

**19.** A sigmoid derivative maxes at 0.25. For a 10-layer network where each layer's backprop gradient is multiplied by at most 0.25 (worst case), what is the upper bound on the gradient reaching the first layer (relative to an initial gradient of 1)?

A. ≈9.54×10⁻⁷ (essentially vanished)
B. 0.25
C. 0.025
D. 1.0

<details><summary>Answer</summary>

**A.** `0.25¹⁰ = (1/4)¹⁰ = 1/1,048,576 ≈ 9.54×10⁻⁷` — a direct numeric illustration of the vanishing gradient problem.

</details>

---

## Module 3: Regularization and Generalization

**20.** A layer has 500 neurons with dropout rate=0.4. How many neurons are, on average, active during a given training forward pass?

A. 300
B. 200
C. 400
D. 500

<details><summary>Answer</summary>

**A — 300.** `500 × (1-0.4) = 300`.

</details>

**21.** Using "inverted dropout" (which scales activations during training to compensate), what scaling factor is applied at *inference* time?

A. 1 (no scaling needed — inverted dropout already compensated during training)
B. 0.6 (scale down by keep probability)
C. 1.667 (scale up by inverse keep probability)
D. 0.4 (scale down by drop rate)

<details><summary>Answer</summary>

**A.** Inverted dropout handles the compensation during training itself, so inference runs with no extra scaling.

</details>

**22.** Weight `w=4`, L2 coefficient `λ=0.01`. What is the L2 penalty's contribution to the gradient (`dPenalty/dw = 2λw`)?

A. 0.08
B. 0.04
C. 0.16
D. 0.01

<details><summary>Answer</summary>

**A — 0.08.** `2 × 0.01 × 4 = 0.08`.

</details>

**23.** A mini-batch of activations `[2,4,6,8]` has mean=5, variance=5. What is the batch-normalized value of 6 (before scale/shift), using `(x-mean)/√variance`?

A. ≈0.447
B. 1.0
C. 0.2
D. 2.236

<details><summary>Answer</summary>

**A — ≈0.447.** `(6-5)/√5 = 1/2.236 ≈ 0.447`.

</details>

**24.** Training runs for a max of 100 epochs, but validation loss stops improving after epoch 35 (patience=10, so training stops at epoch 45). How many epochs of unnecessary training are avoided compared to running the full 100?

A. 55
B. 65
C. 45
D. 10

<details><summary>Answer</summary>

**A — 55.** `100 - 45 = 55`.

</details>

**25.** A training set of 5,000 images is augmented with 4 transformations per image, each creating 1 new version. What is the effective training-set size?

A. 25,000 (5× original)
B. 20,000
C. 5,000
D. 10,000

<details><summary>Answer</summary>

**A.** `5,000 + 5,000×4 = 25,000`.

</details>

**26.** A model achieves 98% training accuracy but only 75% validation accuracy. What is the generalization gap, and what does it suggest?

A. 23 pp gap — a strong overfitting signal
B. 23% gap — underfitting signal
C. No gap — well generalized
D. Gap=173 (incorrect calculation)

<details><summary>Answer</summary>

**A.** `98-75 = 23` percentage points — a large gap signals the model has memorized training data without generalizing.

</details>

**27.** Three L2 strengths give validation accuracy: `λ=0.001`→82%, `λ=0.01`→88%, `λ=0.1`→79%. Which λ should be chosen, and what does this pattern illustrate?

A. λ=0.01 (moderate, 88%) — illustrates an optimal middle-ground regularization strength
B. λ=0.001 (weakest) is always best
C. λ=0.1 (strongest) is always best
D. All three perform identically

<details><summary>Answer</summary>

**A.** The moderate λ gives the best result — too little regularization under-prevents overfitting, too much causes underfitting; the best value sits in between.

</details>

**28.** No regularization: 25 pp overfitting gap. Dropout alone: 15 pp. Dropout+L2 combined: 8 pp. What is the total reduction in overfitting gap from adding both techniques, versus no regularization?

A. 17 pp reduction
B. 10 pp reduction
C. 7 pp reduction
D. 25 pp reduction

<details><summary>Answer</summary>

**A — 17 pp.** `25 - 8 = 17`.

</details>

---

## Module 4: Convolutional Neural Networks (CNNs)

**29.** A 32×32 image is convolved with a 5×5 filter, stride=1, no padding. What is the output size (`(W-K)/S + 1`)?

A. 28×28
B. 27×27
C. 32×32
D. 37×37

<details><summary>Answer</summary>

**A — 28×28.** `(32-5)/1 + 1 = 28`.

</details>

**30.** Same setup, but with "same" padding (padding=2 for a 5×5 kernel). What is the output size?

A. 32×32
B. 28×28
C. 36×36
D. 30×30

<details><summary>Answer</summary>

**A — 32×32.** `(32+2×2-5)/1 + 1 = 32` — padding preserves the spatial size.

</details>

**31.** 32×32 input, 5×5 kernel, stride=2, no padding. What is the output size?

A. 14×14
B. 16×16
C. 13×13
D. 27×27

<details><summary>Answer</summary>

**A — 14×14.** `⌊(32-5)/2⌋ + 1 = 13+1 = 14`.

</details>

**32.** A 28×28 feature map undergoes 2×2 max pooling, stride=2. What is the output size?

A. 14×14
B. 28×28
C. 7×7
D. 56×56

<details><summary>Answer</summary>

**A — 14×14.** `28/2 = 14`.

</details>

**33.** A conv layer has 32 filters of size 5×5, applied to a 3-channel RGB input. How many total parameters (weights+biases)?

A. 2,432
B. 2,400
C. 75
D. 7,200

<details><summary>Answer</summary>

**A.** Weights/filter `= 5×5×3 = 75`. Total weights `= 75×32 = 2,400`. Plus 32 biases `= 2,432`.

</details>

**34.** A second conv layer takes a 32-channel input and applies 64 filters of size 3×3. How many parameters does this layer have?

A. 18,496
B. 9,216
C. 288
D. 18,432

<details><summary>Answer</summary>

**A.** Weights/filter `= 3×3×32 = 288`. Total weights `= 288×64 = 18,432`. Plus 64 biases `= 18,496`.

</details>

**35.** Two stacked 3×3 conv layers (stride 1, no pooling). What is the effective receptive field size after both layers?

A. 5×5
B. 6×6
C. 9×9
D. 3×3

<details><summary>Answer</summary>

**A — 5×5.** `RF_after_layer1 = 3`. `RF_after_layer2 = 3 + (3-1) = 5`.

</details>

**36.** A 28×28×64 feature map (50,176 values) is 2×2 max-pooled (stride 2) to 14×14×64 (12,544 values). What is the reduction factor in feature-map values?

A. 4×
B. 2×
C. 8×
D. 16×

<details><summary>Answer</summary>

**A — 4×.** `50,176/12,544 = 4` (halving each of the 2 spatial dimensions gives `2×2=4`).

</details>

**37.** A pretrained CNN has 15 million total parameters; fine-tuning freezes all but the final FC layer (500,000 trainable parameters). What percentage of total parameters are actually trained?

A. ≈3.33%
B. 50%
C. 96.67%
D. 100%

<details><summary>Answer</summary>

**A — ≈3.33%.** `500,000/15,000,000 ≈ 0.0333`.

</details>

**38.** A stride-1 convolution over a feature map takes 40 ms/layer. A stride-2 convolution over the same input (roughly 1/4 the compute, since it skips 3/4 of output positions) would take approximately how long?

A. 10 ms
B. 20 ms
C. 40 ms
D. 80 ms

<details><summary>Answer</summary>

**A — 10 ms.** `40/4 = 10`.

</details>

---

## Module 5: Sequence Models

**39.** A simple RNN has hidden size=50, input size=20. What is the total parameter count (recurrent weights + input weights + bias)?

A. 3,550
B. 2,500
C. 3,500
D. 1,050

<details><summary>Answer</summary>

**A.** Recurrent `=50×50=2,500`. Input `=20×50=1,000`. Bias `=50`. Total `=2,500+1,000+50=3,550`.

</details>

**40.** An RNN processes a 30-timestep sequence. How many times is the *same* recurrent weight matrix applied across the sequence?

A. 30
B. 1
C. 900
D. 50

<details><summary>Answer</summary>

**A — 30.** Weight sharing means the same matrix is reused at every timestep.

</details>

**41.** An LSTM cell has 4 gates, each with its own weight set the same size as a simple RNN's single set (3,550 parameters from MCQ 39). How many total parameters does an equivalent LSTM have?

A. 14,200
B. 3,550
C. 7,100
D. 17,750

<details><summary>Answer</summary>

**A — 14,200.** `4 × 3,550 = 14,200`.

</details>

**42.** An RNN backpropagates through a 50-timestep sequence, with each step's gradient contribution multiplied by at most 0.9. What is the upper bound on the gradient reaching the first timestep (relative to 1)?

A. ≈0.52% (essentially vanished, despite the gentler per-step factor)
B. ≈90%
C. ≈45%
D. ≈5.15%

<details><summary>Answer</summary>

**A.** `0.9⁵⁰ ≈ 0.00515 ≈ 0.52%` — even a seemingly mild 0.9 decay factor compounds to near-total vanishing over 50 steps.

</details>

**43.** If an RNN's gradient drops below a usable threshold of 0.01 once `0.9ⁿ < 0.01` (solving gives `n ≈ 43.7 → 44`), at approximately what step does the RNN become effectively "blind" to long-range dependencies?

A. ≈step 44
B. ≈step 10
C. ≈step 100
D. ≈step 4

<details><summary>Answer</summary>

**A.** `n = ln(0.01)/ln(0.9) ≈ 43.7`, rounding up to step 44.

</details>

**44.** A seq2seq model encodes a 15-timestep input sequence, then decodes a 10-timestep output sequence. How many total recurrent steps does the full forward pass involve?

A. 25
B. 15
C. 10
D. 150

<details><summary>Answer</summary>

**A — 25.** `15 + 10 = 25`.

</details>

**45.** A time-series model uses a sliding window of 30 past timesteps to predict the next 1 step, over a dataset of 1,000 total timesteps. How many (window, target) training examples can be generated?

A. 970
B. 1,000
C. 30
D. 33

<details><summary>Answer</summary>

**A — 970.** `1,000 - 30 = 970` valid starting positions.

</details>

**46.** A bidirectional RNN maintains 2 completely separate recurrent weight sets (one per direction). Using the 3,550-parameter unidirectional RNN from MCQ 39, how many parameters does the bidirectional version have?

A. 7,100 (2×)
B. 3,550 (same)
C. 14,200 (4×)
D. 1,775 (half)

<details><summary>Answer</summary>

**A — 7,100.** `2 × 3,550 = 7,100`.

</details>

**47.** A GRU cell has effectively 3 weight sets (update gate, reset gate, candidate state) versus LSTM's 4. Using the 3,550-parameter base unit, how many parameters does an equivalent GRU have?

A. 10,650
B. 14,200
C. 3,550
D. 7,100

<details><summary>Answer</summary>

**A — 10,650.** `3 × 3,550 = 10,650`.

</details>

---

## Module 6: Attention and Transformers

**48.** Query `q=[1,2]`, key `k=[3,1]`. What is the scaled dot-product attention score (`q·k / √d_k`, with `d_k=2`)?

A. ≈3.536
B. 5
C. 2.5
D. 10

<details><summary>Answer</summary>

**A.** `q·k = 1×3+2×1 = 5`. Scaled: `5/√2 ≈ 3.536`.

</details>

**49.** Three attention scores (after scaling) are `[2,1,0]` for three keys. Using softmax (≈[0.665, 0.245, 0.090] — same as Module 1's softmax example), which key receives the highest attention weight?

A. The 1st key (score=2, weight≈0.665)
B. The 2nd key
C. The 3rd key
D. All tied

<details><summary>Answer</summary>

**A.** The highest raw score (2) maps to the highest softmax weight.

</details>

**50.** A transformer uses model dimension `d_model=512` with 8 attention heads. What is the dimension of each individual head?

A. 64
B. 512
C. 8
D. 4,096

<details><summary>Answer</summary>

**A — 64.** `512/8 = 64`.

</details>

**51.** With `d_model=512`, each of the Query, Key, and Value projection matrices is `512×512=262,144` parameters. What is the total for all three combined (ignoring biases and output projection)?

A. 786,432
B. 262,144
C. 65,536
D. 2,097,152

<details><summary>Answer</summary>

**A — 786,432.** `3 × 262,144 = 786,432`.

</details>

**52.** Sinusoidal positional encodings of dimension `d_model=512` are generated for a maximum sequence length of 1,000 tokens. How many total positional-encoding values (fixed, not learned) exist in the full matrix?

A. 512,000
B. 1,000
C. 512
D. 1,512

<details><summary>Answer</summary>

**A — 512,000.** `1,000 × 512 = 512,000`.

</details>

**53.** Self-attention computes a score between every pair of tokens in a sequence. For a sequence length `n=100`, how many pairwise attention scores (the `n×n` matrix) are computed?

A. 10,000
B. 100
C. 200
D. 5,000

<details><summary>Answer</summary>

**A — 10,000.** `100 × 100 = 10,000`.

</details>

**54.** Self-attention scales as `O(n²)`. If sequence length doubles from n=100 to n=200, how many times more attention-score computations are required (versus the 10,000 from MCQ 53)?

A. 4× more
B. 2× more
C. 8× more
D. 200× more

<details><summary>Answer</summary>

**A — 4×.** `200²/100² = 40,000/10,000 = 4` — quadratic scaling means doubling the sequence quadruples the cost.

</details>

**55.** A "BERT-base"-style model has ~110 million parameters; a GPT-style model has ~175 billion. What is the approximate scale factor between them?

A. ≈1,591× larger (~1,600×)
B. ≈175× larger
C. ≈1,100× larger
D. ≈15.9× larger

<details><summary>Answer</summary>

**A.** `175,000,000,000 / 110,000,000 ≈ 1,591`.

</details>

---

## Module 7: Generative Models

**56.** A 784-pixel input image (28×28, flattened) is compressed by an autoencoder to a latent dimension of 32. What is the compression ratio?

A. 24.5×
B. 32×
C. 784×
D. 25×

<details><summary>Answer</summary>

**A — 24.5×.** `784/32 = 24.5`.

</details>

**57.** A VAE's learned latent distribution has mean `μ=2`, std `σ=1.5`, versus the standard normal prior `N(0,1)`. How far is the learned mean from the prior's mean, and is the learned σ larger or smaller than the prior's?

A. Mean is 2 units from the prior; learned σ (1.5) is larger than the prior's σ (1)
B. Mean is 0 units; σ is smaller
C. Mean is 2 units; σ is equal
D. Mean is -2 units; σ is smaller

<details><summary>Answer</summary>

**A.** `|2-0|=2` units away; `1.5 > 1`. The KL-divergence term in the VAE loss penalizes both deviations, pulling the learned distribution back toward the prior.

</details>

**58.** At a theoretical Nash equilibrium in a perfectly trained GAN, the discriminator cannot distinguish real from fake, achieving exactly 50% accuracy (random guessing). Is this a success or failure of GAN training?

A. Success — it means the generator has completely fooled the discriminator
B. Failure — the discriminator isn't learning
C. Neutral, irrelevant to training
D. Indicates mode collapse

<details><summary>Answer</summary>

**A.** 50% discriminator accuracy at convergence is exactly the desired GAN training objective.

</details>

**59.** A discriminator classifies a real image with p=0.9 (correctly, close to 1) and a fake image with p=0.3 (correctly, close to 0). Using binary cross-entropy (`real: -log(p)`; `fake: -log(1-p)`), what is the total discriminator loss for these 2 examples?

A. ≈0.462
B. ≈0.9
C. ≈1.2
D. ≈0.3

<details><summary>Answer</summary>

**A.** `real_loss = -ln(0.9) ≈ 0.105`. `fake_loss = -ln(0.7) ≈ 0.357`. Total `≈ 0.462`.

</details>

**60.** A diffusion model uses `T=1,000` forward noise steps during training, but a fast sampling schedule at inference uses only every 10th step. How many actual denoising steps does inference take?

A. 100
B. 1,000
C. 10
D. 10,000

<details><summary>Answer</summary>

**A — 100.** `1,000/10 = 100`.

</details>

**61.** A GAN training loop updates the discriminator 5 times for every 1 generator update. For 500 total generator updates, how many total discriminator updates occur?

A. 2,500
B. 500
C. 100
D. 2,000

<details><summary>Answer</summary>

**A — 2,500.** `500 × 5 = 2,500`.

</details>

**62.** An autoencoder's average per-pixel squared error is 0.02 across a 784-pixel image. What is the total (summed) reconstruction MSE across all pixels?

A. 15.68
B. 0.02
C. 784
D. 392

<details><summary>Answer</summary>

**A — 15.68.** `784 × 0.02 = 15.68`.

</details>

**63.** A linear noise schedule goes from `β₁=0.0001` at step 1 to `β_T=0.02` at step T=1,000. What is the total increase in β, and the average per-step increment?

A. Total≈0.0199; average≈0.0000199/step
B. Total=0.02; average=0.00002
C. Total=1,000; average=1
D. Total=0.0001; average=0.02

<details><summary>Answer</summary>

**A.** Total `= 0.02-0.0001 = 0.0199`. Average `≈ 0.0199/999 ≈ 0.0000199` per step.

</details>

---

## Module 8: Training at Scale and Practical Considerations

**64.** A model with 10 million parameters needs 40 MB in FP32 (4 bytes/param). Mixed precision stores weights at 2 bytes/param. What is the memory saving?

A. 20 MB saved (2× reduction)
B. 10 MB saved
C. 30 MB saved
D. 40 MB saved (fully eliminated)

<details><summary>Answer</summary>

**A.** `40 MB - 20 MB = 20 MB` saved.

</details>

**65.** Training on a single GPU takes 10 hours/epoch. Using idealized (no-overhead) data parallelism across 8 GPUs, how long would an epoch take?

A. 1.25 hours
B. 10 hours
C. 8 hours
D. 80 hours

<details><summary>Answer</summary>

**A — 1.25 hours.** `10/8 = 1.25`.

</details>

**66.** Using the same 8-GPU setup, if communication overhead adds 0.25 hours per epoch regardless of GPU count, what is the actual epoch time, and the effective speedup factor?

A. 1.5 hours; ≈6.67× effective speedup
B. 1.25 hours; 8× speedup
C. 10 hours; 1× speedup
D. 1.5 hours; 8× speedup

<details><summary>Answer</summary>

**A.** Actual `= 1.25 + 0.25 = 1.5` hours. Speedup `= 10/1.5 ≈ 6.67×` (less than the idealized 8× due to overhead).

</details>

**67.** A model needing 24 GB of memory is split across GPUs with 8 GB capacity each, using model parallelism. How many GPUs are needed at minimum?

A. 3
B. 24
C. 8
D. 2

<details><summary>Answer</summary>

**A — 3.** `24/8 = 3`.

</details>

**68.** A team has a 1,000-GPU-hour compute budget for hyperparameter tuning; each run takes 20 GPU-hours. How many configurations can be tested?

A. 50
B. 20
C. 1,000
D. 5

<details><summary>Answer</summary>

**A — 50.** `1,000/20 = 50`.

</details>

**69.** A linear warmup schedule ramps the learning rate from 0 to a target of 0.001 over the first 1,000 steps. What is the learning rate at step 400 (40% through warmup)?

A. 0.0004
B. 0.001
C. 0.0001
D. 0.004

<details><summary>Answer</summary>

**A — 0.0004.** `0.001 × (400/1,000) = 0.0004`.

</details>

**70.** A GPU has 16 GB memory; the model and activations consume 10 GB fixed overhead, leaving 6 GB for the input batch. Each sample needs 50 MB. What is the maximum batch size that fits?

A. 120
B. 160
C. 300
D. 60

<details><summary>Answer</summary>

**A — 120.** `6,000 MB / 50 MB = 120`.

</details>

---

## Module 9: Model Evaluation and Interpretability

**71.** A 10-class image classifier gets 850 correct out of 1,000 test images. What is the overall accuracy?

A. 85%
B. 15%
C. 10%
D. 90%

<details><summary>Answer</summary>

**A — 85%.** `850/1,000 = 85%`.

</details>

**72.** For the "cat" class: 80 of 100 cat images are correctly identified (TP=80, FN=20), and 15 dog images are misclassified as cat (FP=15). What are the precision and recall for "cat"?

A. Precision≈84.2%; recall=80%
B. Precision=80%; recall≈84.2%
C. Precision=100%; recall=80%
D. Precision≈84.2%; recall=100%

<details><summary>Answer</summary>

**A.** `Precision = 80/(80+15) ≈ 84.2%`. `Recall = 80/(80+20) = 80%`.

</details>

**73.** A model achieves 95% accuracy on Task A, then is sequentially fine-tuned on Task B (no continual-learning safeguards). Its accuracy on Task A's original test set drops to 40%. What accuracy loss did catastrophic forgetting cause?

A. 55 pp lost
B. 40 pp lost
C. 95 pp lost
D. 135 pp lost

<details><summary>Answer</summary>

**A — 55 pp.** `95 - 40 = 55`.

</details>

**74.** An adversarial attack adds a perturbation of maximum per-pixel change `ε=0.03` (on a 0–1 normalized scale), flipping predictions with 99% success. What percentage of the full pixel range is this, and is it perceptually noticeable (typically, changes below ~5% are imperceptible)?

A. 3% of the pixel range — below the ~5% imperceptibility threshold, so not easily noticeable, yet 99% attack success
B. 30% of the range — clearly visible
C. 3% — highly visible
D. 300% — impossible value

<details><summary>Answer</summary>

**A.** `ε=0.03` out of a range of 1.0 is 3%, below the commonly cited imperceptibility threshold — a striking illustration of how small a change can completely fool a model.

</details>

**75.** A final convolutional layer produces a 7×7 feature map from an original 224×224 input image. What is the downsampling factor?

A. 32×
B. 7×
C. 224×
D. 16×

<details><summary>Answer</summary>

**A — 32×.** `224/7 = 32`.

</details>

**76.** A saliency map computes the gradient of the output class score with respect to each input pixel, for a 224×224 image with 3 color channels. How many individual gradient values does the full map contain?

A. 150,528
B. 50,176
C. 224
D. 672

<details><summary>Answer</summary>

**A — 150,528.** `224 × 224 × 3 = 150,528`.

</details>

**77.** A model states "90% confident" for a batch of 100 predictions, but only 78 are actually correct. What is the calibration gap, and is the model over- or under-confident?

A. 12 pp gap — over-confident model
B. 12 pp gap — under-confident
C. 0 gap — perfectly calibrated
D. 78 pp gap — severely miscalibrated

<details><summary>Answer</summary>

**A.** `90-78 = 12` percentage points. The model's stated confidence exceeds its actual accuracy — it is over-confident.

</details>

---

## Module 10: Applications and Current Trends

**78.** An LLM has a context window of 128,000 tokens. If the average English word is ≈1.3 tokens, approximately how many words fit in the full context window?

A. ≈98,462 words
B. ≈128,000 words
C. ≈166,400 words
D. ≈9,846 words

<details><summary>Answer</summary>

**A — ≈98,462.** `128,000/1.3 ≈ 98,462`.

</details>

**79.** A vision-language model combines a vision encoder (300M parameters), a language model (7B parameters), and a fusion module (50M parameters). What is the total parameter count, and what percentage does the language model alone represent?

A. Total≈7.35 billion; language model is ≈95.2% of it
B. Total=7.3 billion; language=100%
C. Total=7 billion; language=95%
D. Total=7.35 billion; language=4.08%

<details><summary>Answer</summary>

**A.** Total `= 300M+7,000M+50M = 7,350M = 7.35B`. Language share `= 7,000/7,350 ≈ 95.2%`.

*Coverage note: the survey of computer-vision/NLP application areas and the current foundation-model landscape are conceptual overviews in the syllabus, not calculations — this module's calculable content is the parameter-scale arithmetic above.*

</details>

---

## Module 11: Deployment of Deep Learning Models

**80.** A 50-million-parameter model is pruned, removing 60% of low-magnitude weights. How many parameters remain?

A. 20 million
B. 30 million
C. 50 million
D. 10 million

<details><summary>Answer</summary>

**A — 20 million.** `50,000,000 × (1-0.6) = 20,000,000`.

</details>

**81.** A 100-million-parameter model stored in FP32 (4 bytes/param) is quantized to INT8 (1 byte/param). What are the original and quantized sizes, and the reduction factor?

A. Original=400 MB; quantized=100 MB; 4× reduction
B. Original=400 MB; quantized=400 MB; no reduction
C. Original=100 MB; quantized=25 MB; 4×
D. Original=400 MB; quantized=50 MB; 8×

<details><summary>Answer</summary>

**A.** `100M×4=400MB` (original). `100M×1=100MB` (quantized). `400/100=4×`.

</details>

**82.** A "teacher" model has 300 million parameters; a distilled "student" model has 15 million. What is the compression ratio?

A. 20× smaller
B. 15× smaller
C. 300× smaller
D. 6× smaller

<details><summary>Answer</summary>

**A — 20×.** `300/15 = 20`.

</details>

**83.** Starting from a 50-million-parameter FP32 model (200 MB), pruning removes 60% (20M params remain, 80 MB), then INT8 quantization divides size by 4 further. What is the final model size, and the total reduction factor versus the original 200 MB?

A. Final=20 MB; 10× smaller than original
B. Final=50 MB; 4× smaller
C. Final=80 MB; 2.5× smaller
D. Final=5 MB; 40× smaller

<details><summary>Answer</summary>

**A.** After pruning: `20M×4bytes=80MB`. After quantization: `80/4=20MB`. Total reduction `= 200/20 = 10×`.

</details>

**84.** A mobile device allots 50 MB for model storage; the compressed 20 MB model (MCQ 83) is used. How much headroom remains, and what percentage of the budget does the model consume?

A. 30 MB headroom; model uses 40% of budget
B. 20 MB headroom; 60%
C. 0 MB headroom; 100%
D. 50 MB headroom; 0%

<details><summary>Answer</summary>

**A.** Headroom `= 50-20 = 30 MB`. Usage `= 20/50 = 40%`.

</details>

**85.** A real-time edge app needs predictions within 100 ms. The 20 MB quantized model runs inference in 35 ms. What latency headroom remains, and is the model viable?

A. 65 ms headroom — viable for real-time use
B. 35 ms headroom — not viable
C. 0 ms headroom — at the limit
D. 100 ms headroom — model has no latency

<details><summary>Answer</summary>

**A.** `100-35 = 65 ms` headroom — comfortably within budget.

</details>

**86.** Uncompressed-model inference costs $0.002/call in cloud compute; the compressed model (MCQ 83) costs $0.0005/call. For 10 million inferences/day, what is the daily cost saving?

A. $15,000/day saved
B. $5,000/day
C. $20,000/day
D. $2,500/day

<details><summary>Answer</summary>

**A.** Uncompressed `= 10,000,000×0.002 = $20,000`. Compressed `= 10,000,000×0.0005 = $5,000`. Saving `= $20,000-$5,000 = $15,000`.

</details>
