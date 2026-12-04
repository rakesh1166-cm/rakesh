# QUANTUM COMPUTING - QUBITS AND QUANTUM GATES - QUESTIONS

https://chatgpt.com/c/6b0bad30-ee1c-83ee-8fb5-dd2c0fdac71d
### ▾ Q1. What is the basic execution chain of a quantum computer compared with a classical computer, and how do compilers, machine code, qubits, and control pulses differ between the two systems?

A classical computer stores information in bits. A quantum computer
uses qubits, whose states have amplitudes that can combine and cancel.
A measurement turns the final quantum state into ordinary bits you
can use in a Python program.

#### Classical execution chain

**Definition:** Human-readable source code is progressively translated down through several layers until it becomes raw binary instructions that the CPU's transistors can physically execute - a classical CPU executes these binary instructions DIRECTLY, with no further translation needed at the hardware level.
Flow:

```text
     Human-readable code (Python, Java, C++, ...)
            |
     Compiler / interpreter / virtual machine
            |
     Machine code (binary 0s and 1s)
            |
     CPU executes instructions
```

**Example:** Writing print("hello") in Python - the interpreter turns it into bytecode, which the CPU ultimately runs as exact voltage patterns switching transistors on and off.

#### Quantum execution chain

**Definition:** A quantum program passes through everything a classical program does, PLUS extra translation layers - because the final "instructions" are not ordinary binary at all, but precisely timed physical pulses that manipulate real qubits, and the software must be reshaped to fit the exact device it will run on.
Flow:

```text
     Your idea / algorithm
            |
     Python + Qiskit code (or Cirq, Q# - FAQ Q.9)
            |
     Abstract quantum circuit (gates like H, CNOT - Q7, Q8)
            |
     Transpiler / quantum compiler
            |
     Hardware-specific circuit (rewritten for THIS device's supported
     gates and qubit connectivity)
            |
     Pulse-level control instructions (microwave / laser / magnetic pulses)
            |
     Qubits and quantum hardware (physically manipulated - FAQ Q.8, Q17)
            |
     Measurement results (0s and 1s - but PROBABILISTIC, not fixed, Q5)
```

**Example:** circuit.h(0) in Qiskit does not directly "flip a switch" - it is compiled down into an exact microwave pulse, with a specific frequency, duration, and amplitude, tuned to that one physical qubit on that one specific chip.

#### Stage-by-stage comparison table

```text
   Stage                    | Classical computer                      | Quantum computer
   --------------------------+--------------------------------------------+----------------------------------------------
   You write                 | Python, Java, C++                      | Python/Qiskit, OpenQASM, Cirq (FAQ Q.9)
   Translation                | Compiler or interpreter                | Quantum compiler / transpiler
   Intermediate form          | Bytecode or assembly                   | Quantum circuit / OpenQASM (Q8)
   Hardware instructions      | CPU machine code: binary bit patterns  | Gate instructions mapped to physical qubits
   Lowest hardware control    | Voltage signals driving transistors    | Microwave, laser, or magnetic pulses
                              |                                         | controlling qubits (FAQ Q.8)
   Result                     | Deterministic output (same input ->    | Probabilities; repeated runs ("shots") give
                              | same output, every time)                | measured outcomes (Q2, FAQ Q.10)
```

#### Why so many classical languages exist (context for the "you write" stage)

**Definition:** Every classical language eventually reaches the SAME CPU machine code - they differ only in what they optimize for while being written, not in what the CPU finally runs.
```text
   Language   | Main strength                 | Typical use
   ------------+--------------------------------+--------------------------------------
   Python     | Easy to write, huge libraries  | AI, automation, backend, data science
   Java       | Portable, scalable ecosystem   | Android, enterprise backend, large systems
   C / C++    | Very fast, close to hardware   | Games, operating systems, embedded systems
   JavaScript | Runs in browsers               | Interactive websites
   SQL        | Queries structured data        | Databases
```

Simple analogy (source code -> compiler -> CPU, like a recipe being
cooked):
**Compiler:** translates the ENTIRE recipe into the chef's native language before cooking begins.
**Interpreter:** reads and performs the recipe line by line WHILE cooking.
**CPU:** the chef who can only understand a very basic set of physical actions - represented by 0s and 1s.

#### The key difference - WHY quantum needs extra layers

