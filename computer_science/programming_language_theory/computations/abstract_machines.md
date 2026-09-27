# Abstract machines

## Basic idea

An abstract machine gives an operational account of language evaluation using explicit components such as control, environments, continuations, stacks, and stores. It turns substitution-based semantics into implementable state transitions and provides a bridge from interpreters to compilers and runtimes.

## Key formulas

- CEK state: $\langle e,\rho,\kappa\rangle$—control expression, environment, and continuation.
- CESK adds a store: $\langle e,\rho,\sigma,\kappa\rangle$.
- SECD state: stack, environment, control, and dump.
- A transition relation $s\longmapsto s'$ defines one evaluation step.
- Defunctionalizing an evaluator's continuations produces a first-order abstract machine.
- The Warren Abstract Machine compiles Prolog using registers, choice points, environments, and unification instructions.

## Resources

[https://en.wikipedia.org/wiki/Abstract\_machine](https://en.wikipedia.org/wiki/Abstract_machine)
