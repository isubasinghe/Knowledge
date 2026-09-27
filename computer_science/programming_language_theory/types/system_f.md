# System F

## Basic idea

System F, the polymorphic lambda calculus, makes universal type abstraction and instantiation explicit. It is a small core for parametric polymorphism, supports impredicative quantification, and is substantially more expressive than Hindley–Milner.

## Key formulas

- Types: $\tau ::= \alpha\mid\tau\to\tau\mid\forall\alpha.\tau$.
- Terms include type abstraction $\Lambda\alpha.e$ and type application $e[\tau]$.
- Universal introduction: if $\Gamma\vdash e:\tau$ and $\alpha\notin FV(\Gamma)$, then $\Gamma\vdash\Lambda\alpha.e:\forall\alpha.\tau$.
- Universal elimination: from $\Gamma\vdash e:\forall\alpha.\tau$, derive $\Gamma\vdash e[\sigma]:\tau[\sigma/\alpha]$.
- Full type inference for System F is undecidable; explicitly typed System F has decidable checking.
- Type operators and kinds extend System F toward System $F_\omega$.

## Resources

[https://en.wikipedia.org/wiki/System_F](https://en.wikipedia.org/wiki/System_F)
