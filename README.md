# From High Confidence to Replicability: Sharp Rates for Independence Testing

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/from-high-confidence-to-replicability-sharp-rates-for-independence-testing.html) | [DOI](https://doi.org/10.5281/zenodo.25749510)

How many samples does a discrete independence test need if two runs on fresh samples with the same random seed must agree?

For two variables with N ≥ M values, total variation separation ε and disagreement probability ρ, the paper shows that the sample complexity is of order N^(2/3)M^(1/3)/(ε^(4/3)ρ^(2/3)) + √(NM)/(ε²ρ) + 1/(ε²ρ²) for small ε and ρ. Agreement is required even for inputs between the two testing promises. A weighted quadratic statistic attains the bound while it estimates both marginal distributions. A separate black-box reduction turns high-confidence tests into replicable ones, and the paper characterizes its tradeoff between sample size and nonadaptive oracle calls. This version adds a comparison with a later independent paper that proves the same two-variable rate and extends it to more variables.

Keywords: replicability, replicable algorithms, independence testing, distribution testing, sample complexity, minimax lower bounds, high-confidence testing, oracle complexity

The [first release](main_old_2026-12-23.pdf) of December 23, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25686943)).
