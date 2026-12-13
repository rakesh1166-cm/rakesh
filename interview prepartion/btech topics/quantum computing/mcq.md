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

**A — |z|² = 25, |z| = 5.** The magnitude of a complex number `z = a+bi` is its distance from the origin in the complex plane, computed the same way as a 2D vector length (Pythagorean theorem); this quantity underlies the Born rule for probability amplitudes.

Formula: `|z|² = a² + b²`, `|z| = √(|z|²)`

| Term | Value |
|---|---|
| a² = 3² | 9 |
| b² = 4² | 16 |
| Sum = \|z\|² | 25 |
| \|z\| = √25 | 5 |

Final answer: `|z|² = 25`, `|z| = 5` → **A**.

</details>

**2.** Normalization check. A qubit state is `|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩`. What is the sum of the squared magnitudes of its two amplitudes?

A. 0.5
B. 1
C. √2
D. 2

<details>
<summary>Answer</summary>

**B — 1.** Normalization requires that the sum of squared amplitude magnitudes of a quantum state equal exactly 1, since each squared amplitude is a measurement probability and all outcome probabilities must sum to 1 (Born rule).

Formula: `P(0) + P(1) = |α|² + |β|²`

Step 1 → `|1/√2|² = 1/2`
Step 2 → `|1/√2|² = 1/2`
Result → `1/2 + 1/2 = 1`

Final answer: sum = **1** — the state is validly normalized → **B**.

</details>

**3.** Finding a normalization constant. An un-normalized state is `2|0⟩ + 3|1⟩` (real coefficients). What constant `N` must multiply it so `N²(2²+3²) = 1`?

A. 1/√5
B. 1/√9
C. 1/√13
D. 1/13

<details>
<summary>Answer</summary>

**C — 1/√13.** Any un-normalized state can be rescaled into a valid quantum state by dividing by its norm, so the squared amplitudes sum to 1; finding `N` is the standard normalization procedure applied before using a state.

Formula: `N² (c₁² + c₂²) = 1` → `N = 1/√(c₁²+c₂²)`

| Term | Value |
|---|---|
| c₁² = 2² | 4 |
| c₂² = 3² | 9 |
| Sum | 13 |
| N = 1/√13 | ≈0.277 |

Final answer: `N = 1/√13` → **C**.

</details>

**4.** Inner product. Compute `⟨φ|ψ⟩` for `|φ⟩ = (1,0)` and `|ψ⟩ = (1/√2, 1/√2)` (real vectors, standard dot product).

A. 0
B. 1/√2
C. 1
D. √2

<details>
<summary>Answer</summary>

**B — 1/√2.** The inner product `⟨φ|ψ⟩` measures the overlap between two quantum states; for real vectors it's the ordinary dot product, and its squared magnitude gives the transition/measurement probability between the two states.

Formula: `⟨φ|ψ⟩ = Σᵢ φᵢ*ψᵢ`

Step 1 → `1×(1/√2) = 1/√2`
Step 2 → `0×(1/√2) = 0`
Result → `1/√2 + 0 = 1/√2 ≈ 0.707`

Final answer: `⟨φ|ψ⟩ = 1/√2` → **B**.

</details>

**5.** Orthogonality. Compute `⟨0|1⟩` for `|0⟩ = (1,0)` and `|1⟩ = (0,1)`. Are they orthogonal?

A. 0 — orthogonal
B. 1 — not orthogonal
C. 0.5 — not orthogonal
D. −1 — orthogonal

<details>
<summary>Answer</summary>

**A — 0, orthogonal.** Two states are orthogonal exactly when their inner product is zero; orthogonal basis states represent perfectly distinguishable measurement outcomes.

Formula: `⟨0|1⟩ = Σᵢ (0ᵢ)*(1ᵢ)`

Step 1 → `1×0 = 0`
Step 2 → `0×1 = 0`
Result → `0 + 0 = 0`

Final answer: `⟨0|1⟩ = 0` — the states are orthogonal → **A**.

</details>

**6.** Matrix application — Pauli-X on |0⟩. Apply `X = [[0,1],[1,0]]` to `|0⟩ = (1,0)ᵀ`. What is the result?

A. (1, 0)
B. (0, 1)
C. (1, 1)
D. (0, 0)

<details>
<summary>Answer</summary>

**B — (0,1), i.e. |1⟩.** Pauli-X is the quantum analogue of a classical NOT gate: it swaps the amplitudes of `|0⟩` and `|1⟩` via matrix-vector multiplication.

Formula: `X|ψ⟩`, where `X = [[0,1],[1,0]]`

| Output component | Computation | Value |
|---|---|---|
| Row 1 | 0×1 + 1×0 | 0 |
| Row 2 | 1×1 + 0×0 | 1 |

Final answer: `X|0⟩ = (0,1) = |1⟩` → **B**.

</details>

**7.** Eigenvalues of Pauli-Z. `Z = [[1,0],[0,-1]]`. What are its eigenvalues, and which basis state corresponds to eigenvalue −1?

A. {+1,−1}; −1 corresponds to |1⟩
B. {+1,−1}; −1 corresponds to |0⟩
C. {0,1}; doesn't apply
D. {+1,+1}; degenerate

<details>
<summary>Answer</summary>

**A.** For a diagonal matrix, the eigenvalues are just the diagonal entries, and the eigenvectors are the standard basis vectors; Pauli-Z's eigenstates `|0⟩` and `|1⟩` are the basis typically used for computational measurement.

Formula: diagonal matrix `Z = [[λ₁,0],[0,λ₂]]` has eigenvalues `λ₁, λ₂` with eigenvectors `(1,0)` and `(0,1)`

| Eigenvalue | Eigenvector |
|---|---|
| +1 | (1,0) = \|0⟩ |
| −1 | (0,1) = \|1⟩ |

Final answer: eigenvalues `{+1,−1}`; `−1` corresponds to `|1⟩` → **A**.

</details>

**8.** Unitary operators preserve norm. A matrix `U` satisfies `U†U = I`. Applied to a normalized state (sum of squared amplitude magnitudes `= 1`), what is the sum of squared magnitudes of the output?

A. 0
B. 0.5
C. 1
D. Depends on U

<details>
<summary>Answer</summary>

**C — 1.** Unitary matrices satisfy `U†U = I`, which means they preserve inner products — including a state's own norm — so any valid (unitary) quantum gate conserves total probability.

Formula: `⟨ψ|U†U|ψ⟩ = ⟨ψ|I|ψ⟩ = ⟨ψ|ψ⟩`

Step 1 → input norm `⟨ψ|ψ⟩ = 1` (given, normalized)
Step 2 → `U†U = I` (unitarity condition)
Result → output norm `= 1`