**Definition:** A classical CPU is GENERIC - any valid binary program will run on any compatible CPU, because the hardware's instruction set is standardised. A quantum processor is NOT generic in the same way - the transpiler must account for exactly which gates THIS device physically supports, how its qubits are wired to each other, precise pulse timing, and the device's own noise characteristics (Q11's decoherence) - none of which a classical compiler ever has to worry about.
```text
   What a classical compiler never thinks about        | What a quantum transpiler MUST account for
   -------------------------------------------------------+------------------------------------------------
   Which physical gate the CPU "supports" (CPUs all      | This chip's native gate set - not every gate is
   support the same basic instruction set)                | built directly in hardware; others must be
                                                           | assembled FROM the native ones
   Whether two pieces of data can "talk" to each other    | Qubit CONNECTIVITY - a 2-qubit gate (e.g. CNOT)
   (RAM is uniformly addressable)                         | often only works directly between physically
                                                           | NEARBY qubits; others first need extra SWAP
                                                           | gates inserted
   How long an operation takes                            | Keeping the circuit SHORT enough to finish
                                                           | before decoherence (Q11) corrupts the state
   Random hardware noise corrupting a result               | Noise-aware compilation and error mitigation,
                                                           | since today's gate error rates are far higher
                                                           | than a classical CPU's (FAQ Q.8)
```

Interview one-liner: "A classical CPU runs binary machine code
directly, because the hardware is generic; a quantum processor instead
runs specially compiled quantum operations, because the transpiler must
tailor the circuit to this exact chip's native gates, qubit
connectivity, pulse timing, and noise - which is why the quantum
execution chain has extra layers (abstract circuit, transpiler,
pulse-level instructions) that classical software never needed."

##### Q1 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ Q.16** -- What exactly are the "extra layers" in a quantum program's execution chain, beyond what a classical Python program needs? Walk through a concrete example using circuit.cx(0, 1).

#### Why quantum needs these extra layers

**Definition:** The extra layers exist to translate your Qiskit circuit into operations that a SPECIFIC quantum processor can physically perform. A classical Python program just runs on the CPU directly; a quantum program must be reshaped, stage by stage, to fit the exact chip it will run on.

Flow comparison:

Classical Python program: Python code --> Python runtime on the CPU --> result

```text
     Qiskit program on real quantum hardware:
       Python code on the CPU --> quantum circuit --> transpiler -->
       quantum controller --> physical qubits --> measured bits
```

```text
   The extra layers, with a concrete example (circuit.cx(0, 1) - a CNOT
   gate, Q7, between logical qubits 0 and 1):
   Extra layer              | What it does                                    | Example with circuit.cx(0, 1)
   ---------------------------+-----------------------------------------------+---------------------------------------------
   Quantum transpiler         | Rewrites the circuit using gates the device   | It might map your qubits 0 and 1 to chip
                              | supports, and maps your circuit's qubit       | qubits 5 and 6, then rewrite CX into gates
                              | numbers to physical qubits on the chip         | that chip actually supports natively
   Quantum controller         | Turns those hardware-specific gate            | On a superconducting device (FAQ Q.15), it
                              | instructions into precisely timed control     | uses calibrated microwave pulses to carry
                              | signals, and reads the measurement signals    | out the gate sequence (Q26)
                              | back                                           |
   Quantum processor (QPU)    | The physical qubits respond to those          | Your Python program can receive a result
                              | signals; measurement results are converted    | such as "00" or "11" from the full H + CX
                              | to ordinary bits and returned to your program | circuit
```

Where "binary" actually stops being binary (frequently asked): the
gate instructions can still be stored and sent as ordinary BINARY data
(e.g. as OpenQASM text or a circuit description) all the way up to the
controller - nothing physical has happened yet. The REAL transition
from "digital instructions" to "physical analog signals" happens AT
the controller (FAQ Q.15): it takes those digital instructions and
produces the actual physical pulses that act on the qubits. Everything
before the controller is still just classical data being passed along;
only that final step - pulse generation - is where a physical control
signal is actually produced.

Interview one-liner: "A classical program only needs the CPU; a
quantum program needs the transpiler to remap and rewrite the circuit
for the exact chip, the quantum controller to turn that into precisely
timed physical pulses, and the QPU to physically respond and be
measured - and right up until the controller, everything is still
ordinary binary data; the controller is the one specific point where
'digital instruction' actually becomes a 'physical signal'."

### ▾ Q3. What is a qubit? How is it different from a classical bit? Explain superposition.

#### Classical bit

**Definition:** A unit of information that is definitely either 0 or 1 at any given time - never both.
**Example:** A light switch - fully OFF or fully ON, nothing in between.

#### Qubit (quantum bit)

**Definition:** A unit of quantum information that can exist in a SUPERPOSITION of |0> and |1> at the same time, described as a weighted combination alpha|0> + beta|1>, where |alpha|^2 and |beta|^2 are the probabilities of measuring 0 or 1.
**Example:** A spinning coin while it is still in the air - calling it "heads" or "tails" doesn't fit until it lands. (Imperfect analogy: a spinning coin is just uncertain to US; a qubit's superposition is a real physical state, not hidden knowledge - see Q5 and FAQ Q.1.)

#### Qubit - simple plain-language definition

