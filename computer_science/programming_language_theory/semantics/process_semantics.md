# Process semantics and bisimulation

## Basic idea

Process semantics models interacting computations as labelled transition systems. Trace semantics records visible action sequences, while bisimulation relates systems that can match one another step by step.

## Key facts

- A labelled transition system consists of states and transitions $p\xrightarrow{a}p'$.
- Trace equivalence identifies processes with the same observable traces but may ignore branching structure and deadlock distinctions.
- Strong bisimulation requires every transition on either side to be matched by the other into related states.
- Weak bisimulation abstracts over internal $\tau$ steps; branching and observational variants preserve different structures.
- The $\pi$-calculus adds channel mobility: processes communicate names that may themselves be used as channels.
- Name restriction, parallel composition, input/output, and structural congruence describe dynamically reconfigurable communication topologies.

## Resources

- [Bisimulation](https://en.wikipedia.org/wiki/Bisimulation)
- [Pi-calculus](https://en.wikipedia.org/wiki/%CE%A0-calculus)
