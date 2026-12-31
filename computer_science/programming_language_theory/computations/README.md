# computations

## Basic idea

Models of computation that programming languages can be reduced to or built on top of: $\lambda$-calculus, abstract machines, interaction nets, and combinators. They give a precise, machine-independent meaning to "what a program computes" and a cost model for reasoning about it.

## Key facts

- $\lambda$-calculus (Church, 1930s): functions and application; Turing-complete; underlies functional languages.
- Data encodings: Church encodes folds (System F typable, $O(n)$ pred); Scott encodes single-step pattern matching (recursive types, $O(1)$ pred).
- Combinatory logic (SKI): variable-free computation equivalent to $\lambda$-calculus via bracket abstraction; mirrors Hilbert-style logic.
- Interaction nets (Lafont, 1990): graph rewriting with strong confluence; basis of optimal $\lambda$-reducers (HVM).
- Abstract machines make environments, continuations, stacks, and stores explicit.
- CPS makes continuations explicit; defunctionalization turns them into a first-order abstract machine.
- Incremental computation updates outputs in time proportional to affected work via dependence graphs (SAC, Adapton) or $\mathbb{Z}$-set deltas (Differential Dataflow).
- Church-Turing thesis: all reasonable models of computation are equivalent in what they can compute (not in cost).
