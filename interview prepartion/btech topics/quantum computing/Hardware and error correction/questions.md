# QUANTUM COMPUTING - HARDWARE AND ERROR CORRECTION - QUESTIONS

### ▾ Q11. Explain decoherence. Why are qubits so fragile, and what is the "NISQ era"?

#### Decoherence

**Definition:** The gradual, unwanted loss of a qubit's quantum superposition/entanglement due to interaction with its environment (heat, stray electromagnetic fields, vibrations) - the qubit effectively "leaks" into a classical, noisy state before you intended to measure it.
**Example:** Trying to balance a spinning top on a moving, vibrating table - the slightest outside disturbance makes it wobble and fall over far sooner than it would in a perfectly still room.

Why qubits are fragile: maintaining superposition/entanglement requires
extreme isolation - most physical qubits need to be kept near absolute
zero (superconducting qubits, ~15 millikelvin) or in ultra-high vacuum
with lasers (trapped ions), because ANY stray interaction counts as an
unwanted "measurement" that collapses/corrupts the state.

#### NISQ era (Noisy Intermediate-Scale Quantum)

**Definition:** The CURRENT era of quantum computing (as of now), where devices have a moderate number of qubits (tens to a few thousand) but NO full error correction - so computations are limited by noise/decoherence to relatively short circuits before errors dominate the result.
**Simple:** We have real quantum computers today, but they are small and noisy - useful for research and some narrow applications, not yet for running Shor's algorithm on large numbers or other long, fault-tolerant computations.

Interview one-liner: "Decoherence is unwanted environmental noise
destroying a qubit's quantum state, which is why real qubits need
extreme isolation (near absolute zero or vacuum) - today's devices are
in the 'NISQ' era: enough qubits to experiment with, but too noisy and
uncorrected for the large, fault-tolerant algorithms quantum computing
is ultimately promised for."

### ▾ Q12. Explain quantum error correction at a conceptual level. Why does it need many physical qubits per "logical" qubit?

#### Quantum error correction (QEC)

**Definition:** A technique that encodes ONE reliable "logical" qubit across MANY noisy physical qubits, using entanglement, so that errors on individual physical qubits can be detected and corrected WITHOUT ever directly measuring (and thus destroying) the encoded quantum information.
**Example:** Like storing one important message as a pattern spread across many sticky notes on a board, such that if a few notes get smudged, you can still reconstruct the original message by checking the PATTERN across the others - without ever needing to read any single note in a way that reveals the secret message directly.

Why classical error correction tricks don't directly apply: classical
correction can just "store 3 copies and take a majority vote" - but
no-cloning (Q6) forbids literally copying an unknown qubit. QEC instead
spreads the logical information across entangled physical qubits and
measures only INDIRECT "parity" information (whether pairs of qubits
agree), which reveals where an error happened without revealing (and
collapsing) the actual encoded state.

Why "many physical qubits per logical qubit": current error-correcting
codes (e.g. the surface code) typically need on the order of dozens to
over a thousand physical, noisy qubits to reliably protect ONE logical,
error-corrected qubit - which is why today's "1000-qubit" devices are
nowhere near 1000 reliable logical qubits; achieving a few hundred
fully error-corrected logical qubits is a major industry milestone still
being worked towards.

Interview one-liner: "Because you can't just copy a qubit to check it
against backups, quantum error correction spreads one logical qubit's
information across many entangled physical qubits and uses indirect
parity checks to catch and fix errors - which is why today's noisy
physical qubit counts are much larger than the number of reliable
logical qubits they actually provide."

### ▾ Q17. Compare the main physical implementations of qubits - superconducting, trapped-ion, and photonic.

#### Why this matters

**Definition:** "A qubit" is a mathematical abstraction (Q3); physically, it can be built from very different real-world systems, each with different trade-offs in speed, qubit quality, and how easy it is to scale up.