Final answer: sum of squared magnitudes after `U` = **1** → **C**.

</details>

**9.** Tensor product dimension. A single qubit's state space has dimension 2. What is the dimension of the combined state space for 3 qubits?

A. 6
B. 8
C. 9
D. 27

<details>
<summary>Answer</summary>

**B — 8.** Combining independent qubits is done via the tensor product, and tensor-product dimensions multiply rather than add — this exponential growth is exactly why classical simulation of many qubits becomes intractable.

Formula: `dim = 2ⁿ` for `n` qubits

Step 1 → qubit 1: dimension 2
Step 2 → qubit 2: dimension 2 → running product 2×2 = 4
Step 3 → qubit 3: dimension 2 → running product 4×2 = 8

Final answer: `2³ = 8` → **B**.

</details>

**10.** Tensor product construction. Compute `|0⟩ ⊗ |1⟩`, where `|0⟩=(1,0)` and `|1⟩=(0,1)`.

A. (0, 1, 0, 0)
B. (1, 0, 0, 1)
C. (0, 0, 1, 0)
D. (1, 1, 0, 0)

<details>
<summary>Answer</summary>

**A — (0,1,0,0).** The tensor product combines two qubit vectors into a 4-dimensional joint vector by multiplying every component of the first by every component of the second, in a fixed ordering; the result is the joint basis state `|01⟩`.

Formula: `(a,b) ⊗ (c,d) = (ac, ad, bc, bd)`

| Component | Computation | Value |
|---|---|---|
| 1 | 1×0 | 0 |
| 2 | 1×1 | 1 |
| 3 | 0×0 | 0 |
| 4 | 0×1 | 0 |

Final answer: `|0⟩⊗|1⟩ = (0,1,0,0) = |01⟩` → **A**.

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

**A.** The Born rule says the probability of measuring a basis outcome equals the squared magnitude of its amplitude; this is the fundamental link between the abstract quantum state and observable measurement statistics.

Formula: `P(0) = |α|²`, `P(1) = |β|²` for `|ψ⟩ = α|0⟩ + β|1⟩`

| Outcome | Amplitude | Probability |
|---|---|---|
| 0 | 3/5 | (3/5)² = 9/25 = 0.36 |
| 1 | 4/5 | (4/5)² = 16/25 = 0.64 |

Final answer: `P(0) = 0.36`, `P(1) = 0.64` (sums to 1 ✓) → **A**.

</details>

**12.** Collapse and immediate re-measurement. After measuring the qubit from MCQ 11 and getting `|0⟩`, what is the probability of getting `|0⟩` again on an **immediate** repeat measurement in the same basis?

A. 0.36
B. 0.6
C. 1
D. 0.64

<details>
<summary>Answer</summary>

**C — 1.** Measurement is not passive observation — it physically collapses the quantum state onto the observed eigenstate. Once collapsed, the state is no longer a superposition, so re-measuring in the same basis with no intervening evolution must reproduce the same result.

Formula: post-measurement state `|ψ'⟩ = |0⟩` exactly, so `P(0 again) = |⟨0|0⟩|²`

Step 1 → state collapses to `|0⟩` after first measurement
Step 2 → `⟨0|0⟩ = 1`
Result → `P = 1² = 1`

Final answer: probability of `|0⟩` again = **1** → **C**.

</details>

**13.** Mixed-state measurement probability. A mixed state has `ρ = [[0.7, 0], [0, 0.3]]` (diagonal, a classical mixture). What is the probability of measuring `|0⟩`?

A. 0.3
B. 0.5
C. 0.7
D. 1

<details>
<summary>Answer</summary>

**C — 0.7.** A diagonal density matrix represents a classical probabilistic mixture of basis states (no coherence/off-diagonal terms), so its diagonal entries are directly the measurement probabilities — no Born-rule squaring is needed since these are already probabilities, not amplitudes.

Formula: `P(i) = ρᵢᵢ` for diagonal `ρ`

| Basis state | Diagonal entry ρᵢᵢ |
|---|---|
| \|0⟩ | 0.7 |
| \|1⟩ | 0.3 |

Final answer: `P(0) = 0.7` → **C**.

</details>

**14.** Density matrix trace constraint. `ρ = [[0.7, 0.2i], [−0.2i, x]]`. Since `Tr(ρ)` must equal 1 for a valid density matrix, what is `x`?

A. 0.2
B. 0.3
C. 0.5
D. 0.7

<details>
<summary>Answer</summary>

**B — 0.3.** Every valid density matrix must have trace 1 (total probability = 1); the trace is the sum of diagonal entries, and off-diagonal (coherence) terms don't factor into it.

Formula: `Tr(ρ) = ρ₁₁ + ρ₂₂ = 1`

Step 1 → `0.7 + x = 1`
Result → `x = 1 − 0.7 = 0.3`

Final answer: `x = 0.3` → **B**.

</details>

**15.** Bell-state correlation. `|Φ+⟩ = (1/√2)(|00⟩+|11⟩)`. Alice measures her qubit and gets `0`. What is the probability Bob's qubit, measured afterward, is also `0`?

A. 0
B. 0.5
C. 1
D. 0.25

<details>
<summary>Answer</summary>

**C — 1.** In the Bell state `|Φ+⟩`, the two qubits' outcomes are perfectly correlated: measuring one instantly determines the other's outcome (in the same basis), because the joint state only contains the `|00⟩` and `|11⟩` terms — there is no `|01⟩` or `|10⟩` component at all. This perfect correlation, with no classical signal exchanged, is the defining feature of entanglement.

Formula: `|Φ+⟩ = (1/√2)(|00⟩+|11⟩)` → after Alice measures `0`, the state collapses to `|00⟩`

Step 1 → Alice measures `0` → joint state collapses to `|00⟩` (the `|11⟩` branch is eliminated)
Step 2 → Bob's qubit, now in `|0⟩`, is deterministic
Result → `P(Bob = 0) = 1`

Final answer: **1** → **C**.

</details>

**16.** Interference — constructive vs. destructive. Two paths each contribute amplitude `1/2` to the same outcome. What is the resulting probability if they interfere **constructively** (same sign), versus **destructively** (opposite sign)?

A. 1 and 0
B. 0.5 and 0.5
C. 0.25 and 0.25
D. 1 and 0.5

<details>
<summary>Answer</summary>

**A.** Quantum amplitudes (not probabilities) add when two paths lead to the same outcome; this interference can be constructive (amplitudes reinforce) or destructive (amplitudes cancel), and only after summing the amplitudes do you square to get the probability — this is the resource every quantum algorithm in Module 5 exploits.

Formula: `P = |amplitude₁ + amplitude₂|²`

