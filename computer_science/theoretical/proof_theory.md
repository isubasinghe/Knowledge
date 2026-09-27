# Proof theory

## Basic idea

Proof theory studies formal proofs as mathematical objects. It represents reasoning with calculi such as natural deduction and sequent calculus, then analyses properties including consistency, normalization, and whether intermediate lemmas can be eliminated.

## Key formulas

- A judgement $\Gamma \vdash A$ says that $A$ follows from assumptions $\Gamma$.
- Implication introduction: $\dfrac{\Gamma,A\vdash B}{\Gamma\vdash A\to B}$.
- Implication elimination: $\dfrac{\Gamma\vdash A\to B \qquad \Gamma\vdash A}{\Gamma\vdash B}$.
- Cut rule: $\dfrac{\Gamma\vdash A \qquad \Delta,A\vdash B}{\Gamma,\Delta\vdash B}$.
- Cut elimination says every proof using cut can be transformed into one without it; computationally, this corresponds to normalization.
- Sequent calculi use introduction rules on both sides of the turnstile, making proof search sensitive to formula polarity and rule invertibility.
- Structural rules—weakening, contraction, and exchange—control how assumptions may be discarded, duplicated, or reordered; substructural logics restrict them.
- Cut elimination yields consistency and the subformula property for appropriate calculi, though eliminating cuts may increase proof size dramatically.

## Resources

[https://en.wikipedia.org/wiki/Proof\_theory](https://en.wikipedia.org/wiki/Proof_theory)