```text
   Comparison table:
   Technology          | How a qubit is made                         | Strengths                        | Weaknesses                     | Example companies
   ---------------------+-----------------------------------------------+-----------------------------------+----------------------------------+--------------------
   Superconducting      | Tiny superconducting circuits ("artificial  | Fast gate operations (nanoseconds);| Needs extreme cooling (~15 mK);  | IBM, Google, Rigetti
   qubits               | atoms") cooled to near absolute zero         | mature fabrication (chip-like)    | relatively short coherence times |
   Trapped-ion qubits   | Individual charged atoms (ions) held in      | Very high gate fidelity (accuracy);| Gate operations are slower;      | IonQ, Quantinuum
                        | place by electromagnetic fields, controlled  | long coherence times               | harder to scale to many qubits
                        | with lasers                                  |                                    |
   Photonic qubits      | Information encoded in properties of single  | Work at room temperature; naturally| Hard to make photons interact    | PsiQuantum, Xanadu
                        | photons (particles of light)                 | suited for networking/QKD (Q18)   | with each other (needed for gates)|
```

Interview one-liner: "There's no single 'best' qubit technology yet -
superconducting qubits are fast and chip-like but need extreme cooling,
trapped ions are highly accurate but slower to operate and scale, and
photonic qubits run at room temperature and are a natural fit for
quantum networking, but gates between photons are hard to engineer -
each is a different bet on which trade-off matters most for scaling up."

### ▾ Q21. How does increasing the number of usable qubits improve the computational capability of a quantum computer, and what roles do qubit fidelity, coherence time, connectivity, and quantum error correction play in achieving practical quantum advantage?

#### Why "more qubits" alone isn't the whole story

**Definition:** Adding more qubits grows the number of possibilities a quantum computer can represent at once (2^N, FAQ Q.7) - but a quantum computer is only ACTUALLY more capable if those extra qubits are also good quality; a large chip full of unreliable qubits can do LESS useful work than a small chip of excellent ones.
**Simple:** It's like adding more workers to a factory - more hands help only if each worker is accurate (fidelity), doesn't get tired too fast (coherence time), can actually pass work to the colleague next to them (connectivity), and mistakes get caught and fixed (error correction). Ten unreliable workers who all quit after 5 minutes get less done than three excellent ones.

```text
   The four quality factors, one by one:
   Factor               | Simple meaning                                | Real-life analogy                          | Why it matters for quantum advantage
   ----------------------+--------------------------------------------------+------------------------------------------------+-------------------------------------------------
   Qubit fidelity        | How ACCURATELY each gate/operation is          | A worker who rarely makes a mistake vs one    | Low fidelity means errors pile up fast across
                         | actually performed on real hardware            | who fumbles often                             | a long circuit, corrupting the final answer
   Coherence time        | How LONG a qubit holds its quantum state       | A worker who can concentrate for only 30      | Short coherence time (Q11) limits how many
                         | before decohering (Q11)                        | seconds before forgetting the task             | gates can run before the computation is ruined
   Connectivity          | Whether any two qubits can DIRECTLY interact   | Office desks arranged so only NEIGHBOURS can  | Poor connectivity forces extra SWAP gates
                         | via a 2-qubit gate (Q1's note on routing)      | pass papers directly to each other             | (more steps, more errors, less of the coherence
                         |                                                 |                                                | budget used productively)
   Quantum error         | Spreading one reliable "logical" qubit across | An important message copied with a checksum   | Needed because fidelity/coherence are never
   correction (Q12)      | many noisy physical qubits                     | across several backup notes                    | perfect; without QEC, larger circuits simply
                         |                                                 |                                                | fail before they can finish
```

Real-world connection: this is exactly why IBM, Google, and others judge
progress using metrics like "quantum volume" or "algorithmic qubits"
instead of raw qubit COUNT alone - these combine qubit count WITH
fidelity and connectivity, because a 1,000-qubit chip that is too noisy
may genuinely do LESS useful work than a 50-qubit chip that is very
clean.

