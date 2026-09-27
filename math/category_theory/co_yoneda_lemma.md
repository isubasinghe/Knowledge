# Co-Yoneda lemma

## Basic idea

The co-Yoneda lemma reconstructs a functor from representables weighted by its values. It is the coend form of the idea that a functor is determined by how its elements arise from morphisms.

## Key formulas

- For $F:\mathcal C\to\mathbf{Set}$, $\int^{c\in\mathcal C}F(c)\times\mathcal C(c,x)\cong F(x)$.
- Dually, for $F:\mathcal C^{op}\to\mathbf{Set}$, $\int^{c\in\mathcal C}\mathcal C(x,c)\times F(c)\cong F(x)$.
- The isomorphism maps an equivalence class $[u,f:c\to x]$ to $F(f)(u)$.
- The coend quotient identifies different presentations related by morphisms, making the construction natural rather than representation-dependent.
- Co-Yoneda underlies density formulas, profunctor composition, and many calculations with ends and coends.

## Resources

[https://ncatlab.org/nlab/show/co-Yoneda+lemma](https://ncatlab.org/nlab/show/co-Yoneda+lemma)
