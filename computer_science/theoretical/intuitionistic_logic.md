# Intuitionistic logic

## Basic idea

Intuitionistic logic treats a proof as a construction rather than accepting truth solely from the impossibility of falsity. Unlike classical logic, it does not admit the law of excluded middle or double-negation elimination as universal principles. It underlies constructive mathematics, type theory, and proof assistants.

## Key formulas

- Negation is implication to absurdity: $\neg P := P \to \bot$.
- Excluded middle is not generally derivable: $\nvdash P \lor \neg P$.
- Double-negation elimination is not generally derivable: $\nvdash \neg\neg P \to P$.
- The constructive direction remains valid: $\vdash P \to \neg\neg P$.
- Modus ponens remains valid: $P,\ P \to Q \vdash Q$.
- Under Curry–Howard: propositions correspond to types and proofs correspond to programs.

## Resources

[https://en.wikipedia.org/wiki/Intuitionistic\_logic](https://en.wikipedia.org/wiki/Intuitionistic_logic)
