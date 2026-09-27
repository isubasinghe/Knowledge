# Lenses and traversals

## Basic idea

Optics describe composable access to parts of data. A lens focuses exactly one component, while a traversal focuses zero or more components using an applicative effect.

## Key formulas

- A lens supplies $get:S\to A$ and $put:S\times A\to S$.
- Well-behaved lenses satisfy get-put, put-get, and put-put laws.
- A traversal can be represented as $\forall F.\ Applicative\ F\Rightarrow(A\to F\,B)\to S\to F\,T$.
- Lens composition is ordinary optic composition: a focus inside a focus remains a lens.
- The van Laarhoven representation encodes lenses using universally quantified functors.

## Resources

[https://en.wikipedia.org/wiki/Lens_(functional_programming)](https://en.wikipedia.org/wiki/Lens_(functional_programming))
