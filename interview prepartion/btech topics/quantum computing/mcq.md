# Quantum Computing — MCQ Quiz (Numerical)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.
>
> Quantum computing is one of the few subjects in this set that genuinely *is* numerically exam-tested at the undergraduate level (linear algebra, probability amplitudes, gate matrices), but there's still no single citable past-paper archive to pull from — these are **original** questions built around the calculations that define the field: Born-rule probabilities, gate-matrix application, Grover/Shor/Deutsch-Jozsa query counts, fidelity/decoherence math, and BB84 key-rate arithmetic.

---

## Module 1: Mathematical Foundations

**1.** Complex number magnitude. For `z = 3 + 4i`, what are `|z|²` and `|z|`?

A. 25, 5
B. 7, √7
C. 25, 25
D. 5, 25

<details>
<summary>Answer</summary>

**A.** `|z|² = 3² + 4² = 9+16 = 25`. `|z| = √25 = 5`.

</details>

**2.** Normalization check. A qubit state is `|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩`. What is the sum of the squared magnitudes of its two amplitudes?

A. 0.5
B. 1
C. √2
D. 2

<details>
<summary>Answer</summary>

**B — 1.** `(1/√2)² + (1/√2)² = 1/2 + 1/2 = 1`. This confirms the state is validly normalized — a necessary condition for any physical quantum state (total measurement probability must sum to 1).

</details>

**3.** Finding a normalization constant. An un-normalized state is `2|0⟩ + 3|1⟩` (real coefficients). What constant `N` must multiply it so `N²(2²+3²) = 1`?

A. 1/√5
B. 1/√9
C. 1/√13
D. 1/13

<details>
<summary>Answer</summary>

**C — 1/√13.** Sum of squares: `2² + 3² = 4+9 = 13`. `N = 1/√13`.

</details>

**4.** Inner product. Compute `⟨φ|ψ⟩` for `|φ⟩ = (1,0)` and `|ψ⟩ = (1/√2, 1/√2)` (real vectors, standard dot product).

A. 0
B. 1/√2
C. 1
D. √2

<details>
<summary>Answer</summary>

**B — 1/√2.** `⟨φ|ψ⟩ = 1×(1/√2) + 0×(1/√2) = 1/√2 ≈ 0.707`.

</details>

**5.** Orthogonality. Compute `⟨0|1⟩` for `|0⟩ = (1,0)` and `|1⟩ = (0,1)`. Are they orthogonal?

A. 0 — orthogonal
B. 1 — not orthogonal
C. 0.5 — not orthogonal
D. −1 — orthogonal

<details>
<summary>Answer</summary>

**A — 0, orthogonal.** `⟨0|1⟩ = 1×0 + 0×1 = 0`. A zero inner product between two distinct basis states is exactly the definition of orthogonality.

</details>

**6.** Matrix application — Pauli-X on |0⟩. Apply `X = [[0,1],[1,0]]` to `|0⟩ = (1,0)ᵀ`. What is the result?

A. (1, 0)
B. (0, 1)
C. (1, 1)
D. (0, 0)

<details>
<summary>Answer</summary>

**B — (0,1), i.e. |1⟩.** `X(1,0)ᵀ = (0×1+1×0, 1×1+0×0) = (0,1)`. This confirms Pauli-X acts as the quantum "NOT" gate.

</details>

**7.** Eigenvalues of Pauli-Z. `Z = [[1,0],[0,-1]]`. What are its eigenvalues, and which basis state corresponds to eigenvalue −1?

A. {+1,−1}; −1 corresponds to |1⟩
B. {+1,−1}; −1 corresponds to |0⟩
C. {0,1}; doesn't apply
D. {+1,+1}; degenerate

<details>
<summary>Answer</summary>

**A.** For a diagonal matrix, the eigenvalues are simply the diagonal entries: `+1` (eigenvector `(1,0) = |0⟩`) and `−1` (eigenvector `(0,1) = |1⟩`).

</details>

