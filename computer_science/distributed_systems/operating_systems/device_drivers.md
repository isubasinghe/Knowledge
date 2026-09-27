# Device drivers

## Basic idea

A device driver translates an operating system's abstractions into a device's register, queue, DMA, and interrupt protocols. It must coordinate concurrently with both hardware and software while respecting ordering, lifetime, and security boundaries.

## Key facts

- MMIO exposes device registers through specially mapped physical addresses.
- DMA lets a device transfer data without the CPU copying every byte; an IOMMU restricts device-visible memory.
- Descriptor rings separate submission and completion and amortize synchronization.
- Interrupts signal asynchronous events; polling can outperform interrupts at sustained high rates.
- Memory barriers order descriptor writes, doorbells, and completion reads across CPUs and devices.
- User-space drivers trade kernel mediation for explicit isolation, pinning, and resource management.

## Resources

[https://en.wikipedia.org/wiki/Device\_driver](https://en.wikipedia.org/wiki/Device_driver)
