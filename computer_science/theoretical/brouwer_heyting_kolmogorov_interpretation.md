# Brouwer–Heyting–Kolmogorov interpretation

## Basic idea

The BHK interpretation explains intuitionistic proofs as constructions. A proposition is true only when there is a construction witnessing it, so the logical connectives describe the shape of the evidence a proof must provide. This is the proof-theoretic basis of the Curry–Howard correspondence.

## Key formulas

- $P \land Q$: a pair $\langle p, q \rangle$ containing a proof of each proposition.
- $P \lor Q$: a tagged proof $\langle 0, p \rangle$ or $\langle 1, q \rangle$ identifying the proved disjunct.
- $P \to Q$: a construction that transforms any proof of $P$ into a proof of $Q$.
- $\exists x\,P(x)$: a pair $\langle x, p \rangle$ containing a witness and a proof of $P(x)$.
- $\forall x\,P(x)$: a construction mapping each $x$ to a proof of $P(x)$.
- $\neg P := P \to \bot$, where $\bot$ has no proof.

## Resources

[https://en.wikipedia.org/wiki/Brouwer%E2%80%93Heyting%E2%80%93Kolmogorov\_interpretation](https://en.wikipedia.org/wiki/Brouwer%E2%80%93Heyting%E2%80%93Kolmogorov_interpretation)
