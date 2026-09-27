# Temporal logic

## Basic idea

Temporal logics specify how propositions evolve along executions without assigning explicit timestamps. They separate invariants from eventuality properties and form the specification language of many model checkers and distributed-system proofs.

## Key formulas

- LTL operators: next $X\varphi$, eventually $F\varphi$, always $G\varphi$, and until $\varphi\ U\ \psi$.
- Safety often has the form $G\neg bad$; liveness often has the form $G(request\rightarrow F\,response)$.
- CTL adds path quantifiers $A$ and $E$, such as $AG\,p$ and $EF\,q$.
- Fairness assumptions rule out executions that postpone an enabled action forever.
- TLA+ uses actions and temporal formulas over behaviors; refinement relates implementation behaviors to an abstract specification.

## Resources

[https://en.wikipedia.org/wiki/Temporal_logic](https://en.wikipedia.org/wiki/Temporal_logic)
