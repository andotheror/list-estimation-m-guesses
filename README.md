# What Are M Guesses Worth? The Sharp Minimax Risk of List Estimation

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/what-are-m-guesses-worth-the-sharp-minimax-risk-of-list-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25687841)

If a system proposes M candidate estimates and a selector picks the best one, how much data can the extra guesses replace?

For a signal of smoothness s observed with n units of precision, the paper determines the minimax squared error of the best of M estimates up to a factor 1+o(1). The error is n^(−2s/(2s+1)) times an explicit function of log(M)/n^(1/(2s+1)). It starts at Pinsker's constant for one estimate. If log M is much larger than n^(1/(2s+1)), the data no longer matter and the error is of order (log M)^(−2s).

Keywords: list estimation, multiple hypotheses, minimax risk, best-of-m, oracle selection, high-dimensional mean estimation, rate-distortion
