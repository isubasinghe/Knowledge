# Yoneda lemma and representable functors

## Basic idea

The Yoneda lemma says that an object is determined by all morphisms into or out of it. It converts natural transformations from a hom-functor into ordinary elements and makes universal constructions calculational.

## Key formulas

- Covariant Yoneda: $\mathrm{Nat}(\mathcal C(A,-),F)\cong F(A)$.
- Contravariant Yoneda: $\mathrm{Nat}(\mathcal C(-,A),F)\cong F(A)$.
- The Yoneda embedding $y:\mathcal C\to[\mathcal C^{op},\mathbf{Set}]$ is fully faithful.
- A functor $F$ is representable when $F\cong\mathcal C(A,-)$ or, contravariantly, $F\cong\mathcal C(-,A)$ for some representing object $A$.
- Universal elements and representing objects are unique up to unique isomorphism.

## Resources

[https://en.wikipedia.org/wiki/Yoneda_lemma](https://en.wikipedia.org/wiki/Yoneda_lemma)
