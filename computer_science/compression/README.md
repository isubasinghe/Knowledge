# compression

## Basic idea

Encoding data with fewer bits by exploiting statistical structure. Lossless compression is bounded below by Shannon entropy; lossy compression trades fidelity for size.

## Key formulas

- Shannon source-coding bound: $\bar L \ge H(X)$
- Kraft inequality: $\sum_i 2^{-l_i} \le 1$
- Shannon entropy: $H(X) = -\sum_i p_i \log_2 p_i$
- Source coding: rates above entropy are asymptotically achievable; rates below entropy are not.
- Channel coding: rates below $C=\max_{p(x)}I(X;Y)$ admit asymptotically reliable codes.
- A code of distance $d$ corrects $\lfloor(d-1)/2\rfloor$ errors; Reed–Solomon codes meet the Singleton bound.
- Quantum error correction encodes logical qubits in stabilizer subspaces $[[n,k,d]]$; below threshold, growing distance suppresses logical error exponentially.
