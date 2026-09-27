# Type-system machinery

## Basic idea

Practical type systems combine a small declarative calculus with algorithms for constraint generation, unification, elaboration, subtyping, and normalization. Expressiveness determines where inference must give way to annotations or explicit evidence.

## Key facts

- Kinds classify types; System $F_\omega$ adds higher-kinded type operators and type-level abstraction/application.
- Existential types hide a representation behind an interface; recursive types satisfy equations such as $\mu\alpha.F(\alpha)$.
- Iso-recursive types use explicit fold/unfold operations, whereas equi-recursive types identify a recursive type with its unfolding.
- Subtyping uses variance to propagate relationships through constructors; function arguments are contravariant and results covariant.
- Row polymorphism abstracts over extensible record fields, variants, or effects.
- Refinement types attach logical predicates to underlying types and reduce checking to verification conditions.
- Unification solves type equations; elaboration inserts implicit arguments, coercions, dictionaries, and other explicit core terms.
- Normalization by evaluation computes normal forms by evaluating into a semantic domain and reifying the result.

## Resources

[https://en.wikipedia.org/wiki/Type_system](https://en.wikipedia.org/wiki/Type_system)
