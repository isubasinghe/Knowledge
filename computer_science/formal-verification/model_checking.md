# Model checking

## Basic idea

Model checking exhaustively explores a transition system, usually symbolically or on-the-fly, to decide whether it satisfies a temporal specification. A failure produces a counterexample execution rather than only a Boolean result.

## Key facts

- Explicit-state checking explores reachable states with graph-search techniques and partial-order reductions.
- Symbolic model checking represents state sets and transitions with BDDs or SAT/SMT formulas.
- LTL model checking reduces violation to accepting-cycle detection in the product with a Büchi automaton.
- CTL model checking computes satisfaction sets by fixed points over the transition relation.
- Bounded model checking searches for counterexamples up to depth $k$ using SAT or SMT.
- CEGAR alternates checking an abstraction with validating and refining spurious counterexamples.
- State explosion is controlled with abstraction, symmetry, compositional reasoning, and domain-specific reductions.

## Resources

[https://en.wikipedia.org/wiki/Model_checking](https://en.wikipedia.org/wiki/Model_checking)