| Case | Amplitude sum | Probability |
|---|---|---|
| Constructive | 1/2 + 1/2 = 1 | 1² = 1 |
| Destructive | 1/2 − 1/2 = 0 | 0² = 0 |

Final answer: constructive → **1** (certainty); destructive → **0** (never) → **A**.

</details>

**17.** No-cloning — what measurement-based "cloning" actually preserves. If a naive protocol tried to clone a qubit by measuring it (collapsing any superposition) and preparing a new qubit in the observed basis state, for how many of all possible input states would this faithfully reproduce the original?

A. Only the 2 basis states themselves; general superpositions are destroyed
B. All states — measurement is lossless
C. Exactly half, on average
D. None, not even the basis states

<details>
<summary>Answer</summary>

**A.** The no-cloning theorem says no process can create an identical copy of an arbitrary unknown quantum state. A measurement-based "clone" attempt only works by accident when the input is already a basis state, because measurement irreversibly collapses genuine superpositions, destroying the amplitude/phase information needed to reproduce them.

Formula: n/a (conceptual) — consider input `|ψ⟩ = α|0⟩ + β|1⟩` measured and re-prepared as the observed basis state.

Step 1 → if `|ψ⟩ = |0⟩` or `|1⟩` exactly → measurement outcome matches input → faithfully reproduced
Step 2 → if `|ψ⟩` is any genuine superposition (α, β both nonzero) → measurement collapses it, superposition info is lost → not reproduced

Final answer: faithful reproduction only for the **2 basis states**; general superpositions are destroyed → **A**.

</details>

**18.** Teleportation — classical bits required. Teleporting 1 qubit's state (using 1 pre-shared Bell pair) requires communicating how many classical bits from sender to receiver?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** Quantum teleportation moves a qubit's unknown state using a pre-shared Bell pair plus classical communication. The sender performs a Bell-basis measurement on their two qubits, which has 4 possible outcomes; conveying "which of 4" to the receiver requires exactly 2 classical bits.

Formula: classical bits needed `= log₂(number of Bell-measurement outcomes)`

Step 1 → Bell-basis measurement has `4` possible outcomes
Step 2 → `log₂4 = 2` bits needed to specify the outcome
Result → receiver applies 1 of 4 corrections (`I, X, Z, XZ`) based on those 2 bits

Final answer: **2** classical bits → **B**.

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

**D — 32.** An `n`-qubit register's state vector has `2ⁿ` complex amplitudes because qubits combine via the tensor product; this exponential scaling is both the source of quantum computing's power and the obstacle to classical simulation.

Formula: `dim = 2ⁿ`

Step 1 → `n = 5`
Result → `2⁵ = 32`

Final answer: **32** → **D**.

</details>

**20.** Hadamard on |0⟩. Apply `H = (1/√2)[[1,1],[1,-1]]` to `|0⟩=(1,0)ᵀ`. What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (1, 0)
D. (0, 1)

<details>
<summary>Answer</summary>

**A.** The Hadamard gate turns a definite basis state into an equal superposition, which is the standard way to prepare the "coin flip" state used at the start of most quantum algorithms.

Formula: `H|ψ⟩`, where `H = (1/√2)[[1,1],[1,-1]]`

| Output component | Computation | Value |
|---|---|---|
| Row 1 | (1/√2)(1×1 + 1×0) | 1/√2 |
| Row 2 | (1/√2)(1×1 + (−1)×0) | 1/√2 |

Final answer: `H|0⟩ = (1/√2, 1/√2) = |+⟩` → **A**.

</details>

**21.** Hadamard on |1⟩. Apply `H` to `|1⟩=(0,1)ᵀ`. What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (0, 1)
D. (1, 0)

<details>
<summary>Answer</summary>

**B — (1/√2, −1/√2), the state |−⟩.** Applying H to |1⟩ also produces an equal-magnitude superposition, but with a relative minus sign between the two components — this phase difference is what distinguishes |−⟩ from |+⟩, even though measurement probabilities for both outcomes are identical (50/50).

Formula: `H|ψ⟩`, where `H = (1/√2)[[1,1],[1,-1]]`

| Output component | Computation | Value |
|---|---|---|
| Row 1 | (1/√2)(1×0 + 1×1) | 1/√2 |
| Row 2 | (1/√2)(1×0 + (−1)×1) | −1/√2 |

Final answer: `H|1⟩ = (1/√2, −1/√2) = |−⟩` → **B**.

</details>

**22.** Hadamard applied twice. Applying `H` twice in succession to `|0⟩` (i.e., `H(H|0⟩)`) returns what state?

A. (1, 0)
B. (0, 1)
C. (1/√2, 1/√2)
D. (0, 0)

<details>
<summary>Answer</summary>

**A — (1,0), i.e. back to |0⟩.** The Hadamard gate is both unitary and self-inverse (`H² = I`), so applying it twice undoes its own effect — a property frequently exploited in circuit simplification.

Formula: `H(H|ψ⟩) = H²|ψ⟩ = I|ψ⟩ = |ψ⟩`

Step 1 → `H|0⟩ = (1/√2, 1/√2)`
Step 2 → `H(1/√2, 1/√2) = (1, 0)` (apply H again)
Result → back to `|0⟩`

Final answer: **(1,0) = |0⟩** → **A**.

</details>

**23.** Pauli-Z on a superposition. Apply `Z = [[1,0],[0,-1]]` to `(1/√2, 1/√2)` (the `|+⟩` state). What is the result?

A. (1/√2, 1/√2)
B. (1/√2, −1/√2)
C. (−1/√2, 1/√2)
D. (1, 0)

<details>
<summary>Answer</summary>

**B.** Pauli-Z leaves `|0⟩` unchanged but flips the sign (phase) of the `|1⟩` component; applied to an equal superposition it therefore converts `|+⟩` into `|−⟩` without changing measurement probabilities in the computational basis.

Formula: `Z|ψ⟩`, where `Z = [[1,0],[0,-1]]`

| Output component | Computation | Value |
|---|---|---|
| Row 1 | 1×(1/√2) + 0 | 1/√2 |
| Row 2 | 0 + (−1)×(1/√2) | −1/√2 |

Final answer: `Z|+⟩ = (1/√2, −1/√2) = |−⟩` → **B**.

</details>

**24.** CNOT trace — control = 1. A CNOT gate (control = qubit 1, target = qubit 2) acts on `|10⟩`. What is the output?

A. |00⟩
B. |01⟩
C. |10⟩
D. |11⟩

<details>
<summary>Answer</summary>

**D — |11⟩.** CNOT flips the target qubit if and only if the control qubit is `1`; this conditional-flip behavior is what creates entanglement when the control is in superposition.

