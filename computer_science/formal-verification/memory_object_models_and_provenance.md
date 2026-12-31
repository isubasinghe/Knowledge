# Memory-object models, pointer provenance, and UB

## Basic idea

Formalizing low-level languages such as C and Rust requires modeling pointers as more than flat integer addresses. Memory-object models attach allocation identity (provenance) and access permissions to pointers, while aliasing rules and undefined behavior give compilers refinement freedom to reorder, eliminate, or hoist memory accesses soundly.

## Key formulas

- Refinement with UB: target $T$ refines source $S$ ($T \sqsubseteq S$) when every observable behavior of $T$ is allowed by $S$; if $S$ triggers undefined behavior, *every* behavior of $T$ trivially refines $S$.
- Block–offset memory model (CompCert): pointers are pairs $(b,\delta)$ of an allocation block $b$ and byte offset $\delta$, making disjoint allocations structurally non-aliasing.
- Pointer provenance tracks which allocation a pointer was derived from; dereferencing through an address computed from a different object is UB even if the integer addresses coincide.
- Aliasing models restrict concurrent or overlapping reads and writes: C's type-based strict aliasing and Rust's Stacked Borrows / Tree Borrows justify load/store reordering and dead-store elimination.
- Integer–pointer round-trips break purely abstract block models; PNVI-ae-udi (exposed provenance) and strict-provenance / CHERI designs reconcile low-level bit manipulation with sound alias analysis.
- Verified systems and driver models extend object models to distinguish thread-local, shared, and MMIO/DMA memory regions whose contents may change outside the thread's own stores.

## Resources

- [Leroy & Blazy, “Formal Verification of a C-like Memory Model and Its Uses for Verifying Program Transformations” (JAR 2008)](https://doi.org/10.1007/s10817-008-9099-0)
- [Memarian et al., “Exploring C Semantics and Pointer Provenance” (POPL 2019)](https://doi.org/10.1145/3290380)
- [Jung et al., “Stacked Borrows: An Aliasing Model for Rust” (POPL 2020)](https://doi.org/10.1145/3371109)
- [Villani et al., “Tree Borrows” (PLDI 2025)](https://doi.org/10.1145/3729309)
- [Ralf Jung, “Pointers Are Complicated”](https://www.ralfj.de/blog/2018/07/24/pointers-and-bytes.html)
