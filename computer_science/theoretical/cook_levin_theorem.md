# Cook–Levin theorem

## Basic idea

The Cook–Levin theorem states that Boolean satisfiability (SAT) is NP-complete. SAT is itself in NP, and every problem in NP can be translated in polynomial time into a Boolean formula whose satisfying assignments encode accepting computations of a nondeterministic Turing machine.

## Key formulas

- $\mathrm{SAT} \in \mathrm{NP}$: a proposed assignment can be checked in polynomial time.
- $\forall L \in \mathrm{NP},\ L \leq_p \mathrm{SAT}$.
- For the reduction from $L$, construct $\varphi_{M,x}$ such that $x \in L \iff \varphi_{M,x}$ is satisfiable.
- $\varphi_{M,x}$ constrains a polynomial-size computation tableau: initial configuration, legal transitions, and an accepting state.
- Consequence: $\mathrm{P}=\mathrm{NP} \iff \mathrm{SAT} \in \mathrm{P}$.

## Resources

[https://en.wikipedia.org/wiki/Cook%E2%80%93Levin\_theorem](https://en.wikipedia.org/wiki/Cook%E2%80%93Levin_theorem)
