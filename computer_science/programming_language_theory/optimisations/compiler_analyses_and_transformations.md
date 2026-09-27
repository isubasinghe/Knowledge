# Compiler analyses and transformations

## Basic idea

Compiler optimizations depend on conservative analyses of value flow, memory effects, and object lifetime. Their results justify transformations while preserving the observable behavior required by the language semantics.

## Key facts

- Register allocation maps temporaries to a finite register set using graph coloring, linear scan, or region-based variants; spills move values to memory.
- Escape analysis determines whether an allocation outlives a scope or becomes reachable elsewhere, enabling stack allocation and scalar replacement.
- Alias analysis approximates whether two references can denote the same location; flow, context, field, and path sensitivity trade cost for precision.
- Interprocedural points-to analysis summarizes effects across calls and supports devirtualization and memory optimization.
- Supercompilation symbolically unfolds execution, propagates information, and folds repeated configurations to specialize programs.
- Widening or homeomorphic embedding prevents infinite specialization; generalization controls code explosion.
- Analyses must remain sound in the presence of calls, concurrency, undefined behavior, exceptions, and foreign code according to the source language.

## Resources

[https://en.wikipedia.org/wiki/Program_analysis](https://en.wikipedia.org/wiki/Program_analysis)
