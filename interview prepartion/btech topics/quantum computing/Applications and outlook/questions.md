# QUANTUM COMPUTING - APPLICATIONS AND OUTLOOK - QUESTIONS

### ▾ Q19. What is post-quantum cryptography? Why is classical encryption like RSA/ECC considered at risk, and what is being done about it?

#### The risk (recap from Q14)

**Definition:** Widely used public-key cryptography (RSA, Diffie-Hellman, ECC) relies on problems (factoring, discrete log) that a large, fault-tolerant quantum computer running Shor's algorithm could solve efficiently - once such a machine exists, today's public-key encryption and digital signatures become breakable.
"Harvest now, decrypt later" : An adversary can record encrypted
traffic TODAY and simply store it, decrypting it once a powerful enough
quantum computer becomes available years later - meaning long-lived
secrets (state secrets, medical records, long-term contracts) are at
risk even though the quantum computer doesn't exist yet.

#### Post-quantum cryptography (PQC)

**Definition:** New cryptographic algorithms designed to remain secure even against an attacker with a large quantum computer, based on mathematical problems believed to be hard for BOTH classical and quantum computers (unlike factoring).
**Example:** Lattice-based cryptography (believed hard even for quantum computers) underlies most of the algorithms NIST has selected as new standards (e.g. CRYSTALS-Kyber for key exchange, CRYSTALS-Dilithium for digital signatures).

```text
   Table:
   Cryptography type    | Based on                         | Safe against quantum computers?
   -----------------------+------------------------------------+------------------------------------
   RSA / Diffie-Hellman  | Integer factoring / discrete log  | No - broken by Shor's algorithm
   ECC                    | Elliptic-curve discrete log       | No - broken by Shor's algorithm
   AES (symmetric)        | Not based on factoring            | Weakened (not broken) by Grover's -
                          |                                     | fixed by using larger key sizes
   Lattice-based (PQC)    | Shortest/closest-vector problems  | Believed yes (current best guess) -
                          | in high-dimensional lattices       | basis of NIST's new PQC standards
```

What's being done: NIST ran a multi-year public competition and
finalized PQC standards (2024) for key exchange and digital signatures;
organizations are beginning "crypto-agility" migrations - redesigning
systems so cryptographic algorithms can be swapped out later without a
full rebuild, and in some cases already deploying hybrid classical +
post-quantum schemes.

Interview one-liner: "RSA and ECC are at risk because Shor's algorithm
breaks their underlying hard-math assumption on a sufficiently large
quantum computer, and encrypted data captured today could be stored and
decrypted later - so the industry is migrating now to NIST-standardized,
lattice-based post-quantum algorithms, believed hard for quantum
computers too, well before such machines exist."

### ▾ Q20. What are quantum computing's realistic current applications and limitations? What is it NOT good at?

#### Realistic near-term applications (NISQ-era, Q11)

```text
   Area                     | Why quantum computing may help
   ---------------------------+--------------------------------------------------
   Quantum chemistry /       | Simulating molecules/materials is naturally a
   materials simulation      | quantum problem - classical computers struggle to
                             | exactly simulate even moderately sized molecules
   Optimization              | Problems like route planning, portfolio
   (often via annealing)     | optimization, scheduling - current results are
                             | promising pilots, not proven large-scale wins yet
   Cryptography (both ways)  | QKD for secure key exchange now; Shor's/Grover's
                             | as long-term threats driving PQC adoption (Q18-19)
   Quantum machine learning  | An active research area; not yet shown to
   (research stage)          | reliably outperform classical ML in practice
```

#### What quantum computing is NOT good at (correcting the hype)

```text
   Myth                                          | Reality
   ------------------------------------------------+---------------------------------------------
   "It will make all computing exponentially       | Only specific problems (factoring, certain
   faster"                                         | search/simulation/optimization problems) have
                                                    | a proven quantum advantage - most everyday
                                                    | computing (web apps, databases, general
                                                    | software) gets NO benefit from quantum hardware
   "It will replace classical computers"           | Quantum computers are a specialized
                                                    | CO-PROCESSOR for specific hard problems, used
                                                    | alongside classical computers, not instead of
                                                    | them
   "We can run it today for real business value     | Still NISQ era (Q11): limited qubits, no full
   at scale"                                       | error correction, meaning large practical
                                                    | advantage is still mostly years away for most
                                                    | use cases
   "It can brute-force any encryption instantly"   | Needs a large FAULT-TOLERANT machine (Q14) that
                                                    | doesn't exist yet; AES/symmetric crypto is only
                                                    | weakened (not broken) even then (Q13)
```

