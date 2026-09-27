# Interaction trees

## Basic idea

Interaction trees are coinductive representations of possibly nonterminating effectful computations. They separate a program's control structure from the interpretation of its visible effects and support compositional reasoning in a proof assistant.

## Key facts

- An interaction tree is built from return, silent-step, and visible-event nodes: $Ret\ r$, $Tau\ t$, and $Vis\ e\ k$.
- Coinduction permits infinite computations and reactive systems.
- Weak bisimulation treats finite sequences of silent steps as unobservable.
- The monadic bind composes trees while preserving the event signature.
- An interpreter handles events into another effectful semantic domain.

## Resources

[Interaction Trees: Representing Recursive and Impure Programs in Coq](https://doi.org/10.1145/3371119)
