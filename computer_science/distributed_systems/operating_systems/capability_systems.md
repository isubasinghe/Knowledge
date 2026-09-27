# Capability systems

## Basic idea

A capability is an unforgeable reference that identifies an object and carries authority to perform operations on it. Possessing the capability is what grants access, avoiding ambient authority and making delegation explicit. Capability systems appear in operating systems such as seL4, Barrelfish, and KeyKOS and in capability-oriented language designs.

## Key facts

- A capability conceptually pairs an object reference with a set of rights.
- Capabilities can be transferred through controlled IPC and attenuated to fewer rights.
- The authority graph records which subjects can reach which objects through their capabilities.
- Capability derivation supports delegation and revocation of descendant capabilities.
- Capabilities reduce confused-deputy problems by making the authority used for an operation explicit.
- A capability is not merely a guessable identifier: it must be protected from forgery and unauthorized copying.

## Resources

[https://en.wikipedia.org/wiki/Capability-based\_security](https://en.wikipedia.org/wiki/Capability-based_security)