Interview one-liner: "Raw qubit count only matters if the qubits are
also high-fidelity, long-coherence, well-connected, and backed by error
correction - practical quantum advantage needs all four working
together, which is why experts track combined metrics like quantum
volume rather than qubit count alone."

### ▾ Q24. What is the relationship between physical qubit count and logical qubit count, and how does quantum error correction convert many noisy physical qubits into fewer reliable logical qubits?

#### Physical qubit vs logical qubit

**Definition:** A PHYSICAL qubit is one actual, real-world qubit on the chip - noisy and imperfect (Q11's decoherence, gate errors). A LOGICAL qubit is one RELIABLE, effectively error-free qubit that an algorithm can actually trust - built by combining MANY physical qubits together using quantum error correction (Q12).
**Simple:** It's like needing SEVERAL ordinary, occasionally-mistaken guards checking and correcting each other's work to produce ONE answer you can truly trust - versus relying on a single guard whose one mistake ruins everything.

The relationship (rough, real-world numbers): today's error-correcting
codes (e.g. the surface code, Q12) typically need somewhere between
about 100 and over 1,000 physical qubits to protect just ONE logical
qubit - the noisier the physical qubits, the MORE of them are needed
per logical qubit.

```text
   Table:
   Physical qubit quality               | Physical qubits needed per logical qubit (rough) | Why
   ----------------------------------------+-----------------------------------------------------+------------------------------------------
   Very noisy (today's typical NISQ chips)| 1,000+                                              | More redundancy needed to reliably catch
                                          |                                                      | and fix FREQUENT errors
   Moderately good                        | ~100 to 1,000                                       | Current near-term "error-corrected"
                                          |                                                      | demonstrations target roughly this range
   Hypothetical future "very clean" qubits| Potentially fewer than 100                          | Fewer backups needed if each physical
                                          |                                                      | qubit rarely errors in the first place
```

Why this matters for reading quantum-computing news (frequently asked):
a headline announcing a "1-million physical qubit" machine might only
deliver a few THOUSAND reliable logical qubits once error correction is
applied - which is exactly why qubit-COUNT headlines, on their own, can
be misleading without this physical-to-logical context (ties back to
Q21's point that raw count isn't the whole story).

Interview one-liner: "A logical qubit is what an algorithm can actually
trust; a physical qubit is the noisy real thing on the chip - quantum
error correction spends roughly 100 to 1,000+ physical qubits to build
one reliable logical qubit, so a chip's physical qubit count is always
a big overestimate of how much TRUSTWORTHY quantum computing power it
actually provides."

### ▾ Q26. Explain how a CPU decodes instructions to operate on classical bits, and how a quantum controller implements mapped gates using physical control signals.

#### Classical CPU - the fetch-decode-execute cycle

**Definition:** The CPU's control unit repeatedly FETCHES an instruction from memory, DECODES its opcode into the exact electrical signals needed, and EXECUTES it by activating the right transistor pathways (ALU, registers) - the decoder is a FIXED, hardwired (or microcoded) circuit, so the SAME instruction always activates the SAME physical pathway, every single time.
**Example:** An instruction like "ADD R1, R2" is decoded into control signals that open the exact gates connecting registers R1 and R2 to the ALU's adder circuit, compute the sum, and write it back - identical wiring activation every time this instruction runs, on any chip of that design.

The cycle, step by step:
1. **FETCH:** the program counter (PC) points to the next instruction's address in memory; its binary bits are loaded into the instruction register.
2. **DECODE:** a decoder circuit reads the opcode bits and activates the specific control lines for THAT instruction (which ALU operation, which registers to read/write).
3. **EXECUTE:** the now-activated circuit actually performs the operation (e.g. the ALU adds, the result is written to a register or memory).
4. Repeat for the next instruction (PC increments, or jumps).

#### Quantum controller - mapping an abstract gate to a physical pulse

**Definition:** A quantum circuit's abstract gate call (e.g. circuit.x(0)) must be translated, step by step, into an actual PHYSICAL PULSE tuned to one specific physical qubit on one specific chip - unlike a classical CPU's fixed wiring, this mapping is partly REDONE and recalibrated regularly, because each physical qubit's exact resonant frequency and required pulse shape drift over time (Q11's fragility) and must be measured and updated periodically.
**Example:** circuit.x(0) in Python does not directly "flip a switch" - it travels through several layers before physical qubit 7 on the chip actually flips.

