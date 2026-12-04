# QUANTUM COMPUTING - QUBITS AND QUANTUM GATES - SYLLABUS TOPIC QUESTIONS

The pipeline every answer below ties back to:

```text
  Qubit fabrication and calibration
          |
  Physical qubits exist in quantum hardware
          |
  Python + Qiskit code
          |
  Quantum circuit (H, X, CNOT, measure)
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
  Measurement gives 0 or 1
```

### Q1. What is a qubit? Define it, and state the role it plays in a quantum computer.

#### Simple theory

A qubit (quantum bit) is the basic unit of quantum information. A
classical bit is always 0 or 1. A qubit can be 0, 1, or a mix of both
at once (superposition) - written alpha|0> + beta|1>.

Role in the diagram: a qubit is NOT created by your code. It sits at
the very top two boxes of the diagram - "Qubit fabrication and
calibration" and "Physical qubits exist in quantum hardware". It is a
real physical object (e.g. a tiny superconducting loop) built by the
hardware maker, long before you ever write Python. Your code only
sends instructions that control this already-existing qubit.

#### Program (comments explain the theory in simple words)

from qiskit import QuantumCircuit

# A qubit is physical hardware, not something Python creates.
# QuantumCircuit(1) just RESERVES 1 qubit slot to send instructions to -
# it is the "Python + Qiskit code" box in the diagram, not the
# "fabrication" box (that already happened inside the real hardware).
qc = QuantumCircuit(1)

print(qc.draw())
# Output: a single empty wire "q: --------"
# The empty wire = the qubit sitting idle, exactly as it waits inside
# real hardware before any gate touches it.

### Q2. What is a quantum state? Define it, and state the role it plays in describing a quantum system (single qubit and multi-qubit).

#### Simple theory

A quantum state is the complete description of what a qubit (or group
of qubits) currently "is" - how much of |0>, how much of |1>, and the
relative phase between them. For N qubits it is one combined
description covering all 2^N possible 0/1 patterns at once.

Role in the diagram: the quantum state is what actually CHANGES as you
move down the diagram. It starts as a fixed state (the physical qubit
sitting idle), and each gate in the "Quantum circuit" box reshapes it,
until "Measurement gives 0 or 1" collapses it to one definite answer.
The state is the thing the whole pipeline exists to manipulate.

#### Program (comments explain the theory in simple words)

from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector

qc = QuantumCircuit(1)
qc.h(0)   # Hadamard gate changes the qubit's STATE from definite |0> # into a 50/50 mix of |0> and |1> (superposition)

# Statevector reads the current quantum state - no hardware, no
# measurement, just the mathematical description at this point.
state = Statevector.from_instruction(qc)
print(state)
# Output: Statevector([0.707+0.j, 0.707+0.j]) -> equal mix of |0>,|1>
# This 2-number list IS the quantum state: it says "50% chance of 0,
# 50% chance of 1" before anything is measured.

### Q3. What is a quantum gate? Define it, and state the role it plays in quantum computation.

#### Simple theory

A quantum gate is an operation that changes a qubit's state - the
quantum version of a classical logic gate (AND, OR, NOT). Unlike most
classical gates, every quantum gate must be reversible (you can always
undo it). Common gates: X (flip), H (create superposition), CNOT
(entangle two qubits).

Role in the diagram: gates are the instructions written inside the
"Quantum circuit (H, X, CNOT, measure)" box. They are the actual
"actions" your Python code describes. Later, the transpiler rewrites
them into gates the real chip supports, and the controller turns each
one into a physical pulse that is sent to the qubit.

#### Program (comments explain the theory in simple words)

from qiskit import QuantumCircuit

qc = QuantumCircuit(1)
qc.x(0)   # X gate = quantum NOT. Flips |0> -> |1>. This one line is # exactly one box inside "Quantum circuit (H, X, CNOT, # measure)" in the diagram - a single gate instruction.

print(qc.draw())
# Output: q: --[X]--
# The box "X" on the wire is the gate - a drawn instruction waiting
# to be turned into a real pulse later in the pipeline.

### Q4. What is a quantum circuit? Define it, and state the role it plays in carrying out a quantum algorithm.

#### Simple theory

A quantum circuit is an ordered sequence of quantum gates applied to
one or more qubits, ending in a measurement. It is drawn as horizontal
wires (one per qubit) with gate boxes placed on them, left to right.

Role in the diagram: the circuit IS the "Quantum circuit (H, X, CNOT,
measure)" box as a whole - the complete plan. Everything after it in
the diagram (transpiler, hardware-specific circuit, pulses, control
electronics) exists only to carry this one plan out on real qubits.