**8.** Unitary operators preserve norm. A matrix `U` satisfies `U†U = I`. Applied to a normalized state (sum of squared amplitude magnitudes `= 1`), what is the sum of squared magnitudes of the output?

A. 0
B. 0.5
C. 1
D. Depends on U

<details>
<summary>Answer</summary>

**C — 1.** Unitary operators, by definition, preserve the inner product (and hence the norm). A normalized input always stays normalized after a unitary transformation — total probability is conserved, as it must be for any valid quantum evolution.

</details>

**9.** Tensor product dimension. A single qubit's state space has dimension 2. What is the dimension of the combined state space for 3 qubits?

A. 6
B. 8
C. 9
D. 27

<details>
<summary>Answer</summary>

**B — 8.** Tensor-product dimensions multiply: `2 × 2 × 2 = 2³ = 8`.

</details>

**10.** Tensor product construction. Compute `|0⟩ ⊗ |1⟩`, where `|0⟩=(1,0)` and `|1⟩=(0,1)`.

A. (0, 1, 0, 0)
B. (1, 0, 0, 1)
C. (0, 0, 1, 0)
D. (1, 1, 0, 0)

<details>
<summary>Answer</summary>

**A — (0,1,0,0).** `(1,0) ⊗ (0,1) = (1×0, 1×1, 0×0, 0×1) = (0,1,0,0)`, representing the 2-qubit basis state `|01⟩`.

</details>

---

## Module 2: Quantum Mechanics Essentials

**11.** Born rule — measurement probabilities. `|ψ⟩ = (3/5)|0⟩ + (4/5)|1⟩` (real amplitudes). What are `P(0)` and `P(1)`?

A. 0.36, 0.64
B. 0.6, 0.8
C. 0.36, 0.36
D. 0.64, 0.36

<details>
<summary>Answer</summary>

**A.** `P(0) = (3/5)² = 9/25 = 0.36`. `P(1) = (4/5)² = 16/25 = 0.64`. (Check: `0.36+0.64=1`. ✓)

</details>

**12.** Collapse and immediate re-measurement. After measuring the qubit from MCQ 11 and getting `|0⟩`, what is the probability of getting `|0⟩` again on an **immediate** repeat measurement in the same basis?

A. 0.36
B. 0.6
C. 1
D. 0.64

<details>
<summary>Answer</summary>

**C — 1.** Measurement **collapses** the state to the observed outcome. An immediate same-basis re-measurement, with no evolution in between, is guaranteed to reproduce that same outcome.

</details>

**13.** Mixed-state measurement probability. A mixed state has `ρ = [[0.7, 0], [0, 0.3]]` (diagonal, a classical mixture). What is the probability of measuring `|0⟩`?

A. 0.3
B. 0.5
C. 0.7
D. 1

<details>
<summary>Answer</summary>

**C — 0.7.** For a diagonal density matrix, the diagonal entries are directly the measurement probabilities in that basis: `P(0) = 0.7`.

</details>

**14.** Density matrix trace constraint. `ρ = [[0.7, 0.2i], [−0.2i, x]]`. Since `Tr(ρ)` must equal 1 for a valid density matrix, what is `x`?

A. 0.2
B. 0.3
C. 0.5
D. 0.7

<details>
<summary>Answer</summary>

**B — 0.3.** `Tr(ρ) = 0.7 + x = 1` → `x = 0.3`.

</details>

**15.** Bell-state correlation. `|Φ+⟩ = (1/√2)(|00⟩+|11⟩)`. Alice measures her qubit and gets `0`. What is the probability Bob's qubit, measured afterward, is also `0`?

A. 0
B. 0.5
C. 1
D. 0.25

<details>
<summary>Answer</summary>

**C — 1.** Alice's measurement of `0` collapses the entangled pair exactly to `|00⟩` — Bob's qubit is now deterministically `0`. This perfect correlation (with no classical signal exchanged) is the defining, counter-intuitive feature of entanglement.

</details>

**16.** Interference — constructive vs. destructive. Two paths each contribute amplitude `1/2` to the same outcome. What is the resulting probability if they interfere **constructively** (same sign), versus **destructively** (opposite sign)?

