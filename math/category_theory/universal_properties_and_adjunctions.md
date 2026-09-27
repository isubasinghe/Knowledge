# Universal properties and adjunctions

## Basic idea

A universal property defines an object by its unique relationship to every competing object. Adjunctions capture pairs of constructions that are optimally related and generate many familiar free/forgetful relationships, monads, and dualities.

## Key formulas

- Terminal object: for every $X$, there is a unique morphism $X\to1$.
- Product: maps $f:X\to A$ and $g:X\to B$ uniquely factor through $\langle f,g\rangle:X\to A\times B$.
- Coproduct is the dual universal construction with injections $A\to A+B$ and $B\to A+B$.
- Adjunction: $F\dashv G$ when $\operatorname{Hom}_{\mathcal D}(F A,B)\cong\operatorname{Hom}_{\mathcal C}(A,G B)$ naturally in $A$ and $B$.
- Unit and counit: $\eta:1_{\mathcal C}\Rightarrow GF$ and $\varepsilon:FG\Rightarrow1_{\mathcal D}$ satisfy the triangle identities.

## Resources

[https://en.wikipedia.org/wiki/Adjoint\_functors](https://en.wikipedia.org/wiki/Adjoint_functors)
