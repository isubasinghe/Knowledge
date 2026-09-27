# SMT solver architecture

## Basic idea

An SMT solver combines Boolean CDCL search with decision procedures for background theories. The Boolean engine proposes an assignment; theory solvers check consistency, propagate consequences, and return explaining clauses for conflicts.

## Key facts

- DPLL(T) abstracts theory atoms as propositions and interleaves SAT propagation with theory propagation and conflict explanation.
- Congruence closure decides equality over uninterpreted functions by maintaining equivalence classes closed under function application.
- Nelson–Oppen combines stably infinite theories with disjoint signatures by exchanging equalities over shared variables.
- E-matching instantiates quantified formulas by matching patterns or triggers against ground terms in the current context.
- Poor triggers cause matching loops, missed instantiations, or term explosions; multi-patterns require several terms jointly.
- Craig interpolation extracts a formula over the shared vocabulary separating inconsistent partitions and supports abstraction and refinement.
- Proof-producing solvers record resolution and theory lemmas so an independent checker can validate the result.

## Resources

[https://en.wikipedia.org/wiki/Satisfiability_modulo_theories](https://en.wikipedia.org/wiki/Satisfiability_modulo_theories)
