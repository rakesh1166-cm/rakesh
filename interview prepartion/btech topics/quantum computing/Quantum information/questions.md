# QUANTUM COMPUTING - QUANTUM INFORMATION - QUESTIONS

### ▾ Q18. Explain Quantum Key Distribution (QKD) and the BB84 protocol.

#### Quantum Key Distribution (QKD)

**Definition:** A method for two parties to establish a shared SECRET encryption key over a quantum channel, where the laws of quantum physics (not just computational difficulty) guarantee that any eavesdropping attempt is detectable.
**Example:** Instead of mailing a locked box and hoping no one opens it in transit, QKD is like sending a box that visibly shatters if anyone tries to peek inside before it arrives - so the sender and receiver can tell, with certainty, whether the key was intercepted.

#### BB84 protocol (conceptual)

**Definition:** The first and most well-known QKD protocol - the sender (traditionally "Alice") encodes random bits onto photons using one of two randomly chosen measurement "bases"; the receiver ("Bob") also measures using a randomly chosen basis. They then publicly compare (not the bit values, but) WHICH BASES they used, keeping only the bits where their bases happened to match - these form the shared key.
Why eavesdropping is detectable: because of no-cloning (Q6) and
measurement collapse (Q5), an eavesdropper ("Eve") intercepting and
measuring a photon in the WRONG basis unavoidably disturbs it; when
Alice and Bob compare a small sample of their matched-basis bits
afterward, mismatches reveal that someone was listening in, and they
discard the key and try again.

Interview one-liner: "QKD, via protocols like BB84, uses the physical
fact that measuring or copying an unknown qubit disturbs it to let two
parties detect eavesdropping on their key-exchange - unlike classical
key exchange, whose security rests on computational hardness, QKD's
security rests on the laws of physics themselves."
