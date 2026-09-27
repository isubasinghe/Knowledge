# Realizability

## Basic idea

Realizability gives constructive proofs concrete computational witnesses called *realizers*. It formalises the BHK interpretation by choosing a class of objects—such as indices of computable functions—and defining when one of them realizes a formula. This supports program extraction from proofs.

## Key formulas

Writing $n \Vdash A$ for “$n$ realizes $A$” in Kleene realizability:

- $n \Vdash (s=t) \iff s=t$ is true.
- $\langle n,m \rangle \Vdash A \land B \iff n \Vdash A \land m \Vdash B$.
- $\langle 0,n \rangle \Vdash A \lor B$ when $n \Vdash A$; $\langle 1,m \rangle \Vdash A \lor B$ when $m \Vdash B$.
- $e \Vdash A \to B \iff \forall n\,(n \Vdash A \Rightarrow \varphi_e(n)\!\downarrow \land \varphi_e(n) \Vdash B)$.
- $\langle n,m \rangle \Vdash \exists x\,A(x) \iff m \Vdash A(n)$.
- $e \Vdash \forall x\,A(x) \iff \forall n\,(\varphi_e(n)\!\downarrow \land \varphi_e(n) \Vdash A(n))$.
- Soundness for Heyting arithmetic: $\mathrm{HA} \vdash A \Rightarrow \exists n\,(n \Vdash A)$.

## Resources

[https://en.wikipedia.org/wiki/Realizability](https://en.wikipedia.org/wiki/Realizability)
