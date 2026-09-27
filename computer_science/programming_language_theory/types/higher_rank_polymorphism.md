# Higher-rank polymorphism

## Basic idea

Higher-rank polymorphism permits universally quantified types inside function arguments and other nested positions. Unlike Hindley–Milner let-polymorphism, a function can receive a polymorphic value and instantiate it more than once. Full inference is undecidable, so practical systems use annotations and bidirectional checking.

## Key formulas

- Rank-1: quantifiers appear only at the outermost level, such as $\forall a.\,a\to a$.
- Rank-2 example: $(\forall a.\,a\to a)\to(B\times C)$.
- Universal introduction checks an expression under a fresh type variable.
- Universal elimination instantiates $\forall a.\,A$ with a chosen type $\tau$, yielding $A[\tau/a]$.
- Checking a polymorphic argument often skolemizes its quantified variables; synthesis instantiates them with metavariables.
- System F supports first-class impredicative polymorphism but requires explicit type abstraction/application in its core form.

## Resources

[Dunfield and Krishnaswami, “Complete and Easy Bidirectional Typechecking for Higher-Rank Polymorphism”](https://arxiv.org/abs/1306.6032)
