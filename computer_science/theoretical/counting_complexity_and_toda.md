# Counting complexity and Toda's theorem

## Basic idea

Counting the number of solutions to a problem can be vastly harder than deciding whether one exists. The class $\#\mathrm{P}$ captures counting accepting paths of $\mathrm{NP}$ machines; surprisingly, a single oracle for $\#\mathrm{P}$ is powerful enough to collapse the entire polynomial hierarchy.

## Key formulas

- $\#\mathrm{P}$: functions $f:\{0,1\}^*\to\mathbb{N}$ counting the accepting paths of a nondeterministic polynomial-time Turing machine (e.g., $\#\mathrm{SAT}$).
- Valiant's theorem (1979): computing the permanent $\operatorname{perm}(A)=\sum_{\sigma\in S_n}\prod_{i=1}^n A_{i,\sigma(i)}$ of a $0/1$ matrix (equivalently, counting perfect matchings in a bipartite graph) is $\#\mathrm{P}$-complete—even though decision matching and the determinant are in $\mathrm{P}$.
- $\mathrm{PP}$ (probabilistic polynomial time) is the decision counterpart of $\#\mathrm{P}$: accept iff more than half of paths accept; $\mathrm{P}^{\mathrm{PP}} = \mathrm{P}^{\#\mathrm{P}}$.
- Valiant–Vazirani isolation lemma: randomized hashing reduces $\mathrm{SAT}$ to *unique* $\mathrm{SAT}$ (at most one satisfying assignment), allowing parity ($\oplus\mathrm{P}$) to simulate $\mathrm{NP}$.
- Toda's theorem (1991): $\mathrm{PH} \subseteq \mathrm{P}^{\#\mathrm{P}}$—one call to a $\#\mathrm{P}$ oracle (after randomized parity reduction via $\mathrm{PH} \subseteq \mathrm{BPP}^{\oplus\mathrm{P}}$ and modulus amplification) decides any language in the entire polynomial hierarchy.

## Resources

- [Valiant, “The Complexity of Computing the Permanent” (TCS 1979)](https://doi.org/10.1016/0304-3975(79)90044-6)
- [Toda, “PP Is as Hard as the Polynomial-Time Hierarchy” (SIAM J. Comput. 1991)](https://doi.org/10.1137/0220053)
- [Toda's theorem](https://en.wikipedia.org/wiki/Toda%27s_theorem)
