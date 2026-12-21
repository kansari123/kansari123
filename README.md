## Hi, I’m Kamran 👋

I study [physics at Stanford](https://profiles.stanford.edu/kamran-ansari) and co-founded [FluxWear](https://www.fluxwear.com/) with my sister. My thesis is on making quantum signal processing less sensitive to errors.

### Resolutions to open mathematical questions

**[Sharp Fourier norm bounds above two and the transition at four](https://github.com/kansari123/fourier-norm-bounds#readme)** · [PDF](https://github.com/kansari123/fourier-norm-bounds/blob/main/paper/fourier-norm-bounds.pdf) · [Lean proof](https://github.com/kansari123/fourier-norm-bounds/blob/main/lean/Erdelyi.lean#L83)

In 2016, [Tamás Erdélyi](https://arxiv.org/pdf/1602.02315#page=7) asked how large the peak of a sum of $n$ waves can be relative to its average size. His bounds were sharp for powers up to two. The case of higher powers remained open.

This paper establishes the sharp growth rates for every exponent above two. At the critical exponent four, Erdélyi’s estimates left a gap between $\sqrt n$ and $n^{3/4}$. The paper closes that gap by proving that the optimal ratio grows like $\sqrt n\,(\log(2n))^{1/4}$.

**[Sharp extrapolation of exponential sums](https://github.com/kansari123/exponential-sum-extrapolation#readme)** · [PDF](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/paper/sharp-extrapolation.pdf) · [Lean proof](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/lean/Main.lean#L70)

For a sum of $n$ waves with root mean square one, [Tamás Erdélyi (2016)](https://arxiv.org/pdf/1602.02315#page=4) asked whether $n$ is the sharp bound at the endpoint of the observation interval. [Ruizhe Zhang (2026)](https://arxiv.org/pdf/2607.10501v2#page=10) asked whether nearly equal frequencies produce the largest possible values beyond that interval.

This paper answers both questions. The endpoint bound is exactly $n$. At every point beyond the interval, the sharp bound equals that for polynomials of degree less than $n$. [Two-wave example](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/examples/README.md)

### Quantum computing

- [eaqsp](https://github.com/kansari123/eaqsp) is my Python package for finding quantum circuits that compute the same polynomial with less sensitivity to phase errors.
- For [adaptive phase estimation](https://github.com/kansari123/Adaptive-Phase-Estimation-w-QSP-comparator-on-a-superconducting-processor), I used one qubit on IBM Marrakesh to estimate an unknown angle, one yes-or-no question at a time.
- My work on [quantum spectral atlases](https://github.com/kansari123/Quantum-Spectral-Atlas-for-Infinitely-Large-Graphs) shows how to estimate a graph’s spectral density and effective resistance from the same quantum measurements.

[ansarik@stanford.edu](mailto:ansarik@stanford.edu)
