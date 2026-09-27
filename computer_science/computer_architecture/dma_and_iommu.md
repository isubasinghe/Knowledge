# DMA and IOMMUs

## Basic idea

Direct memory access lets devices transfer data without having the CPU copy each word. An IOMMU translates and restricts device-visible addresses, providing isolation, remapping, and controlled access to physical memory.

## Key facts

- A driver allocates or pins buffers, programs device descriptors, and coordinates ownership with the device.
- Scatter-gather DMA describes a transfer using multiple non-contiguous memory regions.
- Cache-coherent DMA still requires ordering around descriptor publication, completion, and ownership changes; non-coherent systems also require explicit cache maintenance.
- The IOMMU maps I/O virtual addresses to physical pages and enforces per-device access permissions.
- IOTLBs cache translations; invalidation and mapping churn can affect device throughput.
- Interrupts or polling report completion; interrupt moderation and queue design trade latency for throughput.

## Resources

- [Direct memory access](https://en.wikipedia.org/wiki/Direct_memory_access)
- [Input–output memory management unit](https://en.wikipedia.org/wiki/Input%E2%80%93output_memory_management_unit)