Interview one-liner: "Quantum computing today is a specialized tool for
a narrow set of problems - chemistry simulation, certain optimization
and search problems, and cryptography - not a universal speedup for
computing in general; it will likely always be a co-processor alongside
classical computers for the problems it's actually good at, rather than
a replacement for them."

### ▾ Q22. How can artificial intelligence improve the performance of quantum computers through quantum circuit optimization, error mitigation, error-correction decoding, parameter tuning, and analysis of measurement results?

#### AI as a "classical helper" layer for imperfect quantum hardware

**Definition:** Today's quantum computers are noisy (NISQ era, Q11), so AI and machine learning are increasingly used in the CLASSICAL software surrounding the quantum circuit, to squeeze more useful performance out of the same imperfect hardware - the quantum chip itself doesn't change, but how it's used and corrected does.
**Simple:** Like a race car team's data engineers using sensors and ML models to fine-tune the car's exact settings (tire pressure, fuel mix) for each specific track - the car's hardware doesn't change, but how it's TUNED makes a big difference to the result.

```text
   Five roles, one by one:
   Role                         | What AI does                                     | Real-life analogy
   ------------------------------+-----------------------------------------------------+------------------------------------------------
   Quantum circuit optimization | Searches for a SHORTER, equivalent circuit that    | A route-planning app finding the shortest path
                                 | uses fewer gates and fits the hardware's            | with fewest turns, instead of a human manually
                                 | connectivity (ties to Q1's transpiler step)         | tracing the whole map by hand
   Error mitigation              | Statistical/ML techniques (e.g. zero-noise          | A photographer removing grain/noise from a
                                 | extrapolation) estimate what the result would have | photo using software, instead of retaking the
                                 | been WITHOUT noise, from several noisy runs         | photo in better lighting
   Error-correction decoding     | Neural networks quickly figure out WHICH physical  | A spell-checker instantly guessing which letter
                                 | qubit likely had an error from the syndrome         | was mistyped, rather than manually checking
                                 | measurements (Q12), faster than older decoders      | every possible typo by hand
   Parameter tuning              | ML (e.g. Bayesian optimization) automatically      | A smart thermostat that learns your preferred
                                 | searches for the best pulse shapes/angles/          | temperature schedule automatically, instead of
                                 | calibration settings for THIS specific chip         | you manually adjusting it every single day
   Analysis of measurement       | ML models find patterns in the probabilistic       | A doctor using an AI tool to spot a pattern in
   results                       | output (Q1's repeated "shots") faster and more     | thousands of medical scans that would take a
                                 | reliably than manual statistical analysis           | human far longer to notice
```

Interview one-liner: "AI doesn't change the quantum hardware itself -
it optimizes the circuit before it runs, cleans up noisy results after
it runs, speeds up error-correction decoding, auto-tunes calibration
settings, and finds patterns in the probabilistic output - all ways of
getting more reliable performance out of today's imperfect, NISQ-era
qubits without waiting for better hardware."

### ▾ Q23. How does the combination of AI and quantum computing enable more efficient exploration of large solution spaces for complex optimization, machine-learning, and simulation problems?

#### Why the combination is more than the sum of its parts

**Definition:** Quantum computing can represent an exponentially large space of possibilities at once (superposition, FAQ Q.7), while AI/ML is good at RECOGNIZING PATTERNS and GUIDING a search intelligently instead of checking every option one by one - combined, the quantum circuit explores many candidate solutions simultaneously while a classical AI optimizer decides which direction to push the circuit toward next, repeating this loop many times.
**Simple:** It's like searching a huge maze - the quantum part can "stand at every junction at once" for a moment, while the AI part is the guide deciding, round after round, which junctions are worth exploring further.
**Example:** This is exactly how FAQ Q.12's Max-Cut circuit works in real practice - that teaching example used FIXED angles for simplicity, but a real QAOA (Quantum Approximate Optimization Algorithm) pipeline wraps a CLASSICAL optimizer (similar in spirit to the gradient descent in the Machine Learning subject) AROUND the quantum circuit, adjusting its angles round after round to push the probability toward better and better solutions.

