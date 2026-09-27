# Linking and loading

## Basic idea

Compilation produces object files containing code, data, symbols, and relocations. A linker resolves symbols and lays sections into an executable or shared object; a loader maps that image into a process and performs the remaining dynamic relocations.

## Key facts

- Symbols connect definitions and references across translation units.
- Relocations patch addresses that were unknown when an object file was assembled.
- Static linking copies required code into the executable; dynamic linking resolves shared-library dependencies at load or call time.
- ELF separates segments used by the loader from sections used primarily by linkers and tooling.
- Position-independent code commonly accesses globals and functions through the GOT and PLT.
- Link-time optimization and linker relaxation optimize across object boundaries or shorten address-dependent instruction sequences.

## Resources

[https://en.wikipedia.org/wiki/Linker\_(computing)](https://en.wikipedia.org/wiki/Linker_(computing))
