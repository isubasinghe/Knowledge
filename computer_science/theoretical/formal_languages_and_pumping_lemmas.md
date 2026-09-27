# Formal languages and pumping lemmas

## Basic idea

Formal-language theory relates grammars and automata to classes of languages. Pumping lemmas derive a repeatable decomposition from the finite state or finite nonterminal structure and are mainly tools for proving that a language is not in a class.

## Key facts

- Regular pumping lemma: sufficiently long $w\in L$ decomposes as $w=xyz$, with $|xy|\le p$, $|y|>0$, and $xy^iz\in L$ for every $i\ge0$.
- The context-free pumping lemma uses $w=uvxyz$ and pumps $v$ and $y$ together.
- Satisfying a pumping property is necessary but not sufficient for regularity or context-freeness.
- Myhill–Nerode gives an exact characterization: a language is regular iff it has finitely many right-congruence classes.
- Nerode equivalence is $x\equiv_Ly$ iff $\forall z.\ xz\in L\Leftrightarrow yz\in L$.
- Those equivalence classes correspond exactly to the states of the unique minimal DFA up to renaming.

## Resources

[https://en.wikipedia.org/wiki/Pumping_lemma_for_regular_languages](https://en.wikipedia.org/wiki/Pumping_lemma_for_regular_languages)