**Definition:** A qubit can be in a superposition of 0 and 1 before it is measured; after measurement, it becomes either 0 or 1.
**Where qubits come from:** In a quantum computer, your Python/Qiskit code does NOT create qubits - the qubits already exist inside the quantum hardware. Your code only tells that hardware how to PREPARE, CONTROL, ENTANGLE, and MEASURE those existing qubits (see Q1's execution chain).
How qubits are physically made : Qubits are not manufactured like normal computer chips alone; they are created by controlling very tiny quantum systems. Common methods use superconducting circuits, trapped ions, photons, and electron spins (Q17 covers these physical implementations in depth).

#### Superposition

**Definition:** A qubit holding a combination of both basis states |0> and |1> simultaneously, with amplitudes that determine the probability of each outcome when measured.
**Rule:** |alpha|^2 + |beta|^2 = 1 (probabilities must add to 1).

```text
   Table:
   Property          | Classical bit            | Qubit
   -------------------+---------------------------+--------------------------------
   Possible states    | 0 or 1 (exactly one)     | alpha|0> + beta|1> (both, weighted)
   Reading the value   | Just look at it, no cost | Measuring forces a collapse to
                       |                           | one definite value (Q5)
   N bits/qubits       | Represent one of 2^N      | Represent a superposition over
   together            | combinations at a time    | all 2^N combinations at once
                       |                           | (but see FAQ Q.1 - this does
                       |                           | NOT mean free parallel answers)
```

Interview one-liner: "A classical bit is always definitely 0 or 1; a
qubit can be in a weighted superposition of both, and N qubits can
represent a superposition over all 2^N combinations simultaneously -
though extracting a useful answer from that superposition is the hard
part, not a given."

##### Q3 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ Q.7** -- How is a quantum computer able to hold ALL possible outcomes at once using qubits, and why does this scale so powerfully - for example, why do 3 qubits give 8 possible patterns and 10 qubits give 1,024?

#### The correct sentence (fixing the common phrasing)

**Definition:** N qubits in superposition can represent all 2^N possible combinations ("patterns") of 0s and 1s SIMULTANEOUSLY, as one combined quantum state - not as 2^N separate copies being computed one by one, but as a single state whose amplitudes cover every pattern at once.
**Simple:** With 3 qubits, there are 2^3 = 8 possible patterns (000, 001, 010, 011, 100, 101, 110, 111), and a 3-qubit superposition can hold all 8 at the same time. With 10 qubits, there are 2^10 = 1,024 possible patterns, and a 10-qubit superposition can hold all 1,024 at once.

Why it's 2^N, not just N (frequently asked): each ADDITIONAL qubit
DOUBLES the number of possible patterns, because every existing pattern
can now be paired with that new qubit being either 0 or 1. 1 qubit  -> 2 patterns   (0, 1) 2 qubits -> 2 x 2 = 4 patterns   (00, 01, 10, 11) 3 qubits -> 2 x 4 = 8 patterns   (000, 001, ..., 111) Each new qubit multiplies the count by 2 -> 2^N overall.

```text
   Table - how fast 2^N actually grows:
   Number of qubits (N) | Possible patterns (2^N)          | What this is roughly equal to
   -----------------------+-------------------------------------+---------------------------------------
   1                      | 2                                   | A coin: heads or tails
   2                      | 4                                   | Two coins' combined outcomes
   3                      | 8                                   | (the user's example)
   10                     | 1,024                                | (the user's example)
   20                     | 1,048,576 (~1 million)              | More patterns than seconds in 12 days
   50                     | ~1.13 x 10^15 (~1 quadrillion)      | More than the number of grains of
                          |                                      | sand on most beaches
   300                    | ~2 x 10^90                           | More than the estimated number of
                          |                                      | atoms in the entire observable
                          |                                      | universe (~10^80)
```

```text
   Why this makes quantum computing "powerful" (and the honest caveat):
   What 2^N scaling gives you                         | The honest caveat (ties to Q2 and Q10)
   ------------------------------------------------------+-----------------------------------------------
   Representing an exponentially large space of         | A single MEASUREMENT still only returns ONE
   possibilities using only N qubits - a classical      | pattern out of the 2^N, chosen randomly based
   computer would need to spend 2^N worth of memory/    | on probability (Q5) - so just HOLDING all
   time to even write down every pattern separately     | patterns is not, by itself, useful (Q10's myth)
   Simulating quantum systems (molecules, materials)     | Turning that held superposition into a USEFUL
   naturally, because the real system IS this large,    | answer needs quantum gates to build
   exponential space to begin with (Q2's "why needed")  | INTERFERENCE (FAQ Q.5) that makes the right
                                                         | pattern's probability dominate BEFORE measuring
   Algorithms like Grover's (Q13) and Shor's (Q14)       | These speedups exist only for specific problems
   exploiting this exponential space for a proven        | with the right mathematical structure - most
   speedup over the best known classical algorithms      | problems have no known way to exploit it (Q10)
```

Connecting back to why classical computers struggle (Q2): to classically
track a 300-qubit superposition exactly, you would need to store a
probability amplitude for each of its ~2x10^90 patterns - far more
numbers than there are atoms in the observable universe to even write
them on. A 300-qubit quantum computer holds that same information
physically, in just 300 qubits, because it does not need to write the
patterns down one by one - it IS in all of them, as amplitudes, at once.

Interview one-liner: "Each extra qubit doubles the number of
simultaneously-held patterns, so N qubits give 2^N patterns at once -
3 qubits give 8, 10 qubits give 1,024, and by 300 qubits you've already
passed the number of atoms in the observable universe. That exponential
capacity is where quantum computing's power comes from structurally -
but turning 'holding every pattern at once' into 'reading out the one
useful pattern' still needs interference and the right problem
structure, which is exactly what Q10 and FAQ Q.5 cover."

**FAQ Q.8** -- Compare quantum computer hardware design with classical computer hardware design, part by part, so it's clear WHY the hardware itself is what makes quantum computing more powerful (not just clever software).

#### Why the POWER comes from the hardware, not a smarter program

**Definition:** A classical computer's power comes from how FAST and how MANY transistors you pack in - each transistor only ever holds one bit (0 or 1). A quantum computer's power comes from a DIFFERENT physical design - each qubit is built from a genuinely quantum object (a superconducting circuit, a trapped ion, a photon) that can hold superposition (FAQ Q.7) as a real physical property, not as a programming trick layered on top.
**Simple:** You cannot get 2^N simultaneous patterns out of ordinary transistors by writing clever software - the transistor's physical design itself forces it to be definitely 0 OR 1. Getting superposition requires swapping the transistor for a completely different physical component.

```text
   Part-by-part hardware comparison:
   Hardware part               | Classical computer                          | Quantum computer                              | Why the difference matters
   ------------------------------+------------------------------------------------+--------------------------------------------------+---------------------------------------------
   Basic switching element      | Transistor - a tiny on/off electrical switch  | Qubit - a superconducting circuit / trapped    | The transistor is built to SETTLE into one
                                | etched in silicon; always settles to a        | ion / photon that can be put into a weighted   | of two states; the qubit's physical design
                                | definite ON (1) or OFF (0)                     | mix of both basis states (Q3) and stay there   | PRESERVES the in-between mixed state instead
                                |                                                | until disturbed                                 | of collapsing it - that is superposition
   "Processor" / logic layer    | CPU/ALU - fixed logic gates (AND, OR, NOT)    | Quantum processor - qubits manipulated by       | Classical gates combine definite 0/1 inputs;
                                | wired from transistors, combine definite       | precisely timed microwave pulses (super-        | quantum gates rotate/mix probability
                                | 0/1 inputs into definite 0/1 outputs           | conducting) or laser pulses (trapped ions) that | amplitudes (Q7), which is how interference
                                |                                                | implement gates like Hadamard/CNOT (Q7)         | (FAQ Q.5) gets built up
   Memory                       | RAM/SSD - transistors/capacitors hold a       | No persistent "quantum RAM" yet - a qubit's     | Classical memory can sit idle for years;
                                | charge indefinitely; data survives idle time  | quantum state must be used almost immediately,  | a quantum state decays (decoheres, Q11) in
                                |                                                | or it decays (decoherence, Q11)                 | microseconds to milliseconds on today's chips
   Operating environment        | Room temperature; works inside a normal      | Near absolute zero (~15 millikelvin, colder     | Any stray heat/vibration/electromagnetic
                                | laptop/phone case                              | than deep space) for superconducting qubits,    | noise acts like an unwanted "measurement"
                                |                                                | or ultra-high vacuum + lasers for trapped ions  | that collapses the superposition (Q11)
   Isolation / shielding        | Basic metal casing is enough                  | Dilution refrigerators, vibration isolation,    | The qubit's "special power" (superposition/
                                |                                                | magnetic/electromagnetic shielding              | entanglement) is also exactly what makes it
                                |                                                |                                                  | fragile - isolation protects that power
   Control & readout layer      | The CPU IS the whole computer - no separate   | An ordinary CLASSICAL computer still sits       | A quantum computer is always a HYBRID
                                | "controller" needed                           | alongside, sending the precise pulse            | system - it cannot program or read itself;
                                |                                                | sequences in and reading the collapsed          | it needs a classical "front end" to drive it
                                |                                                | classical result out (Q5's measurement)         | and interpret the output
   Error handling                | Rare bit-flip errors; simple parity/ECC      | High native error rates; needs quantum error    | The extreme isolation requirements above
                                | codes with little overhead                     | correction (Q12) spreading ONE reliable         | mean errors are common - QEC's physical-to-
                                |                                                | logical qubit across many noisy physical ones   | logical qubit overhead is a hardware cost
   How you "add more power"     | Add more transistors/cores - each one adds    | Add more qubits - each GOOD qubit DOUBLES the   | This is the crux: classical scaling is
                                | capacity LINEARLY (one more bit of state      | number of simultaneously-held patterns (FAQ     | additive, quantum scaling is multiplicative
                                | per transistor)                                | Q.7) - but also multiplies the noise/crosstalk  | (2^N) - straight from the hardware's physics,
                                |                                                | challenges, making it hard to scale cleanly     | not from any algorithm
```

Simple analogy for the whole hardware comparison: a classical computer
is like a huge wall of light switches - reliable, cheap, each one is
simply ON or OFF, and you can check any switch any time without
disturbing the others. A quantum computer is like a wall of SPINNING
coins in a sealed, vibration-free, near-freezing room - each one is
genuinely "in-between" while spinning (that's the source of its power),
but the room must be kept this extreme just to stop them from settling
early, and the moment you look at one (measure it), it stops spinning
and becomes an ordinary coin.

Interview one-liner: "Classical power comes from packing in more
transistors that each reliably hold one definite bit; quantum power
comes from swapping the transistor for a qubit whose PHYSICAL design
preserves superposition and lets gates build interference - that same
physical property is also why quantum hardware needs extreme cooling,
isolation, and error correction that classical hardware never needed,
and why a quantum computer is always paired with an ordinary classical
computer to control and read it."

**FAQ Q.9** -- For classical computers we use programming languages like Java and Python - what language(s) and framework(s) are actually used to program a quantum computer?

#### The key difference in HOW you program it

**Definition:** Unlike classical programming, there is no single dominant "quantum programming language" that replaces Python or Java - instead, almost every major quantum framework is a PYTHON LIBRARY: you write ordinary Python that BUILDS a description of a quantum circuit (which qubits, which gates, in what order), then that description is sent to either a simulator or real quantum hardware, and the CLASSICAL result comes back into your Python program.
**Simple:** You don't "write quantum code" the way you write Java - you write normal Python that DESIGNS a circuit diagram (like the ones in Q7), and a classical computer (FAQ Q.8's control layer) carries that design out on the real qubits.

```text
   Major quantum languages/frameworks:
   Framework       | Developed by | Type                           | What it's best known for
   -----------------+---------------+---------------------------------+------------------------------------------
   Qiskit          | IBM           | Python library                 | Most widely used/taught; runs on IBM
                   |               |                                 | Quantum hardware and local simulators
   Cirq            | Google        | Python library                 | Built for Google's own NISQ-era chips
                   |               |                                 | (e.g. Sycamore)
   Q#              | Microsoft     | A dedicated, standalone quantum | Part of the Quantum Development Kit;
                   |               | programming LANGUAGE (not just  | integrates with .NET/C#, not Python
                   |               | a Python library)               |
   PennyLane       | Xanadu        | Python library                 | Focused on quantum MACHINE LEARNING -
                   |               |                                 | lets quantum circuits be "trained" like
                   |               |                                 | neural network layers
   Amazon Braket   | AWS           | Python library (SDK)           | Cloud access to MULTIPLE vendors' real
   SDK             |               |                                 | hardware (IonQ, Rigetti, etc.) from one
                   |               |                                 | account
   Ocean SDK       | D-Wave        | Python library                 | For QUANTUM ANNEALING (Q16), not
                   |               |                                 | gate-based circuits - different problem
                   |               |                                 | style (optimization)
   pyQuil / Forest | Rigetti       | Python library                 | Rigetti's own quantum cloud platform
```

Why Python specifically (frequently asked): Python is easy to prototype
in, has huge scientific-computing libraries (NumPy, used for the
underlying amplitude/matrix maths) already built, and - crucially - the
classical control computer (FAQ Q.8) has to run SOME ordinary language
anyway, so framework authors just picked the most popular one for
quick adoption rather than inventing something new. Q# is the
exception, built as its own language specifically because Microsoft
wanted strong compile-time checks on quantum-specific concepts (like
making sure a qubit isn't accidentally "cloned" - the no-cloning
theorem, Q6).

Interview one-liner: "There's no 'quantum Java' - almost every quantum
framework (Qiskit, Cirq, PennyLane, Braket) is a Python library you use
to BUILD a circuit description in ordinary Python, which a classical
control computer then carries out on real qubits or a simulator; Q# is
the one notable exception, a dedicated language built by Microsoft
specifically to catch quantum-specific mistakes at compile time."

**FAQ Q.10** -- Give a simple quantum computing programming example - write an actual program.

#### The simplest possible quantum program - putting ONE qubit into

superposition
**Definition:** The smallest meaningful quantum program applies a single Hadamard gate (Q7) to one qubit (turning its definite |0> into a 50/50 superposition, Q3) and then measures it - running this many times should show roughly half 0s and half 1s, proving real superposition instead of a fixed answer.
**Simple:** This is the "Hello World" of quantum computing - simpler than the Bell-state (entanglement) example in FAQ Q.2, because it uses only ONE qubit and ONE gate.

Full working example (Qiskit, Python):

from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Step 1: build a 1-qubit circuit
qc = QuantumCircuit(1, 1)        # 1 qubit, 1 classical bit for the result
qc.h(0)                          # Hadamard gate -> superposition (Q3, Q7)
qc.measure(0, 0)                 # measure -> collapses to a definite 0 or 1

# Step 2: run it on a simulator, 1000 times ("shots")
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()
print(counts)
# Example output: {'0': 497, '1': 503}
# Roughly 50/50 - proof the qubit was genuinely in superposition
# before measurement, not secretly "always 0" or "always 1".

Step-by-step trace (matches the math from Q3):
**Start:** |0>
| After qc.h(0)  : ( | 0> + | 1>) / sqrt(2)      <- superposition |
|---|---|---|
| After measure  : collapses randomly to | 0> (50%) or | 1> (50%) |

What changes for a SLIGHTLY bigger example (3 qubits, connecting to
**FAQ Q.7** -- 's "8 possible patterns"):

qc3 = QuantumCircuit(3, 3)
qc3.h(0)                         # put qubit 0 into superposition
qc3.h(1)                         # put qubit 1 into superposition
qc3.h(2)                         # put qubit 2 into superposition
qc3.measure([0, 1, 2], [0, 1, 2])

result3 = simulator.run(qc3, shots=1000).result()
print(result3.get_counts())
# Example output (roughly equal across all 8 patterns):
# {'000': 128, '001': 119, '010': 131, '011': 118,
#  '100': 127, '101': 121, '110': 130, '111': 126}
# All 8 patterns from FAQ Q.7 show up roughly equally often, because
# 3 independent Hadamard gates put all 3 qubits into superposition at
# once, covering all 2^3 = 8 combinations.

What you would need to ACTUALLY run this on real hardware (not just a
simulator): a free IBM Quantum account (or AWS Braket / Google Cirq
account), then simulator.run(...) is swapped for a line that submits
the same circuit to a real quantum device over the cloud - the Python
code describing the circuit barely changes, only where it's sent to.

Interview one-liner: "A minimal quantum program is just a few lines -
build a circuit, apply a Hadamard to create superposition, measure, and
run it many times on a simulator or real hardware - the ~50/50 split in
the results is the actual proof that superposition happened, not just a
theoretical claim; the same code structure scales up to the Bell-state
entanglement example in FAQ Q.2 and the 8-pattern example from FAQ Q.7."

**FAQ Q.12** -- [Network Partitioning] WAP: Three devices A, B, and C are connected as A - B - C. Write a Python program using Qiskit to split the devices into two groups so that the maximum number of links connect devices in DIFFERENT groups. Print the best group assignment and the number of links that cross between the groups.

#### The problem - Max-Cut graph partitioning

**Definition:** Split a graph's nodes into two groups so that the MAXIMUM number of edges/links go BETWEEN the two groups (an edge with both ends in the SAME group doesn't count). This is the classic "Max-Cut" problem - easy for 3 nodes, but NP-hard to solve exactly as graphs get large.
**Example:** Splitting office seating into two zones so the most "noisy pairs" of coworkers end up in DIFFERENT zones.

#### How a QAOA-style circuit encodes this problem

**Definition:** Each device becomes ONE qubit; its measured 0/1 outcome IS its group assignment. Each LINK (edge) becomes an RZZ "cost" gate between its two qubits - this gate shifts the relative PHASE between outcomes where the two qubits end up the SAME vs DIFFERENT, which interference (FAQ Q.5) then turns into a higher MEASUREMENT PROBABILITY for the better (more-cut) assignments. A final layer of RX "mixer" gates lets the circuit explore between classical outcomes instead of collapsing to one fixed answer.
**Simple:** h(range(3)) starts in superposition over all 2^3 = 8 possible group assignments (FAQ Q.7); the rzz gates "lean" the probabilities toward assignments that cut more links; the final probabilities_dict() readout shows which assignment(s) that leaning actually favoured.

Verified code (confirmed working, Qiskit, Python):

from math import pi

from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector

# Qubits 2, 1, 0 represent A, B, C in the displayed bit string.
circuit = QuantumCircuit(3)
circuit.h(range(3))

# QAOA cost layer. Each gate represents one link.
circuit.rzz(-pi / 4, 2, 1)     # link A-B
circuit.rzz(-pi / 4, 1, 0)     # link B-C

# QAOA mixer layer.
circuit.rx(pi / 4, range(3))

probabilities = Statevector.from_instruction(circuit).probabilities_dict()
most_likely = max(probabilities.values())

for bits, probability in sorted(probabilities.items()): if abs(probability - most_likely) < 1e-9: a, b, c = bits crossing_links = int(a != b) + int(b != c) print(f"{bits}: {crossing_links} of 2 links cross the partition")

Actual verified output (run on a real Qiskit simulator):

010: 2 of 2 links cross the partition
101: 2 of 2 links cross the partition

Why this is the CORRECT answer: "010" means A=0, B=1, C=0 - so A and C
are in the SAME group and B is ALONE in the other group. That cuts
BOTH links (A-B and B-C), which is the maximum possible for this
3-node path graph (2 out of 2 edges). "101" is the same split with the
group LABELS flipped (0 and 1 swapped) - naturally just as good, which
is why the circuit assigns it equal probability too. Checking all 8
possibilities confirms it: putting the MIDDLE node of a path alone
always cuts every edge, which is the best any split can do here.

Interview one-liner: "Each device is a qubit, each link is an RZZ gate
that biases outcomes toward being 'cut', and a mixer layer lets
interference turn that bias into higher measurement probability for
better splits - reading out the most probable bitstring(s) gives the
Max-Cut answer directly; here, isolating the middle device B cuts both
links, which the circuit correctly favours with ~31% probability
versus far lower probabilities for worse splits."

**FAQ Q.13** -- [Sensor Classification] WAP: A machine reports a sensor reading of 0.20. Its reference readings are 0.10 for Normal and 1.50 for Warning. Write a Python program using Qiskit to encode each reading as a one-qubit state. Compare the machine's reading with both reference states, print both similarity scores, and predict the label with the higher score.

#### The problem - classifying data using quantum state similarity

**Definition:** Encode each numeric reading as a single qubit's state (an "angle encoding"), then measure how SIMILAR the machine's state is to each reference state - predicting whichever reference is most similar. This is a tiny, toy example of the idea behind quantum machine learning (QML, FAQ Q.9) "quantum kernel" methods.
**Simple:** It's nearest-neighbour classification (like Q75's KNN, from the Machine Learning subject), except "distance" is measured using quantum states instead of ordinary numbers.