#### Program (comments explain the theory in simple words)

from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# The full circuit: 1 qubit, 1 classical bit to store the result.
qc = QuantumCircuit(1, 1)
qc.h(0)            # gate 1: create superposition
qc.measure(0, 0)   # gate+step: measure -> collapses to 0 or 1

print(qc.draw())
# Output: q: --[H]--[M]--
#         c: ---------=--
# This whole drawing is "the circuit" - a complete, ordered plan.

sim = AerSimulator()
result = sim.run(qc, shots=1000).result()
print(result.get_counts())
# Output example: {'0': 498, '1': 502}
# Running the SAME circuit 1000 times shows the circuit carrying out
# the same plan each time, with a random (not fixed) outcome.

### Q5. How do a qubit, a quantum state, a quantum gate, and a quantum circuit relate to one another - that is, how do they build on top of each other, from a single qubit up to a full circuit?

#### Simple theory

Think of it as four layers, each built from the one before: Qubit     -> the physical object (exists in hardware, diagram box 2) State     -> what that qubit currently "is" (changes as gates act) Gate      -> one action that changes the state Circuit   -> many gates in order, applied to one or more qubits, ending in measurement

In the diagram: the qubit already exists (top of diagram); your
circuit (built from gates) is written in Python; running it changes
the qubit's state step by step; measurement reads the final state out
as 0s and 1s (bottom of diagram).

#### Program (comments explain the theory in simple words)

from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector

qc = QuantumCircuit(1)       # 1 QUBIT reserved (the physical object)

print("State before any gate:", Statevector.from_instruction(qc))
# STATE right now: definitely |0> -> [1, 0]

qc.h(0)                      # one GATE applied: changes the state
print("State after H gate:  ", Statevector.from_instruction(qc))
# STATE changed: superposition -> [0.707, 0.707]

qc.measure_all()             # final step of the CIRCUIT: measure
print(qc.draw())
# The CIRCUIT = qubit + the gate(s) applied to it + the measurement,
# all drawn together as one ordered plan.

### Q6. How is a qubit actually processed, end to end - from fabrication of the physical qubit, through writing a Qiskit circuit, transpilation, and pulse-level control, to the final measured 0 or 1? Walk through each stage of the flow and explain what happens at it.

#### Simple theory - stage by stage, exactly following the diagram

1. Qubit fabrication and calibration Done ONCE, before any program runs. The chip maker physically builds the qubits and tunes their exact operating frequencies.

2. Physical qubits exist in quantum hardware The qubits now sit ready and idle inside the chip, waiting to be used - this is what a cloud provider (e.g. IBM Quantum) gives you access to.

3. Python + Qiskit code You write ordinary Python. No qubit has been touched yet - this is still plain classical code running on your own laptop.

4. Quantum circuit (H, X, CNOT, measure) Your code builds an ABSTRACT plan: which gates, on which qubits, in what order. Still just a data structure, not real hardware action.

5. Qiskit transpiler Rewrites your abstract circuit using only the gates THIS chip actually supports, and maps your qubit numbers onto real physical qubits on the chip.

6. Hardware-specific quantum circuit The rewritten, chip-ready version of your circuit. Still just digital information - no physical signal has happened yet.

7. Pulse instructions (control qubit states) The controller turns each gate into an exact, timed control instruction - WHEN, how LONG, and at what AMPLITUDE/FREQUENCY to send a signal.

8. Control electronics generate signals Real microwave/laser/magnetic-pulse generators produce those exact signals and send them to the correct physical qubit.

9. Existing physical qubits are initialized, manipulated, and entangled The SAME physical qubits from stage 1/2 absorb these signals - this is where superposition and entanglement actually happen physically.

10. Measurement gives 0 or 1 A final readout signal collapses the qubit's state, and the hardware reports back an ordinary classical bit to your program.

#### Program (comments map each code line straight back to the diagram stage)

from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

# STAGE 1: Qubit fabrication and calibration
# Happens once, by the chip manufacturer - nothing to write in Python.

# STAGE 2: Physical qubits exist in quantum hardware
# AerSimulator stands in for "the hardware already has qubits ready".
backend = AerSimulator()

# STAGE 3: Python + Qiskit code
# This whole script is this stage - ordinary classical Python so far.

# STAGE 4: Quantum circuit (H, X, CNOT, measure)
qc = QuantumCircuit(2, 2)     # 2 qubits, 2 classical bits for results
qc.h(0)                       # H gate -> superposition on qubit 0
qc.cx(0, 1)                   # CNOT -> entangles qubit 0 with qubit 1
qc.measure([0, 1], [0, 1])    # measure -> collapses both qubits