Formula: `target → target ⊕ control` (XOR)

Step 1 → control = 1, target = 0
Result → target becomes `0 ⊕ 1 = 1` → `|11⟩`

Final answer: **|11⟩** → **D**.

</details>

**25.** CNOT trace — control = 0. The same CNOT acts on `|00⟩`. What is the output?

A. |00⟩
B. |01⟩
C. |10⟩
D. |11⟩

<details>
<summary>Answer</summary>

**A — |00⟩, unchanged.** When the control qubit is `0`, CNOT performs no action on the target — the conditional flip never triggers.

Formula: `target → target ⊕ control`

Step 1 → control = 0, target = 0
Result → target stays `0 ⊕ 0 = 0` → `|00⟩`

Final answer: **|00⟩** → **A**.

</details>

**26.** Bloch sphere angles for |+⟩. Using `|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ)sin(θ/2)|1⟩`, what `(θ, φ)` describes `|+⟩ = (1/√2)(|0⟩+|1⟩)`?

A. θ=90°, φ=0°
B. θ=0°, φ=0°
C. θ=90°, φ=90°
D. θ=180°, φ=0°

<details>
<summary>Answer</summary>

**A.** Every single-qubit pure state can be written as a point on the Bloch sphere using two angles `(θ,φ)`; `θ` sets the balance between `|0⟩` and `|1⟩` amplitudes, and `φ` sets the relative phase between them.

Formula: `|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ)sin(θ/2)|1⟩`

Step 1 → `cos(θ/2) = 1/√2` → `θ/2 = 45°` → `θ = 90°`
Step 2 → the `|1⟩` coefficient `1/√2` is real and positive (no imaginary phase factor) → `φ = 0°`

Final answer: `θ = 90°, φ = 0°` (equator, +x-axis) → **A**.

</details>

**27.** Circuit gate count. A circuit applies: H to qubit 1, H to qubit 2, CNOT(1→2), then Z to qubit 1. How many total gate operations does this contain?

A. 3
B. 4
C. 5
D. 6

<details>
<summary>Answer</summary>

**B — 4.** Circuit "size" in simple gate-counting terms is just the total number of gate operations listed, regardless of which qubits they act on or whether they run in parallel.

Formula: total gates = count of each listed operation

| Gate | Target |
|---|---|
| H | qubit 1 |
| H | qubit 2 |
| CNOT | 1→2 |
| Z | qubit 1 |

Final answer: **4** total gate operations → **B**.

</details>

**28.** Toffoli (CCNOT) trace. The Toffoli gate flips the target only if **both** control qubits are 1. Applied to `|110⟩` (controls=1,1; target=0), what is the output?

A. |110⟩
B. |111⟩
C. |100⟩
D. |011⟩

<details>
<summary>Answer</summary>

**B — |111⟩.** The Toffoli (CCNOT) gate flips its target only when both control qubits are `1`, making it a universal classical-reversible building block (e.g., for implementing AND logic reversibly).

Formula: `target → target ⊕ (control₁ AND control₂)`

Step 1 → control₁ = 1, control₂ = 1 → AND = 1
Step 2 → target = 0 → flips to `0 ⊕ 1 = 1`

Final answer: **|111⟩** → **B**.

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

**B — 4.** The Bell states form a maximally-entangled orthonormal basis for two qubits, generated from the four computational basis states by applying H and CNOT with different sign/XOR conventions.

Formula: Bell basis = `{|Φ+⟩, |Φ−⟩, |Ψ+⟩, |Ψ−⟩}`

Step 1 → 2 qubits → 4 computational basis states
Step 2 → each maps to exactly one Bell state under the standard Bell-basis transformation

Final answer: **4** distinct Bell states → **B**.

</details>

**30.** Entanglement entropy of a Bell pair. Tracing out one qubit of a Bell pair leaves the other maximally mixed, `ρ=[[0.5,0],[0,0.5]]`. What is its von Neumann entropy `S = −Tr(ρ log₂ ρ)` (in bits)?

A. 0
B. 0.5
C. 1
D. 2

<details>
<summary>Answer</summary>

**C — 1 bit.** Von Neumann entropy measures how mixed (vs. pure) a quantum state is; tracing out one half of a maximally entangled pair leaves the other half maximally mixed, giving the maximum possible single-qubit entropy — this is the signature of maximal entanglement with the other qubit.

Formula: `S = −Tr(ρ log₂ρ) = −Σᵢ λᵢ log₂λᵢ` (λᵢ = eigenvalues of ρ)

| Eigenvalue λ | λ log₂λ |
|---|---|
| 0.5 | 0.5 × (−1) = −0.5 |
| 0.5 | 0.5 × (−1) = −0.5 |
| Sum | −1 |

Final answer: `S = −(−1) = 1` bit → **C**.

</details>

**31.** Superdense coding capacity. Using 1 shared entangled pair plus sending 1 physical qubit, superdense coding transmits how many classical bits?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** Superdense coding is the mirror-image protocol to teleportation: instead of using entanglement + 2 classical bits to send 1 qubit's state, it uses entanglement + 1 physical qubit to send 2 classical bits, by encoding one of 4 Bell-basis messages.

Formula: classical bits conveyed `= log₂(number of distinguishable Bell-encoded messages) = log₂4`

Step 1 → sender encodes 1 of 4 messages onto their half of the shared pair (using `I, X, Z,` or `XZ`)
Step 2 → sends that 1 physical qubit; receiver does a joint Bell measurement to read out which of 4

Final answer: **2** classical bits per 1 transmitted qubit → **B**.

</details>

**32.** BB84 basis-matching rate. Alice and Bob each independently pick 1 of 2 bases per qubit. What fraction of sent qubits have matching bases, on average?

A. 1/4
B. 1/2
C. 3/4
D. 1

<details>
<summary>Answer</summary>

**B — 1/2.** In BB84, each party independently and randomly picks one of two conjugate measurement bases per qubit; since the choices are independent, the probability they coincidentally match follows directly from 2 equally likely options.

Formula: `P(match) = 1 / (number of bases)`

Step 1 → Alice picks 1 of 2 bases (50/50)
Step 2 → Bob independently picks 1 of 2 bases (50/50); probability it matches Alice's = 1/2

Final answer: **1/2** of qubits have matching bases → **B**.

</details>

**33.** BB84 raw key length. Alice sends 2,000 qubits. Using the ~50% basis-matching rate (MCQ 32), approximately how many raw key bits remain after sifting?

A. 500
B. 1,000
C. 1,500
D. 2,000

<details>
<summary>Answer</summary>

