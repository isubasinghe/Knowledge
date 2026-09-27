# Dependent types

## Basic idea

A dependent type may mention a program value, allowing types to express sizes, indices, protocols, and logical propositions. Under Curry–Howard, dependent functions represent universal quantification and dependent pairs represent existential quantification.

## Key formulas

- Dependent function: $\Pi(x:A).\,B(x)$; application substitutes the argument into the result type.
- Dependent pair: $\Sigma(x:A).\,B(x)$.
- Vector indexed by length: $\operatorname{Vec}(A,n)$.
- Identity type: $\operatorname{Id}_A(x,y)$, often written $x=_A y$.
- Example: $\operatorname{append}:\operatorname{Vec}(A,m)\to\operatorname{Vec}(A,n)\to\operatorname{Vec}(A,m+n)$.
- Decidable checking commonly depends on normalization and a restricted distinction between terms and types.

## Resources

[https://en.wikipedia.org/wiki/Dependent\_type](https://en.wikipedia.org/wiki/Dependent_type)
