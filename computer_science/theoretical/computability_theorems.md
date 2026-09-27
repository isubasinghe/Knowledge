# Computability theorems

## Basic idea

Computability theory identifies what programs can decide about programs. Rice's theorem rules out every non-trivial semantic analysis of arbitrary partial programs, while fixed-point and hierarchy theorems describe self-reference and the stratification of undecidable sets.

## Key facts

- Rice's theorem: every non-trivial extensional property of partial computable functions is undecidable.
- It concerns semantic behavior, not syntactic properties of program text.
- Kleene's recursion theorem gives programs access to their own descriptions: for every computable transformation $f$, some program $e$ computes the same function as $f(e)$.
- The arithmetical hierarchy classifies definable sets by alternating number quantifiers: $\Sigma^0_n$ begins existentially and $\Pi^0_n$ universally.
- The polynomial hierarchy analogously alternates polynomially bounded existential and universal choices above P and NP.

## Resources

- [Rice's theorem](https://en.wikipedia.org/wiki/Rice%27s_theorem)
- [Kleene's recursion theorem](https://en.wikipedia.org/wiki/Kleene%27s_recursion_theorem)
- [Arithmetical hierarchy](https://en.wikipedia.org/wiki/Arithmetical_hierarchy)