print("Abstract circuit (stage 4):")
print(qc.draw())

# STAGE 5: Qiskit transpiler
transpiled_qc = transpile(qc, backend)

# STAGE 6: Hardware-specific quantum circuit
print("\nTranspiled circuit (stage 6):")
print(transpiled_qc.draw())

# STAGE 7: Pulse instructions (control qubit states)
# On REAL hardware, the backend now converts each gate into a timed
# microwave/laser pulse. A simulator skips this physical step.

# STAGE 8: Control electronics generate signals
# Real signal generators would emit and route those pulses. No
# Python call matches this - it is physical hardware's own job.

# STAGE 9: Existing physical qubits are initialized, manipulated,
# and entangled
# The real qubits absorb the pulses: qubit 0 goes into superposition,
# then CNOT entangles it with qubit 1.

# STAGE 10: Measurement gives 0 or 1
result = backend.run(transpiled_qc, shots=1000).result()
print("\nMeasured results over 1000 shots (stage 10):")
print(result.get_counts())

Actual output you would see:

Measured results over 1000 shots (stage 10):
{'10': 498, '01': 502}

Why this output makes sense: only "01" and "10" ever appear, never
"00" or "11" - the Hadamard makes qubit 0 randomly 0 or 1 (50/50), and
the CNOT forces qubit 1 to always be the OPPOSITE of qubit 0 because
they are entangled. This confirms every stage of the diagram worked:
the circuit you wrote in Python really did reach and change the real
qubits, step by step, down to a measured result.

##### Q6 - FREQUENTLY ASKED FOLLOW-UP QUESTION

**FAQ.** -- A classical compiler TRANSLATES/CONVERTS source code into binary machine code. Does the quantum transpiler do the same kind of "conversion" to the qubit? What exactly is it converting?

#### Simple theory

No - the transpiler does not convert the QUBIT at all. A qubit is a
physical object (stage 1/2 of the diagram); you cannot "convert" a
physical thing into another format the way you convert text into
binary. The transpiler only rewrites the CIRCUIT DESCRIPTION - still
just digital data, like editing a text file - so that it uses gates
this specific chip supports and fits the chip's qubit wiring.

Side-by-side, to make the difference clear:
```text
   Classical compiler                      | Quantum transpiler
   ------------------------------------------+------------------------------------------
   INPUT  : source code (text)               | INPUT  : abstract circuit (gates/qubits)
   OUTPUT : binary machine code (text/data)  | OUTPUT : hardware-specific circuit (still
                                              |          just gates/qubits, as data)
   What changes FORM                         | What changes CONTENT
   Human-readable text -> CPU-readable bits  | One gate set/qubit layout -> another gate
   (the DATA's FORMAT is converted)          | set/qubit layout (the DATA's CONTENT is
                                              | rewritten, format stays "a circuit")
   Nothing physical touched yet - CPU runs   | Nothing physical touched yet either - no
   the bits only AFTER compiling             | qubit is touched until later (pulse stage)
```

So the transpiler's job is REWRITING a circuit plan, not CONVERTING a
qubit. The qubit itself is only ever touched later, at stage 7-9 of
the diagram (pulse instructions -> control electronics -> physical
qubits), when control electronics send real signals to it. Up to and
including the transpiler, everything is still ordinary digital data
describing a plan - exactly like Q1's diagram note that "right up
until the controller, everything is still ordinary binary data."

#### Program (comments show what the transpiler actually changes)

from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

backend = AerSimulator()

qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1], [0, 1])

print("BEFORE transpiler - your original circuit (just a plan):")
print(qc.draw())
# No qubit has been touched. This is pure data: "apply H, then CNOT".

transpiled_qc = transpile(qc, backend)

print("\nAFTER transpiler - rewritten circuit (still just a plan):")
print(transpiled_qc.draw())
# The GATES/LAYOUT may look different (chip-native gates, remapped
# qubits), but this is STILL a circuit description, not a qubit.
# Compare this to a compiler: it never "converts a transistor" either
# - it only converts SOURCE CODE into MACHINE CODE, both still data.
# The qubit itself only gets touched once this plan is sent on as
# pulses to the control electronics (diagram stages 7-9).

Interview one-liner: "A classical compiler converts one kind of DATA
(source code) into another kind of DATA (machine code); a quantum
transpiler does the same - it converts one circuit DESCRIPTION into
another circuit description that fits the chip. Neither one touches
physical hardware directly. The actual qubit is only physically acted
on later, when pulse instructions and control electronics carry the
transpiled plan out - that is a separate, later stage, not the
transpiler's job."
