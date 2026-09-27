# Dynamic programming

## Basic idea

Dynamic programming solves problems with overlapping subproblems and optimal substructure by storing intermediate results. A recurrence defines how larger solutions depend on smaller ones; memoization evaluates it top-down, while tabulation evaluates it in a dependency-respecting order.

## Key formulas

- Bellman form: $V(s)=\operatorname{opt}_{a\in A(s)}\{c(s,a)+V(T(s,a))\}$.
- Memoization computes each reachable state on demand and caches the result.
- Tabulation orders states so every dependency is available before its consumer.
- Time is commonly $O(|S||A|)$ rather than the exponential cost of repeated recursion.
- Space can sometimes be reduced by retaining only the previous frontier of the dependency graph.

## Resources

- [https://en.wikipedia.org/wiki/Dynamic\_programming](https://en.wikipedia.org/wiki/Dynamic_programming)
- [Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
