# AI-generated Research Notes
I am sharing these drafts as I work through the proofs and look for ways to simplify them. 

## Deterministic Sorting of $X + Y$ in $O(n^2\log\log n)$ Time Using Only Pair-Sum Comparisons
[PDF](./xy-deterministic-pair-sums.pdf) · [LaTeX source](./xy-deterministic-pair-sums-source.zip)

Working draft (written by ChatGPT). The algorithm compares only original pair sums and uses $O(n^2)$ words of logarithmic size. In $O(n^2)$ worst-case time it builds two partitions of the indexed sums, one into polylogarithmically many sorted lists and one into globally ordered groups of polylogarithmic size (Theorem 1.1). Sorting each group gives a deterministic $O(n^2\log\log n)$ worst-case bound for the full order (Corollary 1.2).

See also [Mingxuan Yin's deterministic quadratic-time algorithm with gap comparisons](https://hexagonmath.org/2612.13595v2) and the [earlier randomized draft using only pair-sum comparisons](./xy-pair-sum-sorting.pdf).

## Directed Reachability in Minor-Free Graphs Is in Deterministic Logspace
[PDF](./minor-free-reachability.pdf) · [LaTeX source](./minor-free-reachability-source.zip) · [Supplement to §17.4](https://github.com/rogi52/directed-minor-free-reachability/blob/main/supplement/README.md) · [Lean 4 proof of Theorem 1.1](https://github.com/rogi52/directed-minor-free-reachability) · [Lean 4 proof of Theorem 1.2](https://github.com/rogi52/directed-planar-reachability)

Working draft (written by ChatGPT). For every fixed finite simple graph $H$, one deterministic machine decides directed reachability in $O_H(\log(n+2))$ work bits on graphs whose underlying simple graph excludes $H$ as a minor. The input contains only the directed graph and the two terminals. No embedding or decomposition is supplied.

ChatGPT formalized the fixed-minor result (Theorem 1.1) and the planar result (Theorem 1.2) in Lean 4. The [standalone planar paper](https://github.com/rogi52/directed-planar-reachability/blob/main/directed-planar-reachability.pdf) numbers the planar result Theorem 1.1.

The supplement clarifies how the root is handled in §17.4 and explains where the formal proof uses different arguments.

## NP-Hardness of the Minimum Circuit Size Problem from Two Circuit Lower Bounds
[PDF](./mcsp-two-lower-bounds.pdf) · [LaTeX source and checks](./mcsp-two-lower-bounds-source.zip) · [Lean 4 formalization](https://github.com/rogi52/mcsp-two-lower-bounds)

Working draft (written by ChatGPT). Under two almost-everywhere circuit lower bounds, Theorem 1.1 gives a uniform deterministic quasipolynomial-time reduction from SAT to ordinary MCSP on complete truth tables. The reduction takes the AND of nonadaptive queries.

ChatGPT formalized Theorem 1.1 in Lean 4. The two circuit lower bounds remain hypotheses.

The result removes the separate NIWI assumption for the circuit-size conclusion of [Hirahara and Ilango, Theorem V.7](https://www.rahulilango.com/papers/MCSP-Proceedings-2025.pdf#page=12). The joint promise involving time-bounded Kolmogorov complexity remains outside the claim.

## Near-Logarithmic Space for Directed Reachability in Minor-Free Graphs
[PDF](./directed-reachability-nearlog.pdf) · [Lean 4 formalization](https://github.com/rogi52/directed-reachability-nearlog)

Theorem 1.1 is formally verified in Lean 4.

## Exact Hypervolume in Four Dimensions in Optimal Deterministic Time
[PDF](./hv4.pdf) · [C++20 implementation and benchmarks](https://github.com/rogi52/hv-4d-nlogn)

## Sorting $X + Y$ in Expected Quadratic Time Using Only Pair-Sum Comparisons
[PDF](./xy-pair-sum-sorting.pdf)

## An $O(\log^{5/3} n)$-Space Algorithm for Directed Reachability in Minor-Free Graphs
[PDF](./directed-reachability.pdf)

See also the [later draft with a near-logarithmic space bound](./directed-reachability-nearlog.pdf).

## Average-Case Lower Bounds for Near-Linear-Width Branching Programs in NEXP
[PDF](./average-case-bp.pdf) · [Lean 4 formalization](https://github.com/rogi52/average-case-bp)

Theorem 1.1 is formally verified in Lean 4.

## 0-1 Knapsack in $n \Delta^{1 + o(1)}$ Time
[PDF](./knapsack-max-weight.pdf)

## Faster Knapsack via Packed Local Ranks
[PDF](./knapsack-packed.pdf)

## Longest Increasing Subsequence and String Alignment in Polynomial Time and Sublinear Space
[PDF](./lis-lcs-space.pdf)

## Almost-Logarithmic Deterministic Space for ReachFewL
[PDF](./reachfewl-almost-log.pdf)

## ReachFewL = L
[PDF](./reachfewl_equals_l.pdf) · [Lean 4 formalization](https://github.com/rogi52/reachfewl-equals-l)

ChatGPT formalized Theorem 1.1 in Lean 4. The proof [makes the choice of constants in §9.4 explicit](https://github.com/rogi52/reachfewl-equals-l/blob/main/docs/NUMERICS.md#constant-choice-at-the-forecast-boundary) for $j=0$.

## Randomized Sorting of $X + Y$ in Expected Quadratic Time
[PDF](./xy_quadratic_randomized.pdf)

See also the [later draft using only pair-sum comparisons](./xy-pair-sum-sorting.pdf).

## Deterministic Sorting of $X + Y$ in Quadratic Time on the Real RAM
[PDF](./xy-sorting.pdf)

## Deterministic Primality Testing in Near-Cubic Time
[PDF](./primality.pdf)

[Chaoyang Qin and Xiaoming Sun (arXiv:2612.17054)](https://arxiv.org/abs/2612.17054) give a related near-cubic deterministic primality test. 
I developed the algorithm in this draft independently. 
I am still comparing the two approaches in detail. 