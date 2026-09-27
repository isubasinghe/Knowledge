# Generalized algebraic data types

## Basic idea

GADTs let each constructor choose a more specific result type than the datatype's parameters alone imply. Pattern matching then introduces local type equalities, allowing invariants and typed syntax to be represented directly.

## Key facts

- An ordinary constructor returns $T\,\bar\alpha$ uniformly; a GADT constructor may return a particular instantiation such as $Expr\ Int$.
- Matching a constructor refines type variables using equalities implied by that constructor.
- Existential constructor fields hide a type while retaining operations or evidence that can use it.
- Typical uses include typed expression languages, heterogeneous structures, equality witnesses, and state-indexed APIs.
- Principal type inference is generally lost, so implementations require annotations, bidirectional checking, or restricted inference.

## Resources

[https://en.wikipedia.org/wiki/Generalized_algebraic_data_type](https://en.wikipedia.org/wiki/Generalized_algebraic_data_type)
