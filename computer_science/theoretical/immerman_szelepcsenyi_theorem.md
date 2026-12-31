# Immerman–Szelepcsényi theorem

## Basic idea

While nondeterministic time classes are widely believed not to be closed under complement ($\mathrm{NP} \neq \mathrm{coNP}$), nondeterministic *space* classes are. The Immerman–Szelepcsényi theorem proves that $\mathrm{NSPACE}(f(n)) = \mathrm{coNSPACE}(f(n))$ for all space-constructible $f(n) \in \Omega(\log n)$, via an inductive-counting algorithm for non-reachability.

## Key formulas

- Theorem: $\mathrm{NSPACE}(f(n)) = \mathrm{coNSPACE}(f(n))$ for space-constructible $f(n) = \Omega(\log n)$.
- Immediate corollary: $\mathrm{NL} = \mathrm{coNL}$, and context-sensitive languages ($\mathrm{NSPACE}(n)$) are closed under complement (resolving the Kuroda problem).
- Core problem: deciding $\overline{\mathrm{PATH}}$ (that target $t$ is *not* reachable from $s$ in a directed graph on $N$ vertices) in $O(\log N)$ nondeterministic space.
- Inductive counting computes $c_i$, the exact number of vertices reachable from $s$ in at most $i$ steps, from $c_{i-1}$ by guessing paths of length $\le i-1$ and verifying that *all* $c_{i-1}$ reachable vertices were accounted for—rejecting if any guess is incomplete.
- Once $c_N$ is known, the machine verifies non-reachability of $t$ by guessing $c_N$ distinct reachable vertices and checking that none equals $t$.
- Together with Savitch's theorem, this shows space behaves radically differently from time with respect to both determinization and complementation.

## Resources

- [Immerman, “Nondeterministic Space Is Closed Under Complementation” (SIAM J. Comput. 1988)](https://doi.org/10.1137/0217058)
- [Szelepcsényi, “The Method of Forced Enumeration for Nondeterministic Automata” (Acta Informatica 1988)](https://doi.org/10.1007/BF00299636)
- [Immerman–Szelepcsényi theorem](https://en.wikipedia.org/wiki/Immerman%E2%80%93Szelepcs%C3%A9nyi_theorem)
