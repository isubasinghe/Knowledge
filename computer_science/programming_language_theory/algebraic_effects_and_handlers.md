# Algebraic effects and handlers

## Basic idea

Algebraic effects describe computations by abstract operations; handlers assign those operations meanings. A handler receives both an operation request and a delimited continuation, allowing effects such as exceptions, state, nondeterminism, and coroutines to be modularly interpreted.

## Key facts

- An effect signature declares operations independently of their implementation.
- `perform` invokes an operation; a handler supplies clauses for returned values and operations.
- The operation clause may resume, discard, or invoke the captured continuation multiple times.
- Deep handlers reinstall themselves around resumptions; shallow handlers do not.
- Algebraic operations commute with sequencing in a way captured by algebraic theories; continuations and some control effects require extra care.

## Resources

[https://en.wikipedia.org/wiki/Effect_system#Algebraic_effects](https://en.wikipedia.org/wiki/Effect_system#Algebraic_effects)
