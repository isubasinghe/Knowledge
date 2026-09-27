# Hoare logic and weakest preconditions

## Basic idea

Program logics connect code to assertions about states. Hoare logic proves triples compositionally; weakest-precondition calculi run a desired postcondition backward through a statement to obtain exactly the states from which it is guaranteed.

## Key formulas

- Partial correctness: $\{P\}\ C\ \{Q\}$ means that if $P$ holds and $C$ terminates, then $Q$ holds afterward.
- Assignment: $\{Q[x\mapsto E]\}\ x:=E\ \{Q\}$.
- Sequencing: from $\{P\}C_1\{R\}$ and $\{R\}C_2\{Q\}$ derive $\{P\}C_1;C_2\{Q\}$.
- $wp(C,Q)$ is the weakest predicate sufficient to ensure termination of $C$ in a state satisfying $Q$.
- For assignment, $wp(x:=E,Q)=Q[x\mapsto E]$.
- Loops require an inductive invariant; total correctness additionally needs a decreasing well-founded variant.

## Resources

- [Hoare logic](https://en.wikipedia.org/wiki/Hoare_logic)
- [Weakest precondition](https://en.wikipedia.org/wiki/Predicate_transformer_semantics)