A. 1 and 0
B. 0.5 and 0.5
C. 0.25 and 0.25
D. 1 and 0.5

<details>
<summary>Answer</summary>

**A.** Constructive: combined amplitude `1/2 + 1/2 = 1`, probability `1² = 1` (certainty). Destructive: combined amplitude `1/2 − 1/2 = 0`, probability `0² = 0` (never happens). This "100% vs. 0%" swing — not a modest change — is exactly what makes quantum interference such a powerful computational resource (it's what every quantum algorithm in Module 5 exploits).

</details>

**17.** No-cloning — what measurement-based "cloning" actually preserves. If a naive protocol tried to clone a qubit by measuring it (collapsing any superposition) and preparing a new qubit in the observed basis state, for how many of all possible input states would this faithfully reproduce the original?

A. Only the 2 basis states themselves; general superpositions are destroyed
B. All states — measurement is lossless
C. Exactly half, on average
D. None, not even the basis states

<details>
<summary>Answer</summary>

**A.** If the input happened to already be exactly `|0⟩` or `|1⟩`, measurement reproduces it faithfully. But for any genuine superposition (the vast majority of possible qubit states), measurement destroys the superposition information irreversibly — which is precisely the no-cloning theorem's content: no process can copy an arbitrary unknown quantum state.

</details>

**18.** Teleportation — classical bits required. Teleporting 1 qubit's state (using 1 pre-shared Bell pair) requires communicating how many classical bits from sender to receiver?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** The sender's Bell-basis measurement on their 2 qubits yields one of 4 possible outcomes, encoded in exactly 2 classical bits; the receiver uses those 2 bits to pick 1 of 4 correction operations (`I, X, Z, XZ`) to apply.

</details>

---

## Module 3: Qubits and Quantum Gates

**19.** State vector dimension. A register has 5 qubits. What is the dimension of its state vector?

A. 10
B. 16
C. 25
D. 32

<details>
<summary>Answer</summary>

**D — 32.** `2⁵ = 32`.

</details>

**20.** Hadamard on |0⟩. Apply `H = (1/√2)[[1,1],[1,-1]]` to `|0⟩=(1,0)ᵀ`. What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (1, 0)
D. (0, 1)

<details>
<summary>Answer</summary>

**A.** `H(1,0)ᵀ = (1/√2)(1×1+1×0, 1×1+(−1)×0) = (1/√2, 1/√2)` — the equal-superposition state `|+⟩`.

</details>

**21.** Hadamard on |1⟩. Apply `H` to `|1⟩=(0,1)ᵀ`. What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (0, 1)
D. (1, 0)

<details>
<summary>Answer</summary>

**B — (1/√2, −1/√2), the state |−⟩.** `H(0,1)ᵀ = (1/√2)(1×0+1×1, 1×0+(−1)×1) = (1/√2, −1/√2)`.

</details>

**22.** Hadamard applied twice. Applying `H` twice in succession to `|0⟩` (i.e., `H(H|0⟩)`) returns what state?

A. (1, 0)
B. (0, 1)
C. (1/√2, 1/√2)
D. (0, 0)

<details>
<summary>Answer</summary>

**A — (1,0), i.e. back to |0⟩.** The Hadamard gate is its own inverse: `H² = I`. Applying it twice returns the original state.

</details>

**23.** Pauli-Z on a superposition. Apply `Z = [[1,0],[0,-1]]` to `(1/√2, 1/√2)` (the `|+⟩` state). What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (−1/√2, 1/√2)
D. (1, 0)

<details>
<summary>Answer</summary>

**B.** `Z(1/√2,1/√2)ᵀ = (1×1/√2+0, 0+(−1)×1/√2) = (1/√2, −1/√2)`. `Z` flips the relative phase of the `|1⟩` component only, turning `|+⟩` into `|−⟩`.

</details>

**24.** CNOT trace — control = 1. A CNOT gate (control = qubit 1, target = qubit 2) acts on `|10⟩`. What is the output?

A. |00⟩
B. |01⟩
C. |10⟩
D. |11⟩

<details>
<summary>Answer</summary>

**D — |11⟩.** The control qubit is `1`, so the target flips: `0 → 1`.

</details>

**25.** CNOT trace — control = 0. The same CNOT acts on `|00⟩`. What is the output?

A. |00⟩
B. |01⟩
C. |10⟩
D. |11⟩

<details>
<summary>Answer</summary>

**A — |00⟩, unchanged.** The control qubit is `0`, so the target is left alone.

</details>

**26.** Bloch sphere angles for |+⟩. Using `|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ)sin(θ/2)|1⟩`, what `(θ, φ)` describes `|+⟩ = (1/√2)(|0⟩+|1⟩)`?

A. θ=90°, φ=0°
B. θ=0°, φ=0°
C. θ=90°, φ=90°
D. θ=180°, φ=0°

<details>
<summary>Answer</summary>

**A.** `cos(θ/2)=1/√2` → `θ/2=45°` → `θ=90°`. The `|1⟩` coefficient is real and positive (no imaginary phase), so `φ=0°`. This places `|+⟩` on the Bloch sphere's equator, along the positive x-axis.

</details>

**27.** Circuit gate count. A circuit applies: H to qubit 1, H to qubit 2, CNOT(1→2), then Z to qubit 1. How many total gate operations does this contain?

A. 3
B. 4
C. 5
D. 6

<details>
<summary>Answer</summary>

**B — 4.** `H, H, CNOT, Z` — 4 gate operations.

</details>

**28.** Toffoli (CCNOT) trace. The Toffoli gate flips the target only if **both** control qubits are 1. Applied to `|110⟩` (controls=1,1; target=0), what is the output?

A. |110⟩
B. |111⟩
C. |100⟩
D. |011⟩

<details>
<summary>Answer</summary>

**B — |111⟩.** Both controls are `1`, so the target flips `0 → 1`.

</details>

---

## Module 4: Quantum Information

**29.** Bell state count. How many distinct 2-qubit Bell states are there in the standard set?

A. 2
B. 4
C. 6
D. 8

<details>
<summary>Answer</summary>

**B — 4.** `|Φ+⟩, |Φ−⟩, |Ψ+⟩, |Ψ−⟩`.

</details>

**30.** Entanglement entropy of a Bell pair. Tracing out one qubit of a Bell pair leaves the other maximally mixed, `ρ=[[0.5,0],[0,0.5]]`. What is its von Neumann entropy `S = −Tr(ρ log₂ ρ)` (in bits)?

A. 0
B. 0.5
C. 1
D. 2

<details>
<summary>Answer</summary>

**C — 1 bit.** `S = −(0.5×log₂0.5 + 0.5×log₂0.5) = −(0.5×(−1)+0.5×(−1)) = 1`. This maximal single-qubit entropy is exactly the signature of maximal entanglement with the other qubit.

</details>

**31.** Superdense coding capacity. Using 1 shared entangled pair plus sending 1 physical qubit, superdense coding transmits how many classical bits?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** Superdense coding is the "mirror image" of teleportation: pre-shared entanglement plus 1 transmitted qubit conveys 2 classical bits (one of 4 Bell-basis-encoded messages).

</details>

**32.** BB84 basis-matching rate. Alice and Bob each independently pick 1 of 2 bases per qubit. What fraction of sent qubits have matching bases, on average?

A. 1/4
B. 1/2
C. 3/4
D. 1

<details>
<summary>Answer</summary>

**B — 1/2.** Each party picks independently from 2 equally-likely bases; the probability both pick the same one is `1/2`.

</details>

**33.** BB84 raw key length. Alice sends 2,000 qubits. Using the ~50% basis-matching rate (MCQ 32), approximately how many raw key bits remain after sifting?

A. 500
B. 1,000
C. 1,500
D. 2,000

<details>
<summary>Answer</summary>

**B — 1,000.** `2,000 × 0.5 = 1,000`.

</details>

**34.** Channel fidelity over multiple qubits. A channel has 95% fidelity per qubit (independent). Transmitting 3 qubits, what is the probability all 3 survive uncorrupted?

A. 85.0%
B. 85.7%
C. 90.25%
D. 95%

<details>
<summary>Answer</summary>

**B — 85.7%.** `0.95³ = 0.857375 ≈ 85.7%`.

</details>

**35.** Pure-state entropy. A pure state `ρ=[[1,0],[0,0]]` (representing `|0⟩` with certainty). What is its von Neumann entropy (`0·log₂0 ≡ 0` by convention)?

A. 0
B. 0.5
C. 1
D. Undefined

<details>
<summary>Answer</summary>

**A — 0.** `S = −(1×log₂1 + 0) = −(1×0) = 0`. Every pure state has zero entropy — contrast with the maximally mixed state's entropy of `1` bit in MCQ 30.

</details>

**36.** BB84 eavesdropper detection. An intercept-resend attack introduces a detectable error with 25% probability per intercepted qubit. If Alice and Bob compare 40 sifted bits and an eavesdropper intercepted all qubits, approximately how many errors would they expect to find?

A. 5
B. 10
C. 20
D. 40

<details>
<summary>Answer</summary>

**B — 10.** `40 × 0.25 = 10` expected errors — this detectable error rate is exactly how BB84 reveals the presence of an eavesdropper.

</details>

**37.** Teleportation correction operations. The sender's Bell measurement produces 2 classical bits. How many distinct correction operations can the receiver choose among, based on those 2 bits?

A. 2
B. 3
C. 4
D. 8

<details>
<summary>Answer</summary>

**C — 4.** 2 classical bits encode `2² = 4` possible outcomes, each mapped to one of 4 correction operations (`I, X, Z, XZ`).

</details>

---

## Module 5: Quantum Algorithms

**38.** Deutsch-Jozsa query counts. The algorithm determines constant-vs-balanced using how many quantum queries, versus the classical worst case of `2^(n-1)+1`?

A. Quantum: 1; classical: 2^(n-1)+1
B. Quantum: n; classical: 2ⁿ
C. Quantum: 1; classical: 2ⁿ
D. Quantum: 2; classical: 2^(n-1)

<details>
<summary>Answer</summary>

**A.** Deutsch-Jozsa needs exactly **1** quantum query regardless of `n`, versus the classical worst case of `2^(n-1)+1` queries (one more than half of all possible inputs, needed to rule out a "balanced" function in the worst arrangement).

</details>

**39.** Deutsch-Jozsa classical worst case, concretely. For `n=4` input bits, what is the classical worst-case query count (`2^(n-1)+1`)?

A. 5
B. 8
C. 9
D. 16

<details>
<summary>Answer</summary>

**C — 9.** `2³+1 = 8+1 = 9`.

</details>

**40.** Grover's optimal iteration count. Grover's algorithm finds 1 marked item among `N=1,000,000` using approximately `(π/4)√N` iterations. Approximately how many iterations is this?

A. 500
B. 785
C. 1,000
D. 3,142

<details>
<summary>Answer</summary>

**B — ≈785.** `√1,000,000 = 1,000`. `(π/4) × 1,000 ≈ 785.4`.

</details>

**41.** Grover's speedup factor. Classical brute-force search averages `N/2 = 500,000` queries for `N=1,000,000`. Compared to Grover's ~785 queries (MCQ 40), approximately what speedup factor does Grover's provide?

A. ~2×
B. ~1,000×
C. ~637×
D. ~1,273×

<details>
<summary>Answer</summary>

**C — ≈637×.** `500,000 / 785 ≈ 637`. (This is close to the canonical `√N` quadratic speedup Grover's algorithm is famous for.)

</details>

**42.** Shor's algorithm — QFT register size. Shor's algorithm uses a QFT register of roughly `2n` qubits, where `n` is the bit-length of the number being factored. For a 2048-bit RSA number, approximately how many qubits does the QFT register need?

A. 2,048
B. 4,096
C. 8,192
D. 2,048²

<details>
<summary>Answer</summary>

**B — 4,096.** `2 × 2,048 = 4,096`.

</details>

**43.** Shor's polynomial complexity, concretely. Shor's algorithm runs in roughly `O((log N)³)` time. For a 2048-bit number (`log N ≈ 2048` in bit-length terms), approximately how large is `(log N)³`?

A. ≈8.59 × 10⁹
B. ≈2.05 × 10³
C. ≈4.19 × 10⁶
D. ≈2.1 × 10¹⁹

<details>
<summary>Answer</summary>

**A — ≈8.59 × 10⁹.** `2,048³ = 8,589,934,592 ≈ 8.59×10⁹`. Though large in absolute terms, this is utterly dwarfed by the best classical factoring algorithm's sub-exponential cost for the same 2048-bit number — exactly why Shor's algorithm threatens RSA.

</details>

**44.** Simon's algorithm query complexity. Simon's algorithm needs `O(n)` quantum queries versus a classical lower bound of `Ω(2^(n/2))`. For `n=20`, approximately how many queries does each need?

A. ~20 (quantum) vs. ~1,024 (classical)
B. ~20 vs. ~20
C. ~400 vs. ~1,024
D. ~20 vs. ~1,048,576

<details>
<summary>Answer</summary>

**A.** Quantum: `O(n) ≈ 20`. Classical: `2^(n/2) = 2^10 = 1,024`.

</details>

**45.** Grover's vs. classical for a small N. For `N=64` items, compare classical worst-case search (must check every item) to Grover's `(π/4)√N`.

A. 64 (classical) vs. ~6 (Grover)
B. 64 vs. ~8
C. 32 vs. ~6
D. 64 vs. ~16

<details>
<summary>Answer</summary>

**A.** Classical worst case: `64`. Grover: `(π/4) × √64 = (π/4) × 8 ≈ 6.28 ≈ 6`.

</details>

**46.** Quantum Fourier Transform gate count. A QFT on `n` qubits uses roughly `n(n-1)/2` controlled-phase gates plus `n` Hadamard gates. For `n=10`, how many total gates?

A. 45
B. 50
C. 55
D. 100

<details>
<summary>Answer</summary>

**C — 55.** Controlled-phase gates: `10×9/2 = 45`. Hadamards: `10`. Total: `45+10 = 55`.

</details>

**47.** Quantum phase estimation precision. Using `t=8` ancilla (counting) qubits gives precision ≈ `1/2^t`. What is this precision, and how many distinct phase values can be distinguished (`2^t`)?

A. 1/256; 256 values
B. 1/256; 8 values
C. 1/8; 8 values
D. 1/128; 256 values

<details>
<summary>Answer</summary>

**A.** Precision: `1/2⁸ = 1/256`. Distinguishable values: `2⁸ = 256`.

</details>

---

## Module 6: Quantum Programming Lab

**48.** Empirical probability from shot counts. A circuit runs for 1,024 shots. Measured counts: `'00':256, '01':258, '10':252, '11':258`. What is the empirical probability of `'01'`?

A. 24%
B. 25%
C. 25.2%
D. 26%

<details>
<summary>Answer</summary>

**C — ≈25.2%.** `258 / 1,024 ≈ 0.252`. Close to the ideal `25%` for an equal superposition over 2 qubits — the small deviation is ordinary statistical (shot) noise.

</details>

**49.** Statevector simulator memory. A statevector simulator represents an 8-qubit circuit's full state. How many complex amplitudes must it store?

A. 16
B. 64
C. 128
D. 256

<details>
<summary>Answer</summary>

**D — 256.** `2⁸ = 256`.

</details>

**50.** Bell-state circuit size. The standard circuit preparing `|Φ+⟩` uses 1 Hadamard (on qubit 1) then 1 CNOT (control 1, target 2). How many total gates, and how many qubits does it act on?

A. 1 gate, 1 qubit
B. 2 gates, 2 qubits
C. 2 gates, 1 qubit
D. 1 gate, 2 qubits

<details>
<summary>Answer</summary>

**B — 2 gates, 2 qubits.**

</details>

**51.** Grover circuit gate-block count. For `N=16` items, `(π/4)√16 ≈ 3.14 → 3` iterations (rounded). Each iteration applies 1 oracle call + 1 diffusion call. How many total oracle+diffusion blocks does the full circuit use?

A. 3
B. 4
C. 6
D. 9

<details>
<summary>Answer</summary>

**C — 6.** `3 iterations × 2 blocks/iteration = 6`.

</details>

**52.** Quantum random number generator — expected outcome counts. A 4-qubit QRNG applies Hadamard to each qubit (uniform superposition over `2⁴=16` outcomes), then measures, run for 1,600 shots. Approximately how many times would each of the 16 outcomes occur (ideal uniform distribution)?

A. 40
B. 100
C. 160
D. 400

<details>
<summary>Answer</summary>

**B — 100.** `1,600 / 16 = 100`.

</details>

**53.** Circuit depth vs. gate count. A circuit has 10 total gates, but the longest sequential (critical-path) chain through it is only 4 gates long, due to parallelism across qubits. What is the circuit's "depth"?

A. 4
B. 10
C. 14
D. 40

<details>
<summary>Answer</summary>

**A — 4.** Depth is the critical-path length, not the raw gate count — it's the metric that matters for decoherence exposure time, since gates on different qubits running in parallel don't add to it.

</details>

---

## Module 7: Hardware and Error Correction

**54.** Fidelity accumulation over a gate sequence. A gate has 99.9% fidelity (0.1% error), applied 50 times in sequence (independent errors). What is the probability all 50 apply with no error?

A. 90.0%
B. 95.1%
C. 99.0%
D. 99.9%

<details>
<summary>Answer</summary>

**B — ≈95.1%.** `0.999⁵⁰ ≈ 0.9512 ≈ 95.1%`. Even a tiny per-gate error rate compounds significantly over many gates — exactly the motivation for error correction (Module 7's core topic).

</details>

**55.** Logical vs. physical qubits (surface code estimate). A surface-code logical qubit needs roughly 1,000 physical qubits at a commonly cited near-term estimate. How many physical qubits would a 100-logical-qubit machine need?

A. 1,000
B. 10,000
C. 100,000
D. 1,000,000

<details>
<summary>Answer</summary>

**C — 100,000.** `100 × 1,000 = 100,000`.

</details>

**56.** Coherence budget. A qubit has `T2 = 100 μs`; each gate takes `50 ns = 0.05 μs`. Approximately how many gates can be performed before decoherence becomes a serious problem (`T2 / gate time`)?

A. 200
B. 2,000
C. 20,000
D. 100,000

<details>
<summary>Answer</summary>

**B — 2,000.** `100 / 0.05 = 2,000`.

</details>

**57.** Decoherence decay probability. With `T1 = 50 μs` and `P(coherent at t) ≈ e^(−t/T1)`, what is the probability of still being coherent at `t = T1` exactly (i.e., `t=50 μs`)?

A. 13.5%
B. 36.8%
C. 50%
D. 63.2%

<details>
<summary>Answer</summary>

**B — 36.8%.** `e^(−1) ≈ 0.368`. This `e⁻¹` value at `t=T1` is the defining numeric property of exponential decay — it's where `T1` and `T2` get their name as "characteristic times."

</details>

**58.** Error-correction threshold margin. A code's error-correction threshold is 1% (works if per-gate error stays below that). A platform measures 0.3% per-gate error. Is it below threshold, and by what margin?

A. Below threshold, by 0.7 percentage points
B. Above threshold, by 0.7 percentage points
C. Below threshold, by 0.3 percentage points
D. Exactly at threshold

<details>
<summary>Answer</summary>

**A.** `0.3% < 1%` — below threshold (good). Margin: `1% − 0.3% = 0.7` percentage points.

</details>

**59.** Circuit-level success probability. A 50-qubit circuit with 99.9% per-gate fidelity runs 200 total gate operations. What is its approximate overall success probability?

A. 75%
B. 81.9%
C. 90%
D. 95%

<details>
<summary>Answer</summary>

**B — ≈81.9%.** `0.999²⁰⁰ ≈ 0.8186 ≈ 81.9%`.

</details>

**60.** Gate-time comparison across hardware platforms. A trapped-ion gate takes 10 μs; a superconducting gate takes 30 ns. What is the ratio of trapped-ion to superconducting gate time?

A. ~33×
B. ~100×
C. ~333×
D. ~1,000×

<details>
<summary>Answer</summary>

**C — ≈333×.** `10,000 ns / 30 ns ≈ 333`.

</details>

**61.** Noise mitigation via averaging. Averaging `k` independent noisy runs reduces standard error by a factor of `√k`. For `k=5` runs, what is the reduction factor?

A. ~1.5×
B. ~2.0×
C. ~2.24×
D. ~5×

<details>
<summary>Answer</summary>

**C — ≈2.24×.** `√5 ≈ 2.236`.

</details>

---

## Module 8: Applications and Outlook

**62.** Post-quantum key size comparison. A post-quantum lattice-based key of 3,168 bytes is roughly equivalent in security to RSA-2048 (2,048 bits). How many bits is the lattice-based key, and how does it compare to RSA-2048?

A. 25,344 bits; ~12.4× larger
B. 3,168 bits; ~1.5× larger
C. 25,344 bits; ~2× larger
D. 3,168 bits; ~12.4× smaller

<details>
<summary>Answer</summary>

**A.** `3,168 bytes × 8 = 25,344` bits. `25,344 / 2,048 ≈ 12.4×` larger — illustrating the real-world key-size cost of post-quantum security.

</details>

**63.** QAOA parameter count. A QAOA circuit uses `p=5` layers, each with 2 tunable parameters (`γ, β`). How many total tunable parameters?

A. 5
B. 7
C. 10
D. 25

<details>
<summary>Answer</summary>

**C — 10.** `5 × 2 = 10`.

</details>

**64.** Amplitude encoding qubit count. A quantum ML model amplitude-encodes 16 classical features (an `n`-qubit state has `2ⁿ` amplitudes). How many qubits are needed?

A. 2
B. 4
C. 8
D. 16

<details>
<summary>Answer</summary>

**B — 4.** `log₂16 = 4`. This exponential compression (vs. the 16 qubits a naive 1-feature-per-qubit encoding would need) is the core appeal of amplitude encoding for quantum machine learning.

</details>

**65.** Quantum chemistry — classical simulation cost. Simulating a molecule with `n=50` spin-orbitals classically requires a Hilbert space of dimension `2ⁿ`. Approximately how large is this?

A. ≈2⁵⁰ ≈ 1.13 × 10¹⁵
B. ≈2⁵⁰ ≈ 1.13 × 10¹⁰
C. ≈50² = 2,500
D. ≈2×50 = 100

<details>
<summary>Answer</summary>

**A — ≈1.13 × 10¹⁵.** `2⁵⁰ ≈ 1,125,899,906,842,624`. This intractable scaling for even a modest molecule is precisely why quantum simulation (rather than classical simulation) is one of quantum computing's most anticipated applications.

</details>

**66.** Heisenberg limit vs. standard quantum limit. With `N=100` entangled sensing qubits, Heisenberg-limited precision scales as `1/N`; the classical/standard quantum limit scales as `1/√N`. Compare each scaling's improvement factor over a single probe (`N=1`).

A. Heisenberg: 100× better; standard: 10× better
B. Heisenberg: 10× better; standard: 100× better
C. Both 100× better
D. Both 10× better

<details>
<summary>Answer</summary>

**A.** Heisenberg: `1/N = 1/100`, a `100×` improvement over `N=1`. Standard quantum limit: `1/√N = 1/10`, only a `10×` improvement. This quadratic advantage (`100×` vs `10×`) is the central promise of quantum-enhanced sensing.

</details>
