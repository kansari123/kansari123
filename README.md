## Hi, I’m Kamran 👋

I study [physics at Stanford](https://profiles.stanford.edu/kamran-ansari) and co-founded [FluxWear](https://www.fluxwear.com/) with my sister. My thesis is on making quantum signal processing less sensitive to errors.

### Resolutions to open mathematical questions

**[Sharp Fourier norm bounds above two and the transition at four](https://github.com/kansari123/fourier-norm-bounds#readme)** · [PDF](https://github.com/kansari123/fourier-norm-bounds/blob/main/paper/fourier-norm-bounds.pdf) · [Lean proof](https://github.com/kansari123/fourier-norm-bounds/blob/main/lean/Erdelyi.lean#L83)

Suppose you observe a sum of waves for one second. How large can its peak be **during that second** compared with its average size? I proved the sharp growth rates for the powers above two that [Erdélyi left open](https://arxiv.org/pdf/1602.02315#page=7). At four, the key was to line up peaks of different widths.

**[Sharp extrapolation of exponential sums](https://github.com/kansari123/exponential-sum-extrapolation#readme)** · [PDF](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/paper/sharp-extrapolation.pdf) · [Lean proof](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/lean/Main.lean#L70)

How large can the signal get **after that second**? Given its root mean square over the first second, I proved the exact bound at the endpoint and at every distance beyond it. This answers questions from [Erdélyi](https://arxiv.org/pdf/1602.02315#page=4) and [Zhang](https://arxiv.org/pdf/2607.10501v2#page=10). [Two waves](https://github.com/kansari123/exponential-sum-extrapolation/blob/main/examples/README.md) are enough to see why nearly equal frequencies matter.

### Quantum computing

- [eaqsp](https://github.com/kansari123/eaqsp) is my Python package for finding quantum circuits that compute the same polynomial with less sensitivity to phase errors.
- For [adaptive phase estimation](https://github.com/kansari123/Adaptive-Phase-Estimation-w-QSP-comparator-on-a-superconducting-processor), I used one qubit on IBM Marrakesh to estimate an unknown angle, one yes-or-no question at a time.
- My work on [quantum spectral atlases](https://github.com/kansari123/Quantum-Spectral-Atlas-for-Infinitely-Large-Graphs) shows how to estimate a graph’s spectral density and effective resistance from the same quantum measurements.

[ansarik@stanford.edu](mailto:ansarik@stanford.edu)
