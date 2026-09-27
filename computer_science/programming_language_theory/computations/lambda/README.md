# Lambda calculus

## Basic idea

The $\lambda$-calculus is a minimal formal system of variables, function abstraction $\lambda x.\,e$, and application $e_1\,e_2$. Despite its tiny syntax it is Turing-complete and forms the theoretical core of functional programming and many type systems.

## Key formulas

- Syntax: $e ::= x \mid \lambda x.\, e \mid e\, e$
- $\alpha$-equivalence: bound variables may be renamed without changing meaning.
- $\beta$-reduction: $(\lambda x.\, e_1)\, e_2 \to e_1[e_2/x]$, using capture-avoiding substitution.
- $\eta$-conversion: $\lambda x.\, f\, x \equiv f$ (when $x \notin \mathrm{fv}(f)$)
- Church-Rosser: reduction is confluent — normal forms are unique up to $\alpha$-equivalence.

## Resources

[https://en.wikipedia.org/wiki/Lambda\_calculus](https://en.wikipedia.org/wiki/Lambda_calculus)
