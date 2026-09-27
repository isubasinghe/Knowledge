# Microkernels

## Basic idea

A microkernel keeps only fundamental mechanisms in privileged mode—typically address spaces, scheduling, interrupts, and inter-process communication—while filesystems, drivers, and other services run in user space. The design reduces the trusted computing base and isolates faults at the cost of additional IPC and context-switch boundaries.

## Key facts

- L4-family kernels optimize synchronous IPC as a foundational primitive.
- User-space servers communicate through messages rather than direct kernel calls for every service.
- Capability-based microkernels use capabilities to control access to kernel objects and endpoints.
- seL4 provides machine-checked functional-correctness and security proofs for its kernel.
- Fast paths, batching, shared-memory data planes, and careful scheduling reduce IPC overhead.
- Multiserver designs improve isolation but make bootstrap, naming, routing, and failure recovery explicit.

## Resources

- [The seL4 microkernel](https://sel4.systems/)
- [Liedtke, “On micro-kernel construction”](https://doi.org/10.1145/224056.224075)
