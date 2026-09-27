# SMT based verification

## Basic idea

Encode program correctness obligations as formulas in a decidable first-order theory (arithmetic, arrays, bitvectors, uninterpreted functions, …) and discharge them with an SMT solver. The basis of modern auto-active verifiers (Dafny, Verus, Prusti, Boogie).

## Key formulas

- Hoare triple: $\{P\}\ C\ \{Q\}$
- Verification condition: prove $P\Rightarrow\mathrm{wp}(C,Q)$ by checking $P\land\neg\mathrm{wp}(C,Q)$ is unsatisfiable.
- DPLL(T): SAT search modulo decision procedures for each theory $T$.
- Congruence closure decides equality with uninterpreted functions; Nelson–Oppen combines compatible theory solvers.
- Quantifiers are commonly handled heuristically with E-matching triggers and model-based instantiation.

## Tools 
  * Verus (I worked on this at ETH Zuerich) 
  * Dafny 
  * Prusti

## Libraries 
  * https://hackage.haskell.org/package/sbv
