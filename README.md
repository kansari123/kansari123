![Kamran Ansari · Physics, quantum information and analysis at Stanford University. The curves show Fourier sums as the number of waves increases.](assets/interference.svg)

My research asks how sharply waves can concentrate and how reliably noisy quantum circuits can process a signal.

[Mathematical questions](#resolutions-to-open-mathematical-questions) · [Quantum research](#selected-quantum-research)

## Resolutions to open mathematical questions

### [How high can a sum of waves peak?](https://github.com/kansari123/fourier-norm-bounds)

*Sharp Fourier norm bounds above two and the transition at four* · December 2026

**The open problem.** How big a spike can an average hide? For a sum of $n$ waves, we knew how to bound the peak from the mean square. [In 2016, Tamás Erdélyi asked](https://arxiv.org/pdf/1602.02315#page=7) what the sharp bound becomes when we average higher powers, giving more weight to the largest values.

**The answer.** The paper gives matching bounds for every fixed exponent above two. The surprise comes at four. Set the average of $|f|^4$ to one. Erdélyi’s examples reached peaks of order $\sqrt n$, while his upper bound allowed $n^{3/4}$. Combining [peaks of several widths](assets/peak-widths.svg) in one signal gives the sharp scale

$$
\sqrt n\,(\log(2n))^{1/4}.
$$

**Why it matters.** If every wave completes a whole number of cycles in the observation interval, the peak is at most $\sqrt n$. With arbitrary frequencies, the peak can exceed **any fixed multiple** of $\sqrt n$ as $n$ grows. The fourth root of the logarithm tells us how far the familiar bound can fail.

[**Read the paper**](https://github.com/kansari123/fourier-norm-bounds/blob/main/paper/fourier-norm-bounds.pdf) · [See the original bounds](https://github.com/kansari123/fourier-norm-bounds#what-was-open) · [Try eight waves](https://github.com/kansari123/fourier-norm-bounds/blob/main/examples/README.md) · [Check the Lean proof](https://github.com/kansari123/fourier-norm-bounds/tree/main/lean)

## Selected quantum research

| Research | Question |
| --- | --- |
| [Error-aware quantum signal processing](https://github.com/kansari123/eaqsp) | Can two circuits compute the same polynomial while responding differently to the same phase errors? |
| [Adaptive phase estimation](https://github.com/kansari123/Adaptive-Phase-Estimation-w-QSP-comparator-on-a-superconducting-processor) | Can a superconducting processor estimate a phase by asking a sequence of yes-or-no questions? |
| [Quantum spectral atlases](https://github.com/kansari123/Quantum-Spectral-Atlas-for-Infinitely-Large-Graphs) | How many properties of a large graph can we recover from one set of quantum measurements? |
