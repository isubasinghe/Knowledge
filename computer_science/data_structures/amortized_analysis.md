# Amortized analysis

## Basic idea

Amortized analysis bounds the total cost of a worst-case operation sequence without assuming a probability distribution. Expensive individual operations are paid for by many cheap operations or by stored potential.

## Key formulas

- Aggregate method: show $\sum_{i=1}^{n}c_i\le T(n)$, giving amortized cost $T(n)/n$.
- Accounting method assigns credits so accumulated credit pays future actual cost.
- Potential method: $\hat c_i=c_i+\Phi(D_i)-\Phi(D_{i-1})$ with $\Phi(D_i)\ge0$.
- Telescoping gives $\sum_i c_i\le\sum_i\hat c_i+\Phi(D_0)$.
- Dynamic-array append is $O(1)$ amortized despite occasional $O(n)$ resizing.
- Path compression with union by rank gives disjoint-set operations an $O(\alpha(n))$ amortized bound.

## Resources

[https://en.wikipedia.org/wiki/Amortized_analysis](https://en.wikipedia.org/wiki/Amortized_analysis)
