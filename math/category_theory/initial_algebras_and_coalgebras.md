# Initial algebras and final coalgebras

## Basic idea

An endofunctor describes the shape of one layer of a datatype or behavior. Its initial algebra gives the canonical finite, inductive structure; its final coalgebra gives the canonical observable, potentially infinite behavior.

## Key formulas

- An $F$-algebra is a morphism $a:F(A)\to A$; an $F$-coalgebra is $c:A\to F(A)$.
- The initial $F$-algebra $in:F(\mu F)\to\mu F$ has a unique homomorphism to every other $F$-algebra.
- That unique homomorphism is a catamorphism, or fold.
- The final $F$-coalgebra $out:\nu F\to F(\nu F)$ receives a unique homomorphism from every coalgebra.
- That unique homomorphism is an anamorphism, or unfold.
- Hylomorphisms compose an unfold with a fold; paramorphisms and histomorphisms expose additional recursive context.

## Resources

[https://en.wikipedia.org/wiki/F-algebra](https://en.wikipedia.org/wiki/F-algebra)
