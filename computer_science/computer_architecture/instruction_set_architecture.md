# Instruction-set architecture

## Basic idea

An instruction-set architecture (ISA) is the programmer-visible contract of a processor: instructions, registers, addressing, exceptions, privilege levels, and memory behavior. A microarchitecture implements that contract using pipelines, caches, speculation, and execution units that are not generally visible to software.

## Key facts

- Architectural state includes registers, program counter, privilege state, and memory-visible effects.
- RISC-V uses a small base ISA plus extensions; x86 retains variable-length, backward-compatible encodings.
- Privileged instructions control address translation, interrupts, and protection boundaries.
- Precise exceptions make execution appear to stop at one architectural instruction boundary.
- An ABI adds calling conventions, object formats, register usage, and binary interfaces on top of the ISA.
- Memory models constrain observable ordering and are part of the hardware/software contract.

## Resources

[https://en.wikipedia.org/wiki/Instruction\_set\_architecture](https://en.wikipedia.org/wiki/Instruction_set_architecture)
