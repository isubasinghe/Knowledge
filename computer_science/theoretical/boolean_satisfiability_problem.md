# Boolean satisfiability problem

## Basic idea

The Boolean satisfiability problem (SAT) asks whether some assignment of truth values makes a Boolean formula true. It was the first problem proved NP-complete and is the starting point for many hardness reductions, as well as practical SAT and SMT solvers.

## Key formulas

- SAT: given $\varphi(x_1,\ldots,x_n)$, decide whether $\exists a\in\{0,1\}^n.\ \varphi(a)=1$.
- A CNF formula is a conjunction of clauses: $\varphi=\bigwedge_i\bigvee_j \ell_{ij}$.
- $k$-SAT restricts each clause to at most $k$ literals.
- $2\text{-SAT}\in\mathrm{P}$, while $3\text{-SAT}$ is NP-complete.
- Cook–Levin: $\mathrm{SAT}\in\mathrm{NP}$ and $\forall L\in\mathrm{NP},\ L\leq_p\mathrm{SAT}$.

## Resources

[https://en.wikipedia.org/wiki/Boolean\_satisfiability\_problem](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem)
