# Bayesian inference

## Basic idea

Bayesian inference updates uncertainty about hypotheses when evidence arrives. A prior represents belief before seeing the data, the likelihood describes how each hypothesis could produce that data, and Bayes' theorem combines them into a posterior.

## Key formulas

- Bayes' theorem: $P(H\mid D)=\dfrac{P(D\mid H)P(H)}{P(D)}$.
- Evidence: $P(D)=\sum_h P(D\mid h)P(h)$ for discrete hypotheses.
- Posterior odds: $\dfrac{P(H_1\mid D)}{P(H_2\mid D)}=\dfrac{P(D\mid H_1)}{P(D\mid H_2)}\dfrac{P(H_1)}{P(H_2)}$.
- Posterior predictive: $P(x\mid D)=\sum_h P(x\mid h,D)P(h\mid D)$.
- Solomonoff induction uses an algorithmic prior that favours shorter computable hypotheses.

## Resources

[https://en.wikipedia.org/wiki/Bayesian\_inference](https://en.wikipedia.org/wiki/Bayesian_inference)
