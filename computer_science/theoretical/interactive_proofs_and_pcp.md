# Interactive proofs and the PCP theorem

## Basic idea

Relaxing deterministic mathematical proofs to randomized, interactive protocols—or proofs checked at only a constant number of random bits—dramatically expands what a polynomial-time verifier can certify. Interactive proofs capture all of $\mathrm{PSPACE}$, while probabilistically checkable proofs give an equivalent characterization of $\mathrm{NP}$ that implies strong hardness-of-approximation bounds.

## Key formulas

- $\mathrm{IP}$: languages decided by a polynomial-time probabilistic verifier exchanging messages with an unbounded prover, with completeness $\ge 2/3$ and soundness $\le 1/3$.
- Shamir's theorem (building on LFKN): $\mathrm{IP} = \mathrm{PSPACE}$, proved by *arithmetizing* quantified Boolean formulas (QBF) into low-degree polynomials over a finite field and running the **sum-check protocol** (using degree reduction to keep polynomials small).
- Multi-prover interactive proofs with non-communicating provers capture $\mathrm{MIP} = \mathrm{NEXP}$ (Babai–Fortnow–Lund).
- $\mathrm{PCP}(r(n), q(n))$: verifier uses $O(r(n))$ random bits and queries $O(q(n))$ bits of a static proof.
- PCP theorem (Arora–Safra, ALMSS; Dinur's gap-amplification proof): $\mathrm{NP} = \mathrm{PCP}(O(\log n), O(1))$—every $\mathrm{NP}$ proof can be encoded so a verifier checks $O(1)$ bits with constant soundness.
- Hardness of approximation: $\mathrm{NP} = \mathrm{PCP}(O(\log n), O(1))$ is equivalent to $\mathrm{NP}$-hardness of approximating MAX-3SAT within some constant factor; Håstad's 3-bit PCP tightens this to $7/8 + \varepsilon$ (matching random assignment).

## Resources

- [Shamir, “IP = PSPACE” (JACM 1992)](https://doi.org/10.1145/146585.146609)
- [Arora et al., “Proof Verification and the Hardness of Approximation Problems” (JACM 1998)](https://doi.org/10.1145/278298.278306)
- [Dinur, “The PCP Theorem by Gap Amplification” (JACM 2007)](https://doi.org/10.1145/1236457.1236459)
- [PCP theorem](https://en.wikipedia.org/wiki/PCP_theorem)
