# operating\_systems

## Basic idea

OS topics relevant to distributed and multicore systems: memory and address spaces, processes and threads, capabilities, microkernels, IPC, and hardware topology.

## Key facts

- Networked OS: each host autonomous, user does explicit network ops.
- Distributed OS: location transparency — the OS hides the network from the user.
- Core primitives: processes, threads, address spaces, file descriptors, IPC.
- Capability systems make authority explicit through unforgeable references.
- Microkernels move services out of the trusted kernel and rely on fast IPC.
- Boot, linking/loading, and drivers connect executable code to initialized hardware and kernel services.
- Multilevel page tables, TLB shootdowns, and ASIDs maintain virtual-address translations across cores.
- Descriptor rings, DMA, virtio, batching, and zero-copy shape high-performance I/O paths.
