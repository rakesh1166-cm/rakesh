# QUANTUM COMPUTING - QUANTUM ALGORITHMS - QUESTIONS

### ▾ Q10. What is quantum parallelism? Why does it NOT simply mean "trying every possible answer at once for free"?

#### Quantum parallelism

**Definition:** Because N qubits can be placed into a superposition over all 2^N basis states simultaneously, a single quantum operation applied to that superposition effectively acts on all 2^N combinations "at once", in parallel.
**Example:** Putting a coin into "half heads, half tails" and then doing an operation that affects "both possibilities together" in one step - rather than flipping and checking each possibility one at a time.

#### The common misconception, corrected

**Myth:** "A quantum computer evaluates all 2^N answers simultaneously, so you just read off the correct one, getting an exponential speedup on EVERY problem."
Reality: Measurement (Q5) only ever gives you ONE random outcome out of that superposition, with probability based on its amplitude. If all 2^N outcomes have roughly equal amplitude, you are just as likely to read out a USELESS answer as the useful one - you have gained NOTHING over picking one classical answer at random.
What actually gives the speedup: carefully designed gates that use
QUANTUM INTERFERENCE to make the amplitudes of WRONG answers cancel out
(destructive interference) and the amplitude of the RIGHT answer build
up (constructive interference), so that when you finally measure, the
correct answer is overwhelmingly likely. This is hard to engineer, and
only a handful of problems (factoring - Shor's, search - Grover's,
some simulation and optimization problems) are known to have an
algorithm that achieves this.

Interview one-liner: "Quantum parallelism gives you a superposition over
all possible answers, but a measurement only returns ONE random sample
from it - the real engineering challenge, and the actual source of
speedup, is designing interference patterns that make the right answer's
probability dominate before you measure; it is not a free exponential
speedup on arbitrary problems."

### ▾ Q13. Explain Grover's algorithm at a conceptual level. What speedup does it give, and for what kind of problem?

#### Grover's algorithm

**Definition:** A quantum algorithm for searching an UNSTRUCTURED list of N items (no sorting, no index, just a "checker" function that tells you if an item is the one you want) in roughly sqrt(N) steps, instead of the N/2 steps a classical search would need on average.
**Example:** Finding a specific contact in a phonebook sorted by PHONE NUMBER when you only know the NAME - classically you must check entries roughly one by one; Grover's gives a quadratic speedup (e.g. searching 1,000,000 entries in roughly 1,000 steps instead of ~500,000).

How (conceptual, no deep maths): it repeatedly applies two steps - (1)
an "oracle" that flips the sign (phase) of the amplitude of the
item(s) you're looking for, and (2) an "amplitude amplification" step
that uses interference to boost the probability of that marked item
while shrinking the others. After about sqrt(N) repetitions, measuring
gives the correct item with very high probability.

**Speedup:** Quadratic (sqrt(N) vs N) - a solid, provable speedup, but NOT exponential. It does not break well-designed symmetric cryptography outright, but it does mean a 128-bit symmetric key only gets the equivalent of 64-bit classical security against a quantum attacker - which is why key sizes are being doubled for "quantum-safe" symmetric encryption (e.g. moving to AES-256 instead of AES-128).

Interview one-liner: "Grover's algorithm gives a quadratic (sqrt(N))
speedup for unstructured search by using interference to amplify the
probability of the correct item - it's a real, proven advantage, but
because it's quadratic rather than exponential, its main practical
impact is halving the effective key strength of symmetric cryptography,
not breaking it outright."

### ▾ Q14. Explain Shor's algorithm at a conceptual level. Why does it threaten RSA encryption?

#### Shor's algorithm

**Definition:** A quantum algorithm that factors large integers into their prime factors EXPONENTIALLY faster than the best known classical algorithms, by cleverly reducing factoring to the problem of finding the PERIOD of a certain repeating sequence, which a Quantum Fourier Transform (Q15) can find efficiently.
**Example:** Classically, factoring a 2048-bit number (hundreds of digits) would take the best known classical algorithms and computers an estimated LONGER than the age of the universe; a sufficiently large, fault-tolerant quantum computer running Shor's algorithm could do it in hours to days.

#### Why it threatens RSA (and similar) encryption

