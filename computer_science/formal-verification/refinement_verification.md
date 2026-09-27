# Refinement verification

## Basic idea

Refinement proves that a concrete implementation faithfully realizes a more abstract specification. A relation connects concrete and abstract states, and each implementation step must preserve that relation while matching an allowed abstract behavior. Refinement lets a proof decompose across layers of representation and optimization.

## Key formulas

- Refinement relation: $R(c,a)$ connects concrete state $c$ to abstract state $a$.
- Forward simulation: $R(c,a)\land c\to_C c'\Rightarrow\exists a'.\ a\to_A^*a'\land R(c',a')$.
- Trace refinement: $\operatorname{Traces}(C)\subseteq\operatorname{Traces}(A)$.
- A representation invariant restricts concrete states to valid encodings of abstract states.
- Stuttering steps change concrete bookkeeping without an externally visible abstract transition.
- Refinement composes: $C\sqsubseteq B$ and $B\sqsubseteq A$ imply $C\sqsubseteq A$.

## Resources

[https://en.wikipedia.org/wiki/Refinement\_(computing)](https://en.wikipedia.org/wiki/Refinement_(computing))