```text
   Three domains where this combination is being explored:
   Domain          | What AI alone struggles with at large scale          | What adding a quantum circuit contributes
   -----------------+----------------------------------------------------+-------------------------------------------------
   Optimization     | Search space grows combinatorially (e.g. Max-Cut,  | Superposition represents many candidate
                    | FAQ Q.12); classical heuristics can get stuck in    | solutions at once; AI-guided tuning (Q22) steers
                    | local optima                                        | the circuit toward better ones each round
   Machine learning | Some similarity/kernel computations are expensive  | Quantum circuits can compute certain
                    | to run classically at scale                         | similarity functions (like FAQ Q.13's fidelity-
                    |                                                      | based scoring) that may suit specific data
   Simulation       | Simulating a real quantum system (a molecule, a    | A quantum computer represents the real quantum
                    | material) classically blows up exponentially (Q2)  | system NATURALLY; AI then helps interpret or
                    |                                                      | post-process the (noisy) simulation output
```

Honest caveat (ties to Q10's myth and Q20's hype-vs-reality framing):
this is NOT a guaranteed universal win today - most of these are
active hybrid quantum-classical RESEARCH pilots, not proven production
speedups yet, and whether a given problem actually benefits still
depends heavily on its specific structure.

Interview one-liner: "Quantum superposition offers a way to explore
many candidate solutions simultaneously, and AI supplies the
intelligent, iterative guidance to steer that exploration toward good
answers instead of random ones - in optimization, ML, and simulation,
the quantum part proposes possibilities and the classical AI part
decides what to try next, round after round."

### ▾ Q25. How can AI-assisted quantum algorithms improve pattern recognition and decision-making compared with classical machine-learning methods, and under what conditions can a quantum advantage be demonstrated?

#### Quantum machine learning (QML) in simple words

**Definition:** Quantum machine learning explores using quantum circuits as part of a pattern-recognition or decision-making pipeline - for example, using the OVERLAP between quantum states as a similarity measure instead of (or alongside) a classical distance function, hoping certain data patterns can be recognised faster or more accurately this way.
**Example:** FAQ Q.13's sensor-reading classification is a tiny, real, working illustration of exactly this idea - it used quantum state FIDELITY instead of an ordinary classical distance calculation to decide "Normal" vs "Warning".

```text
   Conditions needed for a REAL (not just hoped-for) quantum advantage:
   Condition                                   | Why it's needed
   -----------------------------------------------+---------------------------------------------
   The DATA must suit a quantum encoding          | Not all data benefits - some datasets have no
                                                   | structure a quantum encoding (like FAQ Q.13's
                                                   | angle encoding) can exploit better than a
                                                   | classical one
   The problem must be large/complex enough       | For small problems, classical computers are
                                                   | already fast and cheap - any theoretical
                                                   | quantum speedup must outweigh today's hardware
                                                   | noise and overhead to actually matter
   Must beat the BEST classical method, fairly     | Several early "quantum ML wins" were later
                                                   | matched or beaten once researchers improved the
                                                   | classical method being compared against - a
                                                   | known, frequently-checked caution in this field
   Hardware must be good enough (ties Q11, Q21)   | Today's NISQ-era qubits are still too noisy and
                                                   | too few for most QML claims to be proven at
                                                   | meaningful, real-world scale
```

```text
   Comparison table:
   Aspect                      | Classical ML                             | Quantum-assisted ML (QML)
   ------------------------------+---------------------------------------------+-----------------------------------------------
   Data representation          | Vectors/matrices in ordinary memory        | Data encoded as quantum states (FAQ Q.13)
   Similarity/kernel computation| Classical distance functions (e.g.         | Quantum state overlap/fidelity - may represent
                                | Euclidean, cosine)                          | certain complex kernels efficiently in theory
   Maturity                     | Decades of proven, production use          | Research stage (PennyLane, FAQ Q.9) - no broad,
                                |                                              | proven real-world win yet
   Hardware needs               | Ordinary CPU/GPU                           | NISQ-era quantum hardware, still noisy (Q11)
```

Honest summary (consistent with Q20's hype-vs-reality framing): QML is
a genuine, active research area with small working demonstrations
(like FAQ Q.13), but a broadly proven quantum advantage over the best
classical ML methods has NOT yet been settled - it remains an open
question, not a confirmed result.

Interview one-liner: "Quantum machine learning swaps a classical
distance function for quantum state overlap as a similarity measure,
which can work well on small, well-suited examples like FAQ Q.13 - but
a real quantum advantage needs data that genuinely suits a quantum
encoding, a problem large enough for the theoretical speedup to matter,
and a fair win against the BEST classical method, on hardware that
isn't yet reliably good enough for most claims to be proven at scale."
