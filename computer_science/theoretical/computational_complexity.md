# Computational complexity

## Basic idea

Computational complexity classifies problems by the resources required to solve them. Time and space are measured as functions of input size, while reductions compare problem difficulty by translating instances of one problem into another.

## Key formulas

- $\mathrm{P}=\bigcup_{k\geq 1}\mathrm{DTIME}(n^k)$.
- $\mathrm{NP}=\bigcup_{k\geq 1}\mathrm{NTIME}(n^k)$, equivalently the decision problems with polynomial-time verifiable certificates.
- Polynomial-time reduction: $A\leq_p B$ when $x\in A\iff f(x)\in B$ for some polynomial-time computable $f$.
- $B$ is NP-hard when $\forall A\in\mathrm{NP},\ A\leq_p B$.
- $B$ is NP-complete when $B\in\mathrm{NP}$ and $B$ is NP-hard.
- $\mathrm{P}\subseteq\mathrm{NP}$; whether $\mathrm{P}=\mathrm{NP}$ remains open.
- The deterministic time hierarchy theorem says that, under standard constructibility conditions, asymptotically more time yields strictly more decision power.
- The analogous space hierarchy theorem separates constructible space bounds.

## Resources

[https://en.wikipedia.org/wiki/Computational\_complexity\_theory](https://en.wikipedia.org/wiki/Computational_complexity_theory)
