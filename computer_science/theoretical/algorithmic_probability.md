# Algorithmic probability

## Basic idea

Algorithmic probability assigns higher probability to outputs produced by shorter programs. For a prefix-free universal machine, feeding it fair random bits induces a universal semimeasure. It formalises Occam's razor and is closely related to the prior used by Solomonoff induction.

## Key formulas

- Universal a priori probability: $m_U(x) = \sum_{p:U(p)=x} 2^{-|p|}$.
- Solomonoff semimeasure: $M_U(x) = \sum_{p:x\sqsubseteq U(p)} 2^{-|p|}$, summing programs whose output begins with $x$.
- Prefix-free programs obey Kraft's inequality: $\sum_p 2^{-|p|} \leq 1$.
- Levin's coding theorem: $K_U(x) = -\log_2 m_U(x) + O(1)$.
- The universal semimeasure multiplicatively dominates every lower-semicomputable semimeasure.
- These universal quantities are lower-semicomputable but not computable.

## Resources

[https://en.wikipedia.org/wiki/Algorithmic\_probability](https://en.wikipedia.org/wiki/Algorithmic_probability)
