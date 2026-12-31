# Scott and Church encodings

## Basic idea

In pure $\lambda$-calculus without built-in algebraic data types, data can be represented directly as functions. **Church encodings** represent a value by its *fold* (catamorphism), whereas **Scott encodings** represent a value by its *single-step pattern match* (case eliminator), trading built-in recursion for constant-time destructors and straightforward pattern matching.

## Key formulas

- Church numerals encode iteration: $\overline{0} = \lambda f.\lambda x.\,x$ and $\overline{n} = \lambda f.\lambda x.\,f^n(x)$; lists encode right folds $\mathsf{Cons}\,h\,t = \lambda c.\lambda n.\,c\,h\,(t\,c\,n)$.
- Scott numerals encode case dispatch: $\mathsf{Z} = \lambda z.\lambda s.\,z$ and $\mathsf{S}\,n = \lambda z.\lambda s.\,s\,n$; lists encode $\mathsf{Nil} = \lambda n.\lambda c.\,n$ and $\mathsf{Cons}\,h\,t = \lambda n.\lambda c.\,c\,h\,t$.
- Predecessor / tail cost: Church predecessor takes $O(n)$ steps (via Kleene's pairing trick), whereas Scott predecessor is $O(1)$: $\mathsf{pred}\,n = n\,\mathsf{Z}\,(\lambda m.\,m)$.
- Recursion: Church encodings carry structural recursion inside the value; Scott encodings do not, so recursion is supplied externally via a fixed-point combinator ($Y$ or $Z$).
- Typing: Church encodings type cleanly in impredicative System F ($\mathsf{Nat}_C = \forall\alpha.\,(\alpha\to\alpha)\to\alpha\to\alpha$), whereas Scott encodings require recursive types ($\mathsf{Nat}_S = \mu\alpha.\,\forall\beta.\,\beta\to(\alpha\to\beta)\to\beta$).
- Parigot encodings generalize both as paramorphisms (passing both the recursive result *and* the original subterm), giving $O(1)$ predecessor and built-in recursion at the cost of exponential term size in the worst case.
- Scott-style encodings are practical in interaction-net runtimes (e.g., HVM) and in dependent type theory extensions such as Cedille (impredicative Mendler/Scott encodings).

## Resources

- [Mogensen, “Efficient Self-Interpretation in Lambda Calculus” (JFP 1992)](https://doi.org/10.1017/S0956796800000423)
- [Koopman, Plasmeijer & Jansen, “Church Encoding of Data Types Considered Harmful for Implementations” (IFL 2014)](https://doi.org/10.1145/2746325.2746330)
- [Mogensen–Scott encoding](https://en.wikipedia.org/wiki/Mogensen%E2%80%93Scott_encoding)
