# High-performance I/O

## Basic idea

High-throughput I/O minimizes copies, syscalls, interrupts, and shared-cache-line traffic. Devices and drivers exchange ownership of buffers through descriptor rings, with DMA moving payloads and explicit synchronization publishing work and completions.

## Key facts

- A descriptor ring contains buffer addresses, lengths, flags, and ownership state; producer and consumer indices advance modulo the ring size.
- Virtio standardizes paravirtual devices around virtqueues containing descriptor, available, and used rings.
- Zero-copy paths avoid copying payload bytes between kernel and user buffers, but still require lifetime, pinning, isolation, and completion management.
- Batching amortizes notification and synchronization overhead; polling trades CPU time for predictable low latency.
- Scatter-gather I/O describes non-contiguous buffers without coalescing them into one allocation.
- Publication and completion paths require memory barriers appropriate to coherent shared memory and device ordering.

## Resources

- [Virtio](https://en.wikipedia.org/wiki/Virtio)
- [Circular buffer](https://en.wikipedia.org/wiki/Circular_buffer)
