# Complexity barriers

## Basic idea

Three formal barrier theorems explain why decades of classical proof techniques have failed to resolve $\mathrm{P}$ vs. $\mathrm{NP}$ and related circuit lower bounds. Any successful separation proof must avoid relativizing, avoid being "natural" in the Razborov–Rudich sense, and avoid algebrizing.

## Key facts

- **Relativization** (Baker–Gill–Solovay, 1975): there exist oracles $A$ and $B$ such that $\mathrm{P}^A = \mathrm{NP}^A$ and $\mathrm{P}^B \neq \mathrm{NP}^B$. Any technique that treats Turing machines as black boxes (such as standard diagonalization and simulation) carries over identically relative to every oracle, so it cannot separate $\mathrm{P}$ from $\mathrm{NP}$.
- **Natural proofs** (Razborov–Rudich, 1997): a circuit-lower-bound proof is *natural* if it identifies a property of Boolean functions that is **constructive** (decidable in $\mathrm{poly}(2^n)$ time from the truth table) and **large** (holds for a non-negligible fraction of all functions). If strong pseudorandom functions exist, no natural proof can separate $\mathrm{NP}$ from $\mathrm{P/poly}$.
- **Algebrization** (Aaronson–Wigderson, 2009): arithmetization techniques (such as $\mathrm{IP}=\mathrm{PSPACE}$) evade relativization, yet still hold when the oracle is extended to a low-degree polynomial over a finite field. Separations like $\mathrm{P}\neq\mathrm{NP}$ fail to algebrize, showing arithmetization alone is also insufficient.
- Surviving paths must exploit non-black-box structure of computation (e.g., Ryan Williams's $\mathrm{NEXP} \not\subseteq \mathrm{ACC}^0$, which combines non-relativizing PCP/arithmetization with circuit-SAT algorithms).

## Resources

- [Baker, Gill & Solovay, “Relativizations of the P =? NP Question” (SIAM J. Comput. 1975)](https://doi.org/10.1137/0204037)
- [Razborov & Rudich, “Natural Proofs” (JCSS 1997)](https://doi.org/10.1006/jcss.1997.1494)
- [Aaronson & Wigderson, “Algebrization: A New Barrier in Complexity Theory” (TOCT 2009)](https://doi.org/10.1145/1490270.1490272)