#### How the encoding and similarity score work

**RY encoding:** circuit.ry(value, 0) rotates the qubit from |0> by "value" radians around the Y-axis of the Bloch sphere (Q9). A bigger value moves the state further away from |0> and closer to |1>. Readings with CLOSE numeric values end up CLOSE together on the Bloch sphere.
**Similarity:** reference.inner(reading) computes the quantum states' INNER PRODUCT (overlap); squaring its absolute value gives the quantum state FIDELITY - a standard similarity score between 0 (completely different/orthogonal states) and 1 (identical states).

Verified code (confirmed working, Qiskit, Python):

from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector

def encode_reading(value): circuit = QuantumCircuit(1) circuit.ry(value, 0) return Statevector.from_instruction(circuit)

reading = encode_reading(0.20)
references = {"Normal": 0.10, "Warning": 1.50}
scores = {}

for label, value in references.items(): reference = encode_reading(value) scores[label] = abs(reference.inner(reading)) ** 2 print(f"{label} similarity: {scores[label]:.3f}")

print("Predicted class:", max(scores, key=scores.get))

Actual verified output (run on a real Qiskit simulator):

Normal similarity: 0.998
Warning similarity: 0.634
Predicted class: Normal

Why this is the correct prediction: the reading (0.20 radians) is very
close to the Normal reference (0.10 radians), so their Bloch-sphere
positions are nearly the same qubit state - giving a near-1.0 fidelity
(0.998). The Warning reference (1.50 radians) is much farther away in
angle, so its state has rotated noticeably further from the reading's
state, giving a visibly lower fidelity (0.634). Since 0.998 > 0.634,
the program correctly predicts "Normal" - matching the fact that 0.20
is numerically much closer to 0.10 than to 1.50.

