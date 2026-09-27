# Functional abstractions

## Basic idea

Functional programming builds programs by composing total or effect-aware functions over algebraic data. Higher-order interfaces expose common computational structure—mapping, combination, traversal, folding, and sequencing—without committing callers to a concrete representation.

## Key formulas

- Functor map: $\operatorname{map}:(A\to B)\to F A\to F B$.
- Applicative application: $(<*>):F(A\to B)\to F A\to F B$.
- Monad bind: $(>>=):M A\to(A\to M B)\to M B$.
- Fold: $\operatorname{foldr}:(A\to B\to B)\to B\to[A]\to B$.
- Traversal: $\operatorname{traverse}:(A\to F B)\to T A\to F(T B)$.

## Resources

[https://en.wikipedia.org/wiki/Functional\_programming](https://en.wikipedia.org/wiki/Functional_programming)
