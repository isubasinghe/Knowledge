# Noninterference

## Basic idea

Noninterference says that changes to secret inputs do not change public observations. It formalizes absence of information flow as a relation between executions and is stronger than simply denying direct reads of secret state.

## Key facts

- Termination-insensitive noninterference ignores whether secret-dependent computation terminates; termination-sensitive variants treat termination as observable.
- Observational determinism generalizes the idea to nondeterministic or concurrent executions by constraining public traces.
- Language-based information-flow systems assign security labels and prevent illicit flows through both data and control dependencies.
- Declassification intentionally releases selected information and must specify what, where, when, and to whom release is allowed.
- Timing, resource use, exceptions, and speculative execution can form covert or side channels outside a simple value model.
- Hyperproperties describe sets of traces; noninterference is not generally a property of an individual trace.

## Resources

[https://en.wikipedia.org/wiki/Non-interference_(security)](https://en.wikipedia.org/wiki/Non-interference_(security))
