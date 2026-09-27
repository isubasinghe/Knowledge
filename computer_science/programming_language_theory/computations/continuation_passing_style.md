# Continuation-passing style

## Basic idea

Continuation-passing style makes the rest of a computation explicit as a function. Every call becomes a tail call, intermediate control state becomes data, and control operators can be explained by how continuations are captured or transformed.

## Key facts

- A direct function $A\to B$ becomes roughly $A\to(B\to R)\to R$ under a call-by-value CPS translation.
- Function calls pass an explicit continuation instead of returning to an implicit stack frame.
- CPS conversion fixes evaluation order and names intermediate results, making it useful in compiler intermediate representations.
- Exceptions, backtracking, coroutines, and non-local exits can be encoded by choosing or manipulating continuations.
- Delimited continuations capture only the control context up to a prompt, unlike undelimited `call/cc`.
- Defunctionalizing continuations produces a first-order stack or abstract machine.

## Resources

[https://en.wikipedia.org/wiki/Continuation-passing_style](https://en.wikipedia.org/wiki/Continuation-passing_style)
