# Spectral graph theory

## Basic idea

Spectral graph theory studies a graph through eigenvalues and eigenvectors of its adjacency and Laplacian matrices. Spectral structure connects connectivity, expansion, random walks, cuts, embeddings, and clustering.

## Key formulas

- Degree matrix: $D_{ii}=\deg(i)$.
- Combinatorial Laplacian: $L=D-A$.
- Quadratic form: $x^TLx=\sum_{(i,j)\in E}(x_i-x_j)^2$.
- The multiplicity of eigenvalue $0$ equals the number of connected components.
- The second-smallest eigenvalue $\lambda_2$ measures algebraic connectivity; its eigenvector is the Fiedler vector.
- Normalized Laplacian: $\mathcal{L}=I-D^{-1/2}AD^{-1/2}$.

## Resources

[https://en.wikipedia.org/wiki/Spectral\_graph\_theory](https://en.wikipedia.org/wiki/Spectral_graph_theory)
