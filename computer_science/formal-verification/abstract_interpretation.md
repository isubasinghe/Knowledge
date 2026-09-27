# Abstract interpretation

## Basic idea

Abstract interpretation computes sound approximations of program behavior in a simpler domain. It turns semantic questions into fixed-point calculations and explains data-flow analyses such as intervals, signs, reaching definitions, and liveness.

## Key formulas

- A concrete domain $C$ and abstract domain $A$ are related by abstraction $\alpha:C\to A$ and concretization $\gamma:A\to C$.
- A Galois connection satisfies $\alpha(c)\sqsubseteq_A a\iff c\sqsubseteq_C\gamma(a)$.
- Soundness of an abstract transformer: $F(\gamma(a))\sqsubseteq_C\gamma(F^\#(a))$.
- Program invariants arise as post-fixed points; Kleene iteration computes them when convergence is available.
- Widening forces convergence on infinite-height domains; narrowing can recover precision afterward.

## Resources

[https://en.wikipedia.org/wiki/Abstract_interpretation](https://en.wikipedia.org/wiki/Abstract_interpretation)
