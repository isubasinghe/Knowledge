# Bidirectional type checking

## Basic idea

Bidirectional type checking divides typing into two modes: *synthesis* infers a type from a term, while *checking* verifies a term against a type already known from context. Eliminations such as variables and applications usually synthesize; introductions such as lambdas usually check. The split supports expressive type systems with predictable annotations and local error messages.

## Key formulas

- Synthesis: $\Gamma \vdash e \Rightarrow A$ means that $e$ produces type $A$.
- Checking: $\Gamma \vdash e \Leftarrow A$ means that $e$ is checked against type $A$.
- Variable: $\dfrac{x:A\in\Gamma}{\Gamma\vdash x\Rightarrow A}$.
- Application: $\dfrac{\Gamma\vdash f\Rightarrow A\to B \qquad \Gamma\vdash a\Leftarrow A}{\Gamma\vdash f\,a\Rightarrow B}$.
- Lambda: $\dfrac{\Gamma,x:A\vdash e\Leftarrow B}{\Gamma\vdash \lambda x.e\Leftarrow A\to B}$.
- Annotation: $\dfrac{\Gamma\vdash e\Leftarrow A}{\Gamma\vdash (e:A)\Rightarrow A}$.
- Mode switch: a synthesised type may be checked when it is equal to, or a subtype of, the expected type.

## Resources

[Bidirectional Typing — Dunfield and Krishnaswami](https://arxiv.org/abs/1908.05839)