**B — 1,000.** After the quantum transmission phase, Alice and Bob publicly compare (but don't reveal) their basis choices and discard ("sift") qubits where the bases didn't match, keeping only the matching fraction as raw key material.

Formula: `raw key length ≈ (qubits sent) × P(basis match)`

Step 1 → qubits sent = 2,000
Step 2 → matching fraction ≈ 0.5 (from MCQ 32)
Result → `2,000 × 0.5 = 1,000`

Final answer: **≈1,000** raw key bits → **B**.

</details>

**34.** Channel fidelity over multiple qubits. A channel has 95% fidelity per qubit (independent). Transmitting 3 qubits, what is the probability all 3 survive uncorrupted?

A. 85.0%
B. 85.7%
C. 90.25%
D. 95%

<details>
<summary>Answer</summary>

**B — 85.7%.** When errors on successive qubits are independent, the probability that all of them survive uncorrupted is the product of each individual survival probability — small per-qubit error rates compound multiplicatively over a sequence.

Formula: `P(all survive) = fⁿ`, where `f` = per-qubit fidelity, `n` = number of qubits

| Qubit | Cumulative fidelity |
|---|---|
| 1 | 0.95 |
| 2 | 0.95 × 0.95 = 0.9025 |
| 3 | 0.9025 × 0.95 = 0.857375 |

Final answer: `0.95³ ≈ 85.7%` → **B**.

</details>

**35.** Pure-state entropy. A pure state `ρ=[[1,0],[0,0]]` (representing `|0⟩` with certainty). What is its von Neumann entropy (`0·log₂0 ≡ 0` by convention)?

A. 0
B. 0.5
C. 1
D. Undefined

<details>
<summary>Answer</summary>

**A — 0.** A pure state has no uncertainty about which basis state it is (probability 1 for one outcome, 0 for the rest), so its von Neumann entropy — a measure of mixedness/uncertainty — is zero, in sharp contrast to the maximally mixed case (MCQ 30).

Formula: `S = −Σᵢ λᵢ log₂λᵢ` (λᵢ = eigenvalues of ρ)

| Eigenvalue λ | λ log₂λ |
|---|---|
| 1 | 1 × log₂1 = 1×0 = 0 |
| 0 | 0 (by convention) |
| Sum | 0 |

Final answer: `S = 0` → **A**.

</details>

**36.** BB84 eavesdropper detection. An intercept-resend attack introduces a detectable error with 25% probability per intercepted qubit. If Alice and Bob compare 40 sifted bits and an eavesdropper intercepted all qubits, approximately how many errors would they expect to find?

A. 5
B. 10
C. 20
D. 40

<details>
<summary>Answer</summary>

**B — 10.** An intercept-resend eavesdropping attack forces a wrong-basis measurement/re-preparation on roughly half of intercepted qubits, introducing a detectable error rate (25% here) when Alice and Bob later compare a sample of their sifted bits — this detectable disturbance is exactly how BB84 reveals the presence of an eavesdropper.

Formula: `expected errors = (bits compared) × (per-bit error probability)`

Step 1 → bits compared = 40
Step 2 → error probability per intercepted bit = 0.25
Result → `40 × 0.25 = 10`

Final answer: **≈10** expected errors → **B**.

</details>

**37.** Teleportation correction operations. The sender's Bell measurement produces 2 classical bits. How many distinct correction operations can the receiver choose among, based on those 2 bits?

A. 2
B. 3
C. 4
D. 8

<details>
<summary>Answer</summary>

**C — 4.** The 2 classical bits from the sender's Bell measurement can take on 4 distinct combinations (00, 01, 10, 11), and the receiver maps each combination to a specific Pauli correction operation.

Formula: `number of outcomes = 2^(number of classical bits) = 2²`

Step 1 → 2 classical bits
Result → `2² = 4` possible outcomes, each mapped to one of `{I, X, Z, XZ}`

Final answer: **4** correction operations → **C**.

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

**A.** The Deutsch-Jozsa algorithm exploits quantum superposition and interference to determine whether a function is constant or balanced using a single oracle query, versus the classical approach, which in the worst case must query just over half of all possible inputs to rule out a balanced function.

Formula: quantum queries `= 1` (always); classical worst case `= 2^(n-1) + 1`

| Approach | Query count |
|---|---|
| Quantum (Deutsch-Jozsa) | 1 |
| Classical (worst case) | 2^(n-1) + 1 |

Final answer: quantum = **1**, classical = **2^(n-1)+1** → **A**.

</details>

**39.** Deutsch-Jozsa classical worst case, concretely. For `n=4` input bits, what is the classical worst-case query count (`2^(n-1)+1`)?

A. 5
B. 8
C. 9
D. 16

<details>
<summary>Answer</summary>

**C — 9.** Plugging a concrete bit-length into the classical worst-case formula shows how quickly the classical query cost grows — it's exponential in `n`, while the quantum algorithm stays fixed at 1 query regardless of `n`.

Formula: `classical worst case = 2^(n-1) + 1`

Step 1 → `n = 4` → `2^(4-1) = 2³ = 8`
Result → `8 + 1 = 9`

Final answer: **9** classical queries → **C**.

</details>

**40.** Grover's optimal iteration count. Grover's algorithm finds 1 marked item among `N=1,000,000` using approximately `(π/4)√N` iterations. Approximately how many iterations is this?

A. 500
B. 785
C. 1,000
D. 3,142

<details>
<summary>Answer</summary>

**B — ≈785.** Grover's algorithm amplifies the amplitude of the marked item through repeated oracle + diffusion rotations; the optimal number of iterations scales as the square root of the search space size, giving a quadratic — not exponential — speedup.

Formula: `iterations ≈ (π/4)√N`

Step 1 → `√1,000,000 = 1,000`
Step 2 → `(π/4) × 1,000 ≈ 0.7854 × 1,000`
Result → `≈ 785.4`

Final answer: **≈785** iterations → **B**.

</details>

**41.** Grover's speedup factor. Classical brute-force search averages `N/2 = 500,000` queries for `N=1,000,000`. Compared to Grover's ~785 queries (MCQ 40), approximately what speedup factor does Grover's provide?

A. ~2×
B. ~1,000×
C. ~637×
D. ~1,273×

<details>
<summary>Answer</summary>

**C — ≈637×.** Comparing Grover's query count to the classical average query count quantifies the real-world speedup for this problem size; the ratio approaches the famous `√N` quadratic speedup as `N` grows.

Formula: `speedup = (classical average queries) / (Grover queries)`

Step 1 → classical average = `N/2 = 500,000`
Step 2 → Grover queries ≈ 785 (from MCQ 40)
Result → `500,000 / 785 ≈ 637`

Final answer: **≈637×** speedup → **C**.

</details>

**42.** Shor's algorithm — QFT register size. Shor's algorithm uses a QFT register of roughly `2n` qubits, where `n` is the bit-length of the number being factored. For a 2048-bit RSA number, approximately how many qubits does the QFT register need?

A. 2,048
B. 4,096
C. 8,192
D. 2,048²

<details>
<summary>Answer</summary>

**B — 4,096.** Shor's algorithm needs a counting register roughly twice as large (in qubits) as the bit-length of the number being factored, to give the quantum Fourier transform enough precision to extract the period reliably.

Formula: `QFT register size ≈ 2n`

Step 1 → `n = 2,048` bits
Result → `2 × 2,048 = 4,096`

Final answer: **≈4,096** qubits → **B**.

</details>

**43.** Shor's polynomial complexity, concretely. Shor's algorithm runs in roughly `O((log N)³)` time. For a 2048-bit number (`log N ≈ 2048` in bit-length terms), approximately how large is `(log N)³`?

A. ≈8.59 × 10⁹
B. ≈2.05 × 10³
C. ≈4.19 × 10⁶
D. ≈2.1 × 10¹⁹

<details>
<summary>Answer</summary>

**A — ≈8.59 × 10⁹.** Shor's runtime scaling as `O((log N)³)` — polynomial in the bit-length — is what makes it exponentially faster than the best known classical factoring algorithms, whose cost grows sub-exponentially in the bit-length instead; this gap is exactly why Shor's algorithm threatens RSA.

Formula: `time ∝ (log N)³`, with `log N ≈ 2,048` (bit-length)

Step 1 → `2,048² = 4,194,304`
Step 2 → `4,194,304 × 2,048 = 8,589,934,592`

Final answer: `(log N)³ ≈ 8.59 × 10⁹` → **A**.

</details>

**44.** Simon's algorithm query complexity. Simon's algorithm needs `O(n)` quantum queries versus a classical lower bound of `Ω(2^(n/2))`. For `n=20`, approximately how many queries does each need?

A. ~20 (quantum) vs. ~1,024 (classical)
B. ~20 vs. ~20
C. ~400 vs. ~1,024
D. ~20 vs. ~1,048,576

<details>
<summary>Answer</summary>

**A.** Simon's problem shows an exponential separation between quantum and classical query complexity: the quantum algorithm needs only a linear number of queries, while any classical algorithm needs exponentially many to find the hidden period/structure.

Formula: quantum queries `= O(n)`; classical lower bound `= Ω(2^(n/2))`

| Approach | n = 20 |
|---|---|
| Quantum, O(n) | ≈20 |
| Classical, 2^(n/2) = 2^10 | 1,024 |

Final answer: quantum ≈ **20**, classical ≈ **1,024** → **A**.

</details>

**45.** Grover's vs. classical for a small N. For `N=64` items, compare classical worst-case search (must check every item) to Grover's `(π/4)√N`.

A. 64 (classical) vs. ~6 (Grover)
B. 64 vs. ~8
C. 32 vs. ~6
D. 64 vs. ~16

<details>
<summary>Answer</summary>

**A.** For small search spaces the quadratic Grover speedup is already visible numerically: Grover needs roughly the square root of the classical worst-case query count.

Formula: classical `= N`; Grover `≈ (π/4)√N`

Step 1 → classical worst case = `64`
Step 2 → `√64 = 8`
Step 3 → `(π/4) × 8 ≈ 6.28 ≈ 6`

Final answer: classical = **64**, Grover ≈ **6** → **A**.

</details>

**46.** Quantum Fourier Transform gate count. A QFT on `n` qubits uses roughly `n(n-1)/2` controlled-phase gates plus `n` Hadamard gates. For `n=10`, how many total gates?

A. 45
B. 50
C. 55
D. 100

<details>
<summary>Answer</summary>

**C — 55.** The quantum Fourier transform circuit needs a controlled-phase gate between every pair of qubits (hence the `n(n-1)/2` combinatorial term) plus one Hadamard per qubit to create the superposition basis for each.

Formula: `total gates = n(n-1)/2 + n`

| Component | Computation | Count |
|---|---|---|
| Controlled-phase gates | 10×9/2 | 45 |
| Hadamard gates | n | 10 |
| Total | 45 + 10 | 55 |

Final answer: **55** total gates → **C**.

</details>

**47.** Quantum phase estimation precision. Using `t=8` ancilla (counting) qubits gives precision ≈ `1/2^t`. What is this precision, and how many distinct phase values can be distinguished (`2^t`)?

A. 1/256; 256 values
B. 1/256; 8 values
C. 1/8; 8 values
D. 1/128; 256 values

<details>
<summary>Answer</summary>

**A.** Quantum phase estimation uses ancilla ("counting") qubits to extract binary digits of an unknown phase; more ancilla qubits give both finer precision (smaller `1/2^t`) and more distinguishable phase values (`2^t`), trading circuit size for resolution.

Formula: precision `= 1/2^t`; distinguishable values `= 2^t`

Step 1 → `t = 8`
Step 2 → precision `= 1/2⁸ = 1/256`
Step 3 → distinguishable values `= 2⁸ = 256`

Final answer: precision **1/256**, **256** distinguishable values → **A**.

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

**C — ≈25.2%.** Real hardware (and realistic simulators) estimate probabilities empirically from a finite number of repeated circuit executions ("shots"); the empirical frequency converges to the true Born-rule probability only in the limit of many shots, so small deviations from the ideal are expected statistical noise.

Formula: `empirical P(outcome) = (shots with that outcome) / (total shots)`

Step 1 → counts for `'01'` = 258
Step 2 → total shots = 1,024
Result → `258 / 1,024 ≈ 0.252`

Final answer: **≈25.2%** (close to the ideal 25% for a uniform 2-qubit superposition — the small deviation is ordinary shot noise) → **C**.

</details>

**49.** Statevector simulator memory. A statevector simulator represents an 8-qubit circuit's full state. How many complex amplitudes must it store?

A. 16
B. 64
C. 128
D. 256

<details>
<summary>Answer</summary>

**D — 256.** A full statevector simulator must track one complex amplitude per basis state, and the number of basis states for `n` qubits is `2ⁿ` — this exponential memory requirement is the core scalability limit of classical quantum simulation.

Formula: `amplitudes stored = 2ⁿ`

Step 1 → `n = 8`
Result → `2⁸ = 256`

Final answer: **256** complex amplitudes → **D**.

</details>

**50.** Bell-state circuit size. The standard circuit preparing `|Φ+⟩` uses 1 Hadamard (on qubit 1) then 1 CNOT (control 1, target 2). How many total gates, and how many qubits does it act on?

A. 1 gate, 1 qubit
B. 2 gates, 2 qubits
C. 2 gates, 1 qubit
D. 1 gate, 2 qubits

<details>
<summary>Answer</summary>

**B — 2 gates, 2 qubits.** The canonical Bell-pair preparation circuit is minimal: one Hadamard creates superposition on the first qubit, and one CNOT then entangles it with the second — together producing `|Φ+⟩`.

Formula: gate count = number of listed operations; qubit count = number of distinct wires touched

| Gate | Acts on |
|---|---|
| H | qubit 1 |
| CNOT | qubit 1 (control), qubit 2 (target) |

Final answer: **2 gates**, acting across **2 qubits** → **B**.

</details>

**51.** Grover circuit gate-block count. For `N=16` items, `(π/4)√16 ≈ 3.14 → 3` iterations (rounded). Each iteration applies 1 oracle call + 1 diffusion call. How many total oracle+diffusion blocks does the full circuit use?

A. 3
B. 4
C. 6
D. 9

<details>
<summary>Answer</summary>

**C — 6.** Each Grover iteration consists of one oracle call (marks the target) followed by one diffusion operator (amplifies its amplitude); the total circuit size is simply the iteration count times 2 blocks per iteration.

Formula: `total blocks = iterations × 2`

Step 1 → iterations for `N=16` ≈ `(π/4)√16 ≈ 3.14 → 3` (rounded)
Step 2 → `3 × 2 = 6`

Final answer: **6** oracle+diffusion blocks → **C**.

</details>

**52.** Quantum random number generator — expected outcome counts. A 4-qubit QRNG applies Hadamard to each qubit (uniform superposition over `2⁴=16` outcomes), then measures, run for 1,600 shots. Approximately how many times would each of the 16 outcomes occur (ideal uniform distribution)?

A. 40
B. 100
C. 160
D. 400

<details>
<summary>Answer</summary>

**B — 100.** Applying Hadamard to every qubit of an all-zero register produces a perfectly uniform superposition over all `2ⁿ` basis states; over many shots, each outcome is expected to occur with equal frequency.

Formula: `expected count per outcome = total shots / number of outcomes`

Step 1 → outcomes = `2⁴ = 16`
Step 2 → shots = 1,600
Result → `1,600 / 16 = 100`

Final answer: **≈100** occurrences per outcome → **B**.

</details>

**53.** Circuit depth vs. gate count. A circuit has 10 total gates, but the longest sequential (critical-path) chain through it is only 4 gates long, due to parallelism across qubits. What is the circuit's "depth"?

A. 4
B. 10
C. 14
D. 40

<details>
<summary>Answer</summary>

**A — 4.** "Depth" counts the longest sequential chain of dependent gates (the critical path), not the raw total gate count — gates acting on different qubits in parallel don't add to it. This distinction matters because depth, not gate count, drives decoherence exposure time.

Formula: `depth = length of the longest sequential dependency chain`

Step 1 → total gates = 10 (not the relevant quantity)
Step 2 → longest sequential chain through the circuit = 4 (parallel gates on other qubits don't extend it)

Final answer: **depth = 4** → **A**.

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

**B — ≈95.1%.** Independent per-gate error probabilities compound multiplicatively across a sequence of gates, so even a very small individual error rate can produce a surprisingly large cumulative failure probability over many operations — the core motivation for error correction (Module 7's central topic).

Formula: `P(all correct) = fⁿ`, `f` = per-gate fidelity, `n` = number of gates

Step 1 → `f = 0.999`, `n = 50`
Step 2 → `0.999^50 ≈ 0.9512`

Final answer: **≈95.1%** probability all 50 gates apply error-free → **B**.

</details>

**55.** Logical vs. physical qubits (surface code estimate). A surface-code logical qubit needs roughly 1,000 physical qubits at a commonly cited near-term estimate. How many physical qubits would a 100-logical-qubit machine need?

A. 1,000
B. 10,000
C. 100,000
D. 1,000,000

<details>
<summary>Answer</summary>

**C — 100,000.** Surface-code quantum error correction encodes one noise-resilient "logical" qubit using many physical qubits working together; near-term estimates put this overhead around 1,000 physical qubits per logical qubit, which is why fault-tolerant machines need to scale to very large physical qubit counts.

Formula: `physical qubits = logical qubits × overhead per logical qubit`

Step 1 → logical qubits = 100
Step 2 → overhead ≈ 1,000 physical qubits per logical qubit
Result → `100 × 1,000 = 100,000`

Final answer: **≈100,000** physical qubits → **C**.

</details>

**56.** Coherence budget. A qubit has `T2 = 100 μs`; each gate takes `50 ns = 0.05 μs`. Approximately how many gates can be performed before decoherence becomes a serious problem (`T2 / gate time`)?

A. 200
B. 2,000
C. 20,000
D. 100,000

<details>
<summary>Answer</summary>

**B — 2,000.** `T2` is the characteristic time over which a qubit's phase coherence decays; dividing it by the time a single gate takes gives a rough budget for how many sequential gates can run before decoherence dominates.

Formula: `gate budget ≈ T2 / (gate time)`

Step 1 → `T2 = 100 μs`
Step 2 → gate time = `0.05 μs`
Result → `100 / 0.05 = 2,000`

Final answer: **≈2,000** gates → **B**.

</details>

**57.** Decoherence decay probability. With `T1 = 50 μs` and `P(coherent at t) ≈ e^(−t/T1)`, what is the probability of still being coherent at `t = T1` exactly (i.e., `t=50 μs`)?

A. 13.5%
B. 36.8%
C. 50%
D. 63.2%

<details>
<summary>Answer</summary>

**B — 36.8%.** `T1` characterizes exponential energy-relaxation decay; evaluating the decay curve exactly at `t = T1` always gives `e⁻¹`, which is why `T1` (and similarly `T2`) are defined as the time at which the surviving probability/coherence has dropped to about 36.8% — the defining numeric property of exponential decay.

Formula: `P(coherent at t) ≈ e^(−t/T1)`

Step 1 → `t = T1` → exponent `= −T1/T1 = −1`
Step 2 → `e^(−1) ≈ 0.368`

Final answer: **≈36.8%** coherent at `t = T1` → **B**.

</details>

**58.** Error-correction threshold margin. A code's error-correction threshold is 1% (works if per-gate error stays below that). A platform measures 0.3% per-gate error. Is it below threshold, and by what margin?

A. Below threshold, by 0.7 percentage points
B. Above threshold, by 0.7 percentage points
C. Below threshold, by 0.3 percentage points
D. Exactly at threshold

<details>
<summary>Answer</summary>

**A.** Error-correction threshold theorems guarantee that, below a certain per-gate error rate, adding more physical qubits/code distance can suppress logical error rates arbitrarily — so operating below threshold (and by how much) is a key hardware viability metric.

Formula: `margin = threshold − measured error rate`

Step 1 → threshold = 1%, measured = 0.3%
Step 2 → `0.3% < 1%` → below threshold
Result → `1% − 0.3% = 0.7` percentage points

Final answer: below threshold by **0.7 percentage points** → **A**.

</details>

**59.** Circuit-level success probability. A 50-qubit circuit with 99.9% per-gate fidelity runs 200 total gate operations. What is its approximate overall success probability?

A. 75%
B. 81.9%
C. 90%
D. 95%

<details>
<summary>Answer</summary>

**B — ≈81.9%.** Just as with fidelity accumulation (MCQ 54), the overall success probability of a multi-gate circuit is the per-gate fidelity raised to the power of the total gate count — larger circuits need higher per-gate fidelity to remain practically useful.

Formula: `P(success) = f^(gate count)`

Step 1 → `f = 0.999`, gates = 200
Step 2 → `0.999^200 ≈ 0.8186`

Final answer: **≈81.9%** overall success probability → **B**.

</details>

**60.** Gate-time comparison across hardware platforms. A trapped-ion gate takes 10 μs; a superconducting gate takes 30 ns. What is the ratio of trapped-ion to superconducting gate time?

A. ~33×
B. ~100×
C. ~333×
D. ~1,000×

<details>
<summary>Answer</summary>

**C — ≈333×.** Different hardware platforms have very different native gate speeds; trapped-ion gates are typically much slower than superconducting-qubit gates, though often with correspondingly higher fidelity — a key architectural trade-off.

Formula: `ratio = (trapped-ion gate time) / (superconducting gate time)`

Step 1 → convert units: `10 μs = 10,000 ns`
Step 2 → `10,000 ns / 30 ns ≈ 333`

Final answer: **≈333×** slower → **C**.

</details>

**61.** Noise mitigation via averaging. Averaging `k` independent noisy runs reduces standard error by a factor of `√k`. For `k=5` runs, what is the reduction factor?

A. ~1.5×
B. ~2.0×
C. ~2.24×
D. ~5×

<details>
<summary>Answer</summary>

**C — ≈2.24×.** Averaging independent noisy measurement runs reduces statistical (shot) noise following the standard-error-of-the-mean scaling, which improves only with the square root of the number of runs — a diminishing-returns relationship, not a linear one.

Formula: `reduction factor = √k`

Step 1 → `k = 5`
Step 2 → `√5 ≈ 2.236`

Final answer: **≈2.24×** reduction in standard error → **C**.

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

**A.** Post-quantum (lattice-based) cryptographic schemes typically need substantially larger keys than classical schemes like RSA to achieve comparable security margins against both classical and quantum attacks — a real deployment cost of the transition.

Formula: `bits = bytes × 8`; `ratio = (PQ key bits) / (RSA key bits)`

Step 1 → `3,168 bytes × 8 = 25,344` bits
Step 2 → `25,344 / 2,048 ≈ 12.4`

Final answer: **25,344 bits**, **≈12.4× larger** than RSA-2048 → **A**.

</details>

**63.** QAOA parameter count. A QAOA circuit uses `p=5` layers, each with 2 tunable parameters (`γ, β`). How many total tunable parameters?

A. 5
B. 7
C. 10
D. 25

<details>
<summary>Answer</summary>

**C — 10.** QAOA (Quantum Approximate Optimization Algorithm) alternates problem and mixing layers, each controlled by a pair of tunable angles `(γ, β)` that a classical optimizer adjusts; more layers (`p`) generally improve solution quality at the cost of more parameters to optimize.

Formula: `total parameters = p × 2`

Step 1 → `p = 5` layers
Step 2 → `5 × 2 = 10`

Final answer: **10** tunable parameters → **C**.

</details>

**64.** Amplitude encoding qubit count. A quantum ML model amplitude-encodes 16 classical features (an `n`-qubit state has `2ⁿ` amplitudes). How many qubits are needed?

A. 2
B. 4
C. 8
D. 16

<details>
<summary>Answer</summary>

**B — 4.** Amplitude encoding packs `2ⁿ` classical feature values into the amplitudes of an `n`-qubit state, giving exponential compression compared to a naive one-qubit-per-feature scheme (which would need 16 qubits here) — this compression is a core appeal of amplitude encoding for quantum machine learning.

Formula: `n = log₂(number of features)`

Step 1 → features = 16
Step 2 → `log₂16 = 4`

Final answer: **4** qubits → **B**.

</details>

**65.** Quantum chemistry — classical simulation cost. Simulating a molecule with `n=50` spin-orbitals classically requires a Hilbert space of dimension `2ⁿ`. Approximately how large is this?

A. ≈2⁵⁰ ≈ 1.13 × 10¹⁵
B. ≈2⁵⁰ ≈ 1.13 × 10¹⁰
C. ≈50² = 2,500
D. ≈2×50 = 100

<details>
<summary>Answer</summary>

**A — ≈1.13 × 10¹⁵.** Classically representing a quantum many-body system (like a molecule's electronic structure) requires storing amplitudes over its full Hilbert space, which grows exponentially with the number of spin-orbitals — a scaling wall that classical computers hit quickly, motivating quantum simulation as one of quantum computing's most anticipated applications.

Formula: `Hilbert space dimension = 2ⁿ`

Step 1 → `n = 50` spin-orbitals
Step 2 → `2^50 = 1,125,899,906,842,624`

Final answer: **≈1.13 × 10¹⁵** → **A**.

</details>

**66.** Heisenberg limit vs. standard quantum limit. With `N=100` entangled sensing qubits, Heisenberg-limited precision scales as `1/N`; the classical/standard quantum limit scales as `1/√N`. Compare each scaling's improvement factor over a single probe (`N=1`).

A. Heisenberg: 100× better; standard: 10× better
B. Heisenberg: 10× better; standard: 100× better
C. Both 100× better
D. Both 10× better

<details>
<summary>Answer</summary>

**A.** Quantum-enhanced sensing with `N` entangled probes can reach the Heisenberg limit, where precision improves as `1/N`; without entanglement, classical/standard-quantum-limit sensing only improves as `1/√N` — the gap between these two scalings is the central quantum advantage in metrology.

Formula: improvement over a single probe `= 1 / (scaling at N)`, i.e. Heisenberg `= N`, standard `= √N`

| Approach | Scaling | Improvement over N=1 |
|---|---|---|
| Heisenberg limit | 1/N | N = 100× |
| Standard quantum limit | 1/√N | √N = 10× |

Final answer: Heisenberg **100×** better, standard **10×** better → **A**.

</details>
