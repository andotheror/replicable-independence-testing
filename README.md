# From High Confidence to Replicability: Sharp Rates for Independence Testing

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/from-high-confidence-to-replicability-sharp-rates-for-independence-testing.html) | [DOI](https://doi.org/10.5281/zenodo.25627445)

How many samples are needed to test independence of two discrete variables while replicating the same answer on fresh data?

The paper characterizes the minimax dependence on both alphabet sizes, total variation separation and disagreement probability. It connects high-confidence testing to replicable testing. Two runs share a random seed but receive independent samples and must agree with high probability even on distributions between the testing promises. The efficient direct tests cover independence, closeness and uniformity, with uniformity testing on K symbols requiring Θ((√K/ρ + 1/ρ²)/ε²) samples for small total variation separation ε and disagreement probability ρ. It also shows a limitation of black-box reductions: at constant sample overhead, a universal conversion can require exponentially many calls in the inverse squared disagreement probability.

Keywords: replicability, independence testing, distribution testing, high confidence
