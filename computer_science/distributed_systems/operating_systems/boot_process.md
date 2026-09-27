# Boot process

## Basic idea

Bootstrapping moves a machine from reset into a running operating system. Each stage establishes enough hardware state and trust to load the next: reset firmware initializes a minimal platform, a loader places the kernel and metadata, and the kernel constructs memory, interrupts, drivers, and user space.

## Key facts

- Execution begins at an architecture-defined reset vector in a privileged mode.
- Firmware such as UEFI or OpenSBI initializes enough platform state to load later stages.
- A bootloader loads the kernel image, initial filesystem, command line, and hardware description.
- Device Tree or ACPI describes hardware that cannot be discovered uniformly.
- The kernel establishes page tables, exception vectors, allocators, scheduler state, and device drivers.
- Secondary cores require architecture-specific bring-up and synchronization with the boot core.

## Resources

[https://en.wikipedia.org/wiki/Booting](https://en.wikipedia.org/wiki/Booting)
