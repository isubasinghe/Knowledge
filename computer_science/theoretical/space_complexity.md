# Space complexity

## Basic idea

Space complexity measures working memory rather than time. Reusing storage makes space-bounded computation behave differently from time-bounded computation, and nondeterministic space can often be simulated with a quadratic deterministic-space overhead.

## Key facts

- $\mathrm{SPACE}(f(n))$ and $\mathrm{NSPACE}(f(n))$ bound deterministic and nondeterministic work tape space.
- Savitch's theorem: $\mathrm{NSPACE}(f(n))\subseteq\mathrm{SPACE}(f(n)^2)$ for $f(n)\in\Omega(\log n)$.
- Immerman–Szelepcsényi theorem: $\mathrm{NSPACE}(f(n))=\mathrm{coNSPACE}(f(n))$ for space-constructible $f(n)\in\Omega(\log n)$, so $\mathrm{NL}=\mathrm{coNL}$.
- Therefore $\mathrm{PSPACE}=\mathrm{NPSPACE}$.
- Reachability gives the core recursive simulation: guess a midpoint and verify two paths using depth-first reuse of space.
- The space hierarchy theorem shows that asymptotically more constructible space yields strictly more computational power.

## Resources

[https://en.wikipedia.org/wiki/Savitch%27s_theorem](https://en.wikipedia.org/wiki/Savitch%27s_theorem)