The pipeline, step by step ("from quantum gate to qubit"):
1. **Python circuit:** you write circuit.x(0) - an ABSTRACT instruction meaning "apply a Pauli-X gate (Q7) to logical qubit 0" - at this point it is purely a logical description, with no physical meaning yet.
2. **Transpiler:** maps the abstract qubit 0 onto an ACTUAL physical qubit on the chip (say, physical qubit 7 - chosen based on which physical qubits are free, well-connected, and currently have the best fidelity), and works out which NATIVE gate sequence this particular hardware uses to implement an X gate.
3. **Control electronics:** looks up THIS SPECIFIC qubit's latest CALIBRATION DATA (its exact resonant frequency, needed pulse amplitude and duration - numbers that drift and get re-measured regularly) and generates a precisely shaped microwave pulse matching those exact calibrated values.
4. **Quantum processor:** the calibrated pulse physically reaches physical qubit 7, and its quantum state actually flips - this is the real physical "execute" step.
5. **Measure:** a readout pulse/signal collapses the qubit's state (Q5) and reports back a classical 0 or 1.

#### Side-by-side: the two "decode" pipelines

```text
   Stage                      | Classical CPU                              | Quantum controller
   -----------------------------+------------------------------------------------+------------------------------------------------
   Instruction source           | Binary opcode fetched from memory          | Abstract gate call in Python (e.g. circuit.x(0))
   Decoding                     | Fixed, hardwired/microcoded decoder -      | Transpiler maps logical qubit -> physical qubit
                                 | identical decode every single time         | and translates the gate into THIS chip's native
                                 |                                             | gate set (can even change run to run)
   Physical signal generated    | Voltage pulse on a FIXED wire/transistor   | Calibrated microwave/laser/magnetic pulse - exact
                                 | gate                                        | frequency/amplitude/duration tuned to THIS one
                                 |                                             | physical qubit, using today's calibration data
   Consistency over time        | Identical every run - the wiring never     | Must be RECALIBRATED periodically, because
                                 | "drifts"                                    | physical qubits' properties drift (Q11)
   Result                       | Deterministic - register/memory updated    | Probabilistic measurement (Q1) - even a
                                 | exactly as decoded, every time              | perfectly executed pulse only shifts
                                 |                                             | PROBABILITIES, not a guaranteed outcome
```