**Definition:** RSA's security rests entirely on the assumption that factoring the product of two large prime numbers is computationally infeasible classically. Shor's algorithm removes that assumption for a quantum computer with enough reliable, error-corrected qubits - so once such a machine exists, RSA (and Diffie-Hellman/ECC, which rely on related hard problems) can, in principle, be broken.
Important nuance (frequently asked): this requires a LARGE, FAULT-
TOLERANT, error-corrected quantum computer (likely thousands of clean
logical qubits) - today's NISQ devices (Q11) are nowhere close. This is
exactly why "post-quantum cryptography" (Q19) is being standardized NOW,
years in advance, because data encrypted today could be harvested and
decrypted later once such machines exist ("harvest now, decrypt later"
risk).

Interview one-liner: "Shor's algorithm factors large numbers
exponentially faster than any known classical method, which breaks
RSA's core security assumption - the threat isn't immediate because it
needs a large fault-tolerant quantum computer we don't have yet, but
it's real enough that the industry is already migrating to post-quantum
cryptography to protect data that needs to stay secret for decades."

### ▾ Q15. Briefly explain the Quantum Fourier Transform (QFT) and why it matters.

#### Quantum Fourier Transform

**Definition:** The quantum version of the (discrete) Fourier Transform - it converts a superposition encoding information in AMPLITUDES into one where the same information is encoded in a repeating PATTERN ("frequency") that can be read out by measurement, and it does this exponentially faster than the classical Fast Fourier Transform.
**Example:** Like detecting the repeating beat/rhythm hidden inside a complicated sound wave - the Fourier transform extracts "how often does this pattern repeat" from raw amplitude data.

Why it matters: the QFT is the key subroutine inside Shor's algorithm
(Q14) - after Shor's algorithm sets up a superposition whose structure
secretly encodes the PERIOD needed to factor a number, the QFT is what
actually extracts that period efficiently. It is also used in several
other quantum algorithms for "phase estimation" problems (useful in
quantum chemistry simulation).

Interview one-liner: "The QFT is a fast, quantum way to detect hidden
periodicity in a superposition - it's the engine inside Shor's algorithm
that converts 'the number we want is hidden in this repeating pattern'
into a directly measurable answer."

### ▾ Q16. Compare quantum annealing with gate-based (universal) quantum computing. When is each used?

#### Gate-based (universal) quantum computing

**Definition:** Builds computations from a sequence of individual quantum gates (Q7) applied to qubits, capable in principle of running ANY quantum algorithm (Shor's, Grover's, chemistry simulation, etc.) - this is what IBM, Google, and most "general-purpose" quantum computers are.
**Example:** IBM Quantum, Google Sycamore - programmable like a general computer, just with quantum gates instead of classical ones.

#### Quantum annealing

**Definition:** A specialized, non-universal approach that encodes an OPTIMIZATION problem (minimize some "energy" function) directly into the physical interactions of qubits, then lets the system naturally settle (anneal) towards its lowest-energy state, which represents the problem's (approximate) optimal solution.
**Example:** D-Wave's quantum annealers - specialized for problems like "which combination of delivery routes/portfolio choices/ schedules minimizes total cost", not for running arbitrary algorithms like Shor's.

```text
   Comparison table:
   Aspect              | Gate-based (universal)        | Quantum annealing
   ---------------------+---------------------------------+-------------------------------
   Generality           | Can run any quantum algorithm   | Only solves optimization-style
                        | (in principle)                  | problems (QUBO/Ising formulation)
   Can run Shor's/      | Yes (eventually, at scale)      | No
   Grover's?            |                                 |
   Current qubit counts | Lower (10s-1000s), but each more| Higher (5000+), but noisier and
                        | controllable/precise             | less flexible
   Example vendor        | IBM, Google, IonQ, Rigetti      | D-Wave
   Best current use      | Research, algorithm development,| Logistics, scheduling, portfolio
                        | small chemistry simulations      | optimization pilots
```

Interview one-liner: "Gate-based quantum computers are general-purpose
and can, in principle, run any quantum algorithm including Shor's and
Grover's; quantum annealers like D-Wave are specialized hardware that
only solves optimization problems by physically settling into a
low-energy state - they are not interchangeable, and you pick based on
whether your problem is 'general computation' or 'optimization'."
