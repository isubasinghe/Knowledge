# Strong normalization

## Basic idea

A calculus is strongly normalizing when every reduction sequence from every well-typed term terminates. This is stronger than merely having some terminating evaluation path and prevents infinite reduction under any choice of redex.

## Key facts

- The simply typed lambda calculus is strongly normalizing: a well-typed term admits no infinite beta-reduction sequence.
- System F is also strongly normalizing despite impredicative universal quantification.
- Tait's method proves normalization using reducibility predicates; Girard extends the technique with candidates of reducibility.
- Strong normalization plus subject reduction supports consistency interpretations under Curry–Howard: there is no closed normal inhabitant of an empty proposition.
- Adding unrestricted general recursion or a fixed-point combinator sacrifices strong normalization.
- Weak normalization only requires that at least one reduction sequence reaches a normal form.

## Resources

[https://en.wikipedia.org/wiki/Normalization_property_(abstract_rewriting)](https://en.wikipedia.org/wiki/Normalization_property_(abstract_rewriting))
