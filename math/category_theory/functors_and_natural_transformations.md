# Functors and natural transformations

## Basic idea

A functor maps one category into another while preserving identities and composition. A natural transformation maps between functors uniformly, without choosing behavior separately for each object.

## Key formulas

- Functor mapping: $F(A)$ and $F(f):F(A)\to F(B)$ for $f:A\to B$.
- Identity preservation: $F(1_A)=1_{F(A)}$.
- Composition preservation: $F(g\circ f)=F(g)\circ F(f)$.
- Natural transformation: $\eta:F\Rightarrow G$ has components $\eta_A:F(A)\to G(A)$.
- Naturality: $G(f)\circ\eta_A=\eta_B\circ F(f)$ for every $f:A\to B$.
- Functors form objects and natural transformations form morphisms in a functor category $[\mathcal C,\mathcal D]$.

## Resources

[https://en.wikipedia.org/wiki/Natural\_transformation](https://en.wikipedia.org/wiki/Natural_transformation)
