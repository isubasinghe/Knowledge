# Domain theory

## Basic idea

Domain theory gives denotational meanings to recursion and partial computation using ordered spaces with limits. Increasing approximations converge to a value, and recursive definitions denote fixed points of continuous functions.

## Key formulas

- A directed-complete partial order has a supremum $\bigsqcup D$ for every directed subset $D$.
- A Scott-continuous function is monotone and preserves directed suprema: $f(\bigsqcup D)=\bigsqcup f(D)$.
- With a least element $\bot$, Kleene's theorem gives $\operatorname{lfp}(f)=\bigsqcup_{n\ge0}f^n(\bot)$ for continuous $f$.
- The Scott topology makes observable properties upward closed and inaccessible by directed limits.
- Computational adequacy relates denotation to operational termination or observable results.
- Full abstraction requires denotational equality exactly when no program context can distinguish two terms.

## Resources

[https://en.wikipedia.org/wiki/Domain_theory](https://en.wikipedia.org/wiki/Domain_theory)