Why this matters (ties together Q1's transpiler step and FAQ Q.8's
hardware comparison): a classical CPU's decoder is fixed in silicon -
it never changes for the life of the chip. A quantum controller's
mapping is only PARTLY fixed (the transpiler's logic) and partly
REDONE using fresh calibration data - so the exact same circuit.x(0)
call might get compiled to a different physical qubit, or a subtly
different pulse shape, depending on when it runs and how the chip's
qubits have drifted since the last calibration.

Interview one-liner: "A classical CPU's decoder is a fixed circuit that
turns an opcode into the same electrical pathway every single time; a
quantum controller's pipeline - transpiler, then control electronics -
must freshly map an abstract gate onto a specific physical qubit and
generate a precisely CALIBRATED pulse for it, because unlike classical
wiring, each physical qubit's exact properties drift and must be
re-measured regularly - that's the real difference between 'decode' in
classical hardware and 'map plus calibrate' in quantum hardware."

##### Q26 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ Q.15** -- What is the difference between an ordinary CPU and the "quantum controller" shown in a quantum computer's architecture - given both are classical electronics, where does each actually sit, and why can't a normal CPU do the controller's job directly?

#### Why this needs its own clarification

**Definition:** A full quantum computing system actually has THREE separate layers of hardware, not two - the HOST COMPUTER (an ordinary CPU running Python/Qiskit), the QUANTUM CONTROLLER (specialized real-time electronics, NOT a general-purpose CPU), and the QUANTUM PROCESSOR (QPU, the actual physical qubits). Mixing up "CPU" and "quantum controller" is a common confusion, because both are "classical" electronics sitting OUTSIDE the quantum processor itself.
**Simple:** Think of a recording studio - the HOST COMPUTER is the producer's laptop planning the song (ordinary computer work); the QUANTUM CONTROLLER is the specialized mixing desk that generates exact, perfectly-timed audio signals (something a laptop alone cannot do fast or precisely enough); the QPU is the actual instrument being driven by those signals.

```text
   The three-layer architecture:
   Layer              | What it is                              | What it does                                    | Example hardware
   --------------------+--------------------------------------------+----------------------------------------------------+---------------------------------------
   Host computer       | An ORDINARY classical computer (has a     | Runs Python + Qiskit, builds the circuit,        | A regular laptop or server
                       | normal, general-purpose CPU)               | TRANSPILES it (Q1, Q26) into a hardware-specific |
                       |                                            | form, sends it onward, receives final            |
                       |                                            | measurement bits back                             |
   Quantum controller  | SPECIALIZED real-time electronics - NOT a | Converts the compiled circuit into precisely-    | FPGA-based / custom pulse-generation
                       | general-purpose CPU                        | timed microwave PULSES (Q26), sends them to the  | hardware (e.g. Quantum Machines,
                       |                                            | QPU, reads the RETURNING readout signal, and     | Keysight, Zurich Instruments systems)
                       |                                            | does fast READOUT-AND-FEEDBACK (deciding the     |
                       |                                            | next pulse from a mid-circuit measurement,       |
                       |                                            | within nanoseconds)                               |
   Quantum processor   | The actual physical qubits                | Physically responds to the microwave pulses      | Superconducting chip inside a
   (QPU)               |                                            | (qubit state changes), and generates a tiny      | dilution refrigerator, cooled near
                       |                                            | readout signal when measured                      | absolute zero (Q11, FAQ Q.8)
```

```text
   Why an ordinary CPU CANNOT do the controller's job directly:
   Requirement              | Ordinary CPU                                    | Quantum controller
   ---------------------------+----------------------------------------------------+----------------------------------------------
   Timing precision          | Runs on nanosecond CLOCK CYCLES, but without the  | Purpose-built to generate analog waveforms
                             | sub-nanosecond ANALOG precision needed to shape    | with extreme precision and extremely low
                             | a microwave pulse's exact frequency/amplitude/phase| jitter
   Real-time feedback loop   | A general CPU's operating system introduces       | Dedicated (often FPGA-based) hardware reacts
                             | unpredictable delays (task switching, interrupts) - | to a readout signal and issues the next pulse
                             | far too slow/inconsistent to react to a mid-circuit| in a few nanoseconds, deterministically,
                             | measurement within nanoseconds                     | every single time
   What it's built for       | General-purpose computation - any Python program,  | ONE job only - generate and read extremely
                             | any app, anything                                   | precise, extremely fast analog signals for
                             |                                                     | THIS specific qubit hardware
```

Interview one-liner: "A quantum computer actually needs three layers,
not two: a host computer (an ordinary CPU) that writes and compiles
the circuit, a quantum controller (specialized real-time hardware, NOT
a CPU) that turns the compiled circuit into exact microwave pulses and
handles nanosecond-scale readout/feedback, and the QPU itself. An
ordinary CPU can't do the controller's job because general-purpose
computers aren't built for the extreme timing precision and
deterministic nanosecond feedback loops that driving real qubits
requires - which is exactly why it's a separate, purpose-built piece
of hardware."

## FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ Q.1** -- Why can't we just use quantum computers to speed up every algorithm? What's the real catch?

#### The real catch (ties Q3, Q5, Q10 together)

**Definition:** Superposition lets you represent many possibilities at once, but a quantum computer can only give you a USEFUL answer if you can design gates that make the correct answer's probability dominate through interference BEFORE you measure (Q10) - and for most everyday problems (sorting a list, running a web server, database lookups, general business logic), no one has found a way to do that, and there's no reason to expect one exists.
**Simple:** Quantum speedup isn't automatic "faster hardware" - it's a mathematical trick that only works for problems with the right hidden STRUCTURE (periodicity for Shor's, "amplifiable" search space for Grover's, natural quantum structure for chemistry). Most software has no such structure to exploit.
**Example:** A race car is dramatically faster than a bicycle - but only on a racetrack built for cars. Put it in a narrow forest trail (most everyday software problems) and the bicycle wins, because the car's advantage depends entirely on the right kind of track existing.

Interview one-liner: "Quantum advantage comes from exploiting a
specific mathematical structure in a problem via interference - it's
not a general multiplier on computing speed, which is why only a
narrow, specific list of problems (factoring, unstructured search,
quantum simulation) have known quantum speedups, and most software
never will."

**FAQ Q.2** -- Walk through, step by step, what actually happens to the qubits in a simple Hadamard + CNOT circuit (the Bell state).

#### Step-by-step trace (same circuit as Q7/Q8)

```text
   Circuit:
     q0: --[H]----*------[Measure]
                  |
     q1: ---------X------[Measure]
```

Step 1 - Initial state (both qubits start at |0>): |psi_0> = |q1 q0> = |00>

```text
   Step 2 - Apply Hadamard to q0:
     H turns |0> into (|0> + |1>)/sqrt(2), so:
     |psi_1> = |0> (tensor) (|0> + |1>)/sqrt(2)
             = (|00> + |01>) / sqrt(2)
     (Using the convention |q1 q0>: this means q0 is now 50/50 between 0
     and 1, and q1 is still definitely 0 - the two qubits are NOT yet
     entangled; they're independently combinable.)
```

```text
   Step 3 - Apply CNOT (control = q0, target = q1):
     Rule: flip q1 only where q0 = 1.
       |00> (q0=0) -> unchanged -> |00>
       |01> (q0=1) -> q1 flips 0->1 -> |11>
     |psi_2> = (|00> + |11>) / sqrt(2)      <- the Bell state
```

Step 4 - Measurement: Measuring either qubit gives 0 or 1 with 50% probability each - BUT once you measure ONE qubit and get a result, the OTHER qubit's measurement is now determined with certainty: If q0 measures 0 -> state collapses to |00> -> q1 MUST measure 0 If q0 measures 1 -> state collapses to |11> -> q1 MUST measure 1 You will NEVER see the outcomes 01 or 10 for this circuit - only 00 or 11, each about 50% of the time, no matter how far apart the two qubits physically are.

Minimal Qiskit-style code for this exact circuit:

from qiskit import QuantumCircuit

qc = QuantumCircuit(2, 2)
qc.h(0)              # Hadamard on q0 -> superposition
qc.cx(0, 1)          # CNOT: q0 controls, q1 is target -> entanglement
qc.measure([0, 1], [0, 1])

# Running this circuit many times ("shots") on a simulator gives
# roughly: {'00': ~50%, '11': ~50%, '01': 0%, '10': 0%}

Interview one-liner: "Hadamard puts q0 into superposition, CNOT then
entangles that superposition onto q1 so the pair collapses only to |00>
or |11> and never |01>/|10| - this two-gate recipe is the canonical,
smallest example of how superposition plus a controlled gate produces
entanglement."

**FAQ Q.3** -- Why is quantum computing relevant to someone in software/security RIGHT NOW, even though large fault-tolerant quantum computers don't exist yet?

#### Why it matters today, before the hardware exists

**Definition:** Even without a working large-scale quantum computer, two concrete, present-day actions are driven directly by quantum computing's EXPECTED future capability - security migration and skills/tooling readiness.
```text
   Reasons:
   Reason                                  | What it means in practice today
   ------------------------------------------+---------------------------------------------
   "Harvest now, decrypt later" risk (Q19)   | Any data that must stay confidential for
                                              | 10-20+ years (government, health, long-term
                                              | IP) is already being re-encrypted or planned
                                              | for migration to post-quantum algorithms NOW
   Crypto-agility requirements                | Security architects are redesigning systems
                                              | so the encryption algorithm can be swapped
                                              | without rearchitecting the whole system -
                                              | a software design concern, not a hardware one
   NIST PQC standards are final (2024)        | Libraries (OpenSSL, browsers, cloud KMS
                                              | services) are already rolling out
                                              | Kyber/Dilithium support - developers may need
                                              | to update TLS configs and dependencies soon
   Cloud providers offer real quantum access  | IBM Quantum, AWS Braket, Azure Quantum let
   today (NISQ hardware/simulators)           | developers experiment now, building early
                                              | skills and identifying candidate use cases
                                              | (optimization, chemistry) before the hardware
                                              | matures
   Quantum-inspired classical algorithms       | Research into quantum approaches has produced
                                              | some improved CLASSICAL algorithms for
                                              | optimization problems, usable today regardless
                                              | of quantum hardware
```

Interview one-liner: "You don't need a quantum computer today to be
affected by quantum computing - the security migration to post-quantum
cryptography is happening now because of the 'harvest now, decrypt
later' risk, and cloud providers already offer real quantum hardware
access for teams to start building relevant skills and identifying use
cases ahead of time."

**FAQ Q.4** -- Quantum computing hype vs. real current capability - give a quick "myth vs. reality" reference table.

#### Hype vs reality (consolidated reference)

```text
   Hyped claim                                    | Current reality
   -------------------------------------------------+-------------------------------------------
   "Quantum computers will make all software         | Only a narrow class of problems has a
   exponentially faster"                             | known quantum speedup (Q10, FAQ Q.1)
   "Your encryption could be broken tomorrow"         | Requires a large FAULT-TOLERANT machine
                                                      | that doesn't exist yet (Q14); but
                                                      | long-lived secrets are at risk NOW via
                                                      | "harvest now, decrypt later" (Q19)
   "Quantum computers have thousands of usable        | Thousands of NOISY physical qubits exist,
   logical qubits already"                           | but error-corrected LOGICAL qubits
                                                      | (what actually matters for big algorithms)
                                                      | number in the single/low double digits
                                                      | today (Q12)
   "Quantum computing will replace classical          | It will likely remain a specialized
   computing"                                         | co-processor for specific hard problems,
                                                      | used alongside classical systems (Q20)
   "Quantum annealers (like D-Wave) can run any        | Annealers only solve optimization-style
   quantum algorithm, including Shor's"               | problems; they cannot run Shor's or
                                                      | Grover's algorithms at all (Q16)
   "AI-style breakthroughs are imminent across every  | Genuine near-term value is concentrated in
   industry because of quantum computing"             | chemistry/materials simulation and some
                                                      | optimization pilots - broad business
                                                      | impact is still an open research question
```

Interview one-liner: "The honest summary for an interview: quantum
computing is a real, actively progressing field with genuine near-term
value in chemistry simulation, some optimization, and cryptography
(both as a future threat and via QKD) - but today's hardware is noisy,
small in error-corrected terms, and nowhere near the universal speedup
or 'break all encryption tomorrow' narrative often seen in headlines."