Caveat worth knowing (frequently asked): this single-qubit "angle
encoding" is a simple TEACHING example, not how production QML systems
necessarily encode real data - but the core idea is the same one used
in quantum kernel methods: embed classical data as quantum states, and
use their overlap/fidelity as a similarity measure for classification,
the same way a classical kernel method uses a distance function (Q76).

Interview one-liner: "Encoding a number as a qubit's rotation angle
turns 'how similar are two readings' into 'how much do two quantum
states overlap' - fidelity near 1 means nearly identical states (close
readings), fidelity near 0 means nearly orthogonal states (very
different readings); picking the reference with the highest fidelity
is quantum similarity-based classification in its simplest form."

**FAQ Q.14** -- [Credit-Risk Modeling] WAP: Suppose a downturn has a 20% chance of occurring. The probability of a borrower defaulting is 5% in normal conditions and 25% in a downturn. Write a Python program using Qiskit that encodes these scenarios into two qubits and computes the overall default probability.

#### The problem - total (conditional) probability

**Definition:** Find the OVERALL chance of default by combining the chance of each economic scenario with the chance of default WITHIN that scenario - the law of total probability (the same reasoning behind Bayes' theorem, see Q39 in the Mathematics/AI/ML/Data-Science subject): P(default) = P(normal)*P(default|normal) + P(downturn)*P(default|downturn)
**Classical answer:** 0.80 x 0.05 + 0.20 x 0.25 = 0.04 + 0.05 = 0.09 = 9%.
**Example:** A bank's overall default rate blends its "quiet year" default rate with its "recession year" default rate, weighted by how likely each kind of year is.

#### How two qubits encode a conditional probability table

**Definition:** Qubit 0 encodes WHICH scenario occurred (downturn or normal); qubit 1 encodes WHETHER the borrower defaults, but its rotation angle is made to DEPEND on qubit 0 using a controlled rotation - so qubit 1's effective probability of being |1> changes based on qubit 0's value, exactly like a conditional probability P(default | scenario).
probability_angle(p) = 2*asin(sqrt(p)) : the RY rotation angle that makes a qubit starting at |0> have EXACTLY probability p of being measured as |1> afterward (this inverts the RY rotation's own probability formula).

Step by step:
1. circuit.ry(probability_angle(0.20), 0) -> qubit 0 now reads |1> (downturn) with probability 0.20, and |0> (normal) with probability 0.80.
2. circuit.ry(normal_angle, 1) -> qubit 1 is first rotated as if conditions were ALWAYS normal, giving it probability 0.05 of being |1> (default) so far.
3. circuit.cry(downturn_angle - normal_angle, 0, 1) -> a CONTROLLED rotation that fires ONLY when qubit 0 = |1> (downturn): it ADDS just enough extra rotation to qubit 1 so that, conditioned on a downturn, its probability of |1> becomes exactly 0.25 instead of 0.05. When qubit 0 = |0> (normal), this gate does nothing, leaving qubit 1 at 0.05.
4. state.probabilities([1])[1] -> reads qubit 1's MARGINAL probability of being |1>, which quantum superposition automatically sums over BOTH values of qubit 0, weighted by qubit 0's own probability - this marginal sum IS the law of total probability, computed by the circuit's physics rather than by a manual weighted-sum formula.

Verified code (confirmed working, Qiskit, Python):

from math import asin, sqrt

from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector

def probability_angle(probability): return 2 * asin(sqrt(probability))

circuit = QuantumCircuit(2)

# Qubit 0 represents whether a downturn occurs.
circuit.ry(probability_angle(0.20), 0)

# Qubit 1 represents whether the borrower defaults.
normal_angle = probability_angle(0.05)
downturn_angle = probability_angle(0.25)

circuit.ry(normal_angle, 1)
circuit.cry(downturn_angle - normal_angle, 0, 1)

state = Statevector.from_instruction(circuit)
default_probability = state.probabilities([1])[1]

print(f"Overall default probability: {default_probability:.1%}")

Actual verified output (run on a real Qiskit simulator):

Overall default probability: 9.0%

Verified against the classical calculation: matches 9% exactly. The
full joint distribution (checked directly from the statevector) also
matches every classical term in the formula precisely: P(normal, no default)   = 0.80 x 0.95 = 0.76 P(downturn, no default) = 0.20 x 0.75 = 0.15 P(normal, default)      = 0.80 x 0.05 = 0.04 P(downturn, default)    = 0.20 x 0.25 = 0.05 (0.04 + 0.05 = 0.09, the 9% answer - the two "default" rows are exactly the terms the law of total probability adds together.)

Why real quantum finance goes further (as the problem statement
hints): this 2-qubit toy circuit computes an exact answer instantly
because it only has 2 scenarios. Real risk models have THOUSANDS of
correlated scenarios (interest rates, defaults across many borrowers,
market shocks), where classical Monte Carlo simulation needs MANY
random samples to estimate the probability accurately. Quantum
AMPLITUDE ESTIMATION (a cousin of Grover's algorithm, Q13) can estimate
such a probability with QUADRATICALLY FEWER samples than classical
Monte Carlo for the same precision - this is the actual, active area of
quantum finance research the problem statement is pointing to; this
exercise is the simplest possible version of the ENCODING step that
those larger amplitude-estimation pipelines are built on.

Interview one-liner: "A controlled rotation lets one qubit's
probability of being |1> depend on another qubit's value, so encoding
a scenario probability on qubit 0 and a conditional default
probability on qubit 1 makes the circuit's own physics compute the law
of total probability - reading qubit 1's marginal probability gives
the exact 9% blended default rate; real quantum finance scales this
same encoding idea up with amplitude estimation for a quadratic speedup
over classical Monte Carlo on much larger risk models."

### ▾ Q7. Explain the common quantum gates - Pauli-X, Hadamard, and CNOT. Trace a small example through each.

#### Quantum gate

**Definition:** A reversible operation that transforms a qubit's state, the quantum equivalent of a classical logic gate (AND, OR, NOT) - but, unlike most classical gates, always reversible.

#### Pauli-X gate (quantum NOT)

**Definition:** Flips |0> to |1> and |1> to |0> - the direct quantum analog of a classical NOT gate.
**Example:** X|0> = |1>,  X|1> = |0>.

#### Hadamard gate (H)

**Definition:** Puts a definite |0> or |1> into an EQUAL superposition of both - the gate that actually creates superposition from scratch.
**Example:** H|0> = (|0> + |1>) / sqrt(2)   -> measuring now gives 0 or 1 each with 50% probability. H|1> = (|0> - |1>) / sqrt(2)   -> also 50/50, but with a different relative sign (phase) that matters for later interference.

#### CNOT gate (Controlled-NOT, two-qubit gate)

**Definition:** Flips the TARGET qubit only if the CONTROL qubit is |1>; otherwise leaves the target unchanged. This is the gate that creates entanglement between two qubits.
| Example    : CNOT | 10> = | 11>   (control=1, so target flips 0->1) |
|---|---|---|
| CNOT | 00> = | 00>   (control=0, so target stays 0) |

Tiny worked example - building a Bell (entangled) pair: Start:           |00> Apply H to qubit 1:  (|0> + |1>)/sqrt(2)  (tensor) |0> =  (|00> + |10>) / sqrt(2) Apply CNOT (qubit1=control, qubit2=target): =  (|00> + |11>) / sqrt(2)     <- Bell state
Now the two qubits are entangled: measuring qubit 1 as 0 instantly
means qubit 2 MUST also be 0 if measured; both 1 means qubit 2 is 1 -
they are never found in mixed outcomes (01 or 10) for this particular
Bell state. (Full step-by-step walkthrough in FAQ Q.2.)

Interview one-liner: "Pauli-X is quantum NOT, Hadamard creates
superposition out of a definite state, and CNOT is the two-qubit gate
that creates entanglement by conditionally flipping one qubit based on
another - H followed by CNOT on two qubits is the standard recipe for
building a Bell pair."

### ▾ Q8. Explain a quantum circuit. How does it differ from a classical logic circuit?

#### Quantum circuit

**Definition:** A sequence of quantum gates applied to a set of qubits, drawn left-to-right as horizontal "wires" (one per qubit) with gate boxes on them, ending in a measurement.
Example    :

```text
     q0: --[H]----*------[Measure]
                  |
     q1: ---------X------[Measure]
```

(This is the Bell-state circuit from Q7: Hadamard on q0, then CNOT
with q0 as control and q1 as target, then measure both.)

```text
   Comparison with classical logic circuits:
   Aspect              | Classical logic circuit        | Quantum circuit
   ---------------------+----------------------------------+-------------------------------
   Gates                | AND, OR, NOT, XOR (often         | Must be REVERSIBLE (H, X, CNOT,
                        | irreversible, e.g. AND loses      | etc.) - you can always run the
                        | information)                      | circuit backwards
   Wires carry          | Definite 0s and 1s                | Superpositions / complex
                        |                                    | amplitudes
   Copying mid-circuit  | Freely allowed (fan-out a wire)   | Not allowed (no-cloning, Q6)
   Reading a value       | Free, no side effect              | Measurement collapses the state,
   mid-circuit           |                                    | destroying superposition (Q5)
   Output                | Deterministic (same input ->      | Probabilistic - the SAME circuit
                        | same output, always)               | run repeatedly can give different
                        |                                    | measured outcomes; algorithms
                        |                                    | often run many times (shots)
```

Interview one-liner: "A quantum circuit looks like a classical circuit
diagram, but every gate must be reversible, values are probability
amplitudes rather than fixed bits, you cannot copy a wire mid-circuit,
and the final readout is probabilistic - so quantum programs are usually
run many times ('shots') to build up a probability distribution of
answers."

### ▾ Q9. What is the Bloch sphere? Why is it used to visualize a single qubit?

#### Bloch sphere

**Definition:** A 3D sphere used to visualize the state of a SINGLE qubit - the north pole represents |0>, the south pole represents |1>, and every other point on (or inside, for "mixed" states) the sphere's surface represents a possible superposition, with its position encoding both the probability split and the relative phase.
**Example:** Like a globe where the North Pole = "definitely 0", the South Pole = "definitely 1", and the equator = "50/50 superposition" - a gate like Hadamard is literally a ROTATION of the point on this sphere.
Limitation (frequently noted): the Bloch sphere only works for ONE
qubit - it cannot visualize multi-qubit entangled states directly,
since entanglement is a property of the COMBINED system, not any single
qubit's individual sphere position.

Interview one-liner: "The Bloch sphere is a visualization tool for a
single qubit's state, where quantum gates correspond to rotations of a
point on the sphere - it's a great teaching tool but breaks down for
multi-qubit entangled states, which need a higher-dimensional
description."

### ▾ Q27. How are qubits actually generated, and how do they get processed through each step of the flow, from fabrication all the way to a measured 0 or 1?

#### Two different things people mix up: "generating" a qubit vs "running"

a circuit on it
**Definition:** A qubit is not generated by your program - it is a physical object that is FABRICATED and CALIBRATED once, ahead of time, inside the quantum hardware. Your Qiskit program never creates that qubit; it only sends it instructions, each time you run a circuit, telling it how to be prepared, manipulated, entangled, and measured (Q3's "where qubits come from" box).

#### Full flow - from fabrication to a measured result

Flow:

```text
     Qubit fabrication and calibration
            |
     Physical qubits exist in quantum hardware
            |
     Python + Qiskit code
            |
     Quantum circuit (H, X, CNOT, measure - Q7, Q8)
            |
     Qiskit transpiler
            |
     Hardware-specific quantum circuit
            |
     Pulse instructions (control qubit states)
            |
     Control electronics generate signals
            |
     Existing physical qubits are initialized, manipulated, and entangled
            |
     Measurement gives 0 or 1 (Q5)
```

```text
   Stage-by-stage explanation:
   Stage                               | What actually happens at this stage
   --------------------------------------+---------------------------------------------------
   Qubit fabrication and calibration     | Done ONCE, long before any program runs: a chip
                                         | manufacturer builds the physical qubits (Q17 -
                                         | superconducting circuits, trapped ions, photons,
                                         | spins) and calibrates each one's exact operating
                                         | frequencies and gate timings
   Physical qubits exist in quantum     | The qubits now sit idle inside the hardware,
   hardware                             | ready to be used - this is the hardware a cloud
                                         | provider (IBM Quantum, AWS Braket, Azure Quantum)
                                         | gives you access to; you never build this part
   Python + Qiskit code                 | You write ordinary Python describing WHAT you want
                                         | done (FAQ Q.9) - no qubits are touched yet, this is
                                         | still plain classical code on your own computer
   Quantum circuit (H, X, CNOT,         | Your code builds an ABSTRACT circuit diagram -
   measure)                             | which gates, on which logical qubits, in what order
                                         | (Q7, Q8) - still just a data structure, not hardware
   Qiskit transpiler                    | Rewrites that abstract circuit to use only the
                                         | gates THIS chip natively supports, and maps your
                                         | logical qubits onto specific physical qubits based
                                         | on which ones are actually wired together (Q1)
   Hardware-specific quantum circuit    | The transpiled, chip-ready version of your circuit -
                                         | still a digital description, not yet a physical
                                         | signal (Q1's "right up until the controller,
                                         | everything is still ordinary binary data")
   Pulse instructions (control qubit    | The quantum controller converts each hardware gate
   states)                              | into a precise TIME-BASED control instruction - see
                                         | the pulse-instruction definition below
   Control electronics generate         | Microwave, laser, or magnetic-pulse generators
   signals                              | physically produce the exact signal each pulse
                                         | instruction specifies, and route it to the right
                                         | physical qubit
   Existing physical qubits are         | The ALREADY-EXISTING physical qubits (fabricated at
   initialized, manipulated, and        | the very first stage) absorb these signals, which
   entangled                            | puts them into |0>, rotates them into superposition,
                                         | or entangles them with other qubits (Q3, Q7)
   Measurement gives 0 or 1             | A readout signal collapses each qubit's state
                                         | (Q5), and the hardware reports back an ordinary
                                         | classical bit - 0 or 1 - for your Python program
```

#### Pulse instructions - plain-language definition

**Definition:** Pulse instructions are time-based control signals that tell the quantum hardware WHEN, for HOW LONG, and with what AMPLITUDE, FREQUENCY, and PHASE to apply a signal to a qubit.
**Example:** Applying a Hadamard gate to a superconducting qubit is not "flipping a switch" - the controller emits one specific microwave pulse, with an exact duration, amplitude, frequency, and phase, calibrated for that one physical qubit on that one chip (Q1).

#### Full worked example (Qiskit, Python) - the same flow, stage by stage,

in code
**Definition:** Stages 1, 2, 7, and 8 (fabrication/calibration, the existing physical qubits, pulse generation, and control electronics) have NO Python equivalent - they are the hardware's own job, already done or done automatically by the backend. The code below only covers the stages a programmer actually writes: 3, 4, 5, 6, 9, and 10.

Verified code (confirmed working, Qiskit, Python):

from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

# STAGE 1: Qubit fabrication and calibration
# Done ONCE, long before this script runs, by the chip manufacturer -
# nothing to write in Python for this stage (Q17).

# STAGE 2: Physical qubits exist in quantum hardware
# AerSimulator stands in here for "the hardware already has qubits
# ready to use"; on real hardware this would be an IBM Quantum backend.
backend = AerSimulator()

# STAGE 3: Python + Qiskit code
# This whole script IS this stage - ordinary classical Python, no
# qubits touched yet.

# STAGE 4: Quantum circuit (H, X, CNOT, measure - Q7, Q8)
qc = QuantumCircuit(2, 2)        # 2 qubits, 2 classical bits for results
qc.h(0)                          # Hadamard -> superposition on qubit 0
qc.x(1)                          # Pauli-X -> flips qubit 1, |0> to |1>
qc.cx(0, 1)                      # CNOT -> entangles qubit 0 (control) # with qubit 1 (target)
qc.measure([0, 1], [0, 1])       # Measurement -> collapses both qubits

print("Abstract circuit (stage 4):")
print(qc.draw())

# STAGE 5: Qiskit transpiler
# Rewrites the circuit using only gates THIS backend natively supports,
# and maps logical qubits 0/1 onto physical qubits (Q1).
transpiled_qc = transpile(qc, backend)

# STAGE 6: Hardware-specific quantum circuit
# The transpiled, chip-ready version - still just a digital
# description, no physical signal has been produced yet (Q1).
print("\nTranspiled, hardware-specific circuit (stage 6):")
print(transpiled_qc.draw())

# STAGE 7: Pulse instructions (control qubit states)
# On REAL hardware, the backend now converts every transpiled gate into
# precisely timed microwave/laser/magnetic pulses. A simulator skips
# this physical step entirely - only real quantum hardware actually
# generates pulses.

# STAGE 8: Control electronics generate signals
# Real signal generators would emit those pulses and route them to the
# correct physical qubit. No Python call corresponds to this - it
# happens inside the physical control hardware.

# STAGE 9: Existing physical qubits are initialized, manipulated, and
# entangled
# The ALREADY-EXISTING qubits (stage 1/2) absorb the pulses and end up
# in the state this circuit describes: qubit 0 in superposition, qubit
# 1 flipped, then the two entangled together by the CNOT.

# STAGE 10: Measurement gives 0 or 1 (Q5)
result = backend.run(transpiled_qc, shots=1000).result()
counts = result.get_counts()
print("\nMeasured results over 1000 shots (stage 10):")
print(counts)

Actual verified output (run on a real Qiskit simulator):

Measured results over 1000 shots (stage 10):
{'10': 499, '01': 501}

Why this is the correct result: only '01' and '10' ever appear - never
'00' or '11' - because the CNOT entangles the qubits so qubit 1 always
comes out OPPOSITE to qubit 0: the Hadamard on qubit 0 makes that
outcome 50/50 random, and the entanglement forces qubit 1 to follow it
every single shot (here, ~500/500, confirming the 50/50 split).

Interview one-liner: "Qubits aren't generated by your program - they're
fabricated and calibrated once, ahead of time, inside the hardware;
running a circuit just sends a sequence of time-based pulse
instructions - each with its own timing, amplitude, frequency, and
phase - that initialize, manipulate, and entangle those already-existing
qubits, ending in a measurement that returns an ordinary 0 or 1."
