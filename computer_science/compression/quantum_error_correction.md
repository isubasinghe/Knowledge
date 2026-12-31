# Quantum error correction

## Basic idea

Quantum states cannot be cloned and suffer continuous errors across both bit flips ($X$) and phase flips ($Z$). Quantum error correction encodes logical qubits into entangled subspaces of many physical qubits so that measuring multi-qubit parity checks (syndromes) projects continuous errors into discrete Pauli errors without collapsing the encoded logical information.

## Key formulas

- Code parameters $[[n,k,d]]$: $n$ physical qubits encode $k$ logical qubits with code distance $d$, correcting any $\lfloor(d-1)/2\rfloor$ single-qubit Pauli errors.
- Stabilizer formalism: choose an abelian subgroup $\mathcal{S} \subset \mathcal{P}_n$ of the $n$-qubit Pauli group with $-I \notin \mathcal{S}$; the codespace is $\mathcal{C} = \{|\psi\rangle : g|\psi\rangle = |\psi\rangle\ \forall g \in \mathcal{S}\}$.
- A Pauli error $E$ is detectable if it anticommutes with at least one stabilizer generator ($Eg = -gE$), flipping that syndrome bit; undetectable logical operators lie in $N(\mathcal{S})\setminus\mathcal{S}$.
- CSS (Calderbank–Shor–Steane) codes pair two classical linear codes $C_2 \subseteq C_1$ so $X$-type and $Z$-type checks decouple cleanly.
- Surface codes place data qubits on a 2D lattice with local weight-4 plaquette ($Z$) and vertex ($X$) stabilizers, achieving distance $d$ with $O(d^2)$ physical qubits and a high threshold ($\sim 1\%$).
- Decoding maps syndromes to a most-likely recovery operator; on surface codes, error chains create pairs of syndrome defects decoded via Minimum-Weight Perfect Matching (MWPM) or Union-Find.
- Threshold theorem: if physical gate and measurement error rates fall below a threshold $p_{\text{th}}$, the logical error rate scales as $O((p/p_{\text{th}})^{(d+1)/2})$ and can be suppressed arbitrarily by growing $d$.

## Resources

- [Gottesman, “Stabilizer Codes and Quantum Error Correction” (PhD thesis, 1997)](https://arxiv.org/abs/quant-ph/9705052)
- [Fowler et al., “Surface codes: Towards practical large-scale quantum computation” (PRA 2012)](https://doi.org/10.1103/PhysRevA.86.032324)
- [Quantum error correction](https://en.wikipedia.org/wiki/Quantum_error_correction)
