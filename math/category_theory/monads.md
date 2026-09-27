# Monads

## Basic idea

A monad packages a composable notion of context. Categorically it is an endofunctor with operations for injecting a value and flattening nested contexts. In functional programming the equivalent interface uses `pure`/`return` and sequencing with `bind`.

## Key formulas

- Monad: $(T,\eta,\mu)$ with $T:\mathcal C\to\mathcal C$, $\eta:1\Rightarrow T$, and $\mu:T^2\Rightarrow T$.
- Associativity: $\mu\circ T\mu=\mu\circ\mu_T$.
- Unit laws: $\mu\circ T\eta=1_T=\mu\circ\eta_T$.
- Kleisli bind: $(\mathbin{>>=}) : T A\to(A\to T B)\to T B$.
- Kleisli composition: $(g\mathbin{>=>}h)(x)=g(x)\mathbin{>>=}h$.
- Every adjunction $F\dashv G$ induces a monad $GF$.

## Resources

[https://en.wikipedia.org/wiki/Monad\_(category\_theory)](https://en.wikipedia.org/wiki/Monad_(category_theory))
