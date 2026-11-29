---
title: "Algorithmic Stability I: Concentration in Hilbert Space"
status: preprint
authors:
  - Thanh Nguyen-Cung
  - Binh T. Nguyen 
venue: Plan Submit to COLT 2027
date:
paper_url: https://arxiv.org/pdf/2608.09870
paper_url_label: arXiv (old version)
paper_pdf: Algorithmic_Stability_I.pdf
---

## Research Question

[Bousquet, Klochkov, and Zhivotovskiy](https://proceedings.mlr.press/v125/bousquet20b/bousquet20b.pdf) posed the question whether the extra $\log n$ factor in moment and high-probability generalization bounds for uniformly stable algorithms be removed without strengthening the original assumptions? More broadly, can we establish sharp, dimension-free concentration inequalities for Hilbert-valued dependent random variables with heterogeneous coordinate sensitivities, and apply these inequalities to improve generalization and excess-risk guarantees for learning and optimization algorithms? 


## Abstract

We study concentration for sums of $n$ dependent random variables taking values in a separable Hilbert space and constructed from independent observations. Under two conditional centering conditions, we show that the $L_p$ norm of their sum is bounded by $15p\|\Omega\|_F$ for every $p\ge2$, where $\Omega$ is the matrix of coordinate sensitivities. We establish lower bounds matching this estimate up to universal constants for every sensitivity matrix at $p=2$ and for uniform sensitivities throughout $2\le p\le n$. For deterministic uniformly stable algorithms with bounded losses, we establish matching moment and tail bounds. We derive generalization bounds for losses and gradients that remove the factor $\log n$ from the stability term of previous bounds and replace population second moments by variances in the sampling term. For randomized algorithms under mean square uniform stability, the same improvements hold for the conditional root mean square of the generalization gap, with high probability over the training sample. For Lipschitz losses, we remove the factor $\log n$ from existing excess-risk bounds for approximate strongly convex empirical minimization and extend these bounds to empirical quadratic growth relative to the minimizer set, without assuming stability of the selected minimizers. Separately, under empirical Polyak--Łojasiewicz conditions, we establish bounds for all smooth empirical minimizers without requiring population strong convexity, population gradient domination, or stability of the selected minimizers. These bounds yield an excess-risk rate of $O(1/n^2)$ at fixed confidence in the low-noise regime. 

## What This Paper Does

**Approach.** We develop an operator-theoretic concentration framework on arbitrary product probability spaces, combining Hoeffding decompositions, mixed coordinate replacement operators, variational decomposition, weak-type $(1,1)$ estimates, Marcinkiewicz interpolation, and $L_p$–$L_q$ duality. Unlike previous approaches that rely on dyadic decompositions, our framework captures coordinate interactions through a weighted operator on the product space, thereby eliminating the extraneous $\log n$ factor and accommodating nonuniform coordinate sensitivities. 

**Main result.** Let $h_1,\ldots,h_n$ be Hilbert-valued random variables satisfying the double-centering conditions

$$
\mathbb{E}[h_i(S)\mid Z_i]=0,
\qquad
\mathbb{E}[h_i(S)\mid S_{-i}]=0.
$$

If replacing coordinate $j$ changes $h_i$ by at most $\gamma_{ij}$ in Hilbert norm, we establish

$$
\left\|\sum_{i=1}^n h_i(S)\right\|_{L_p}
\le 15p\|\Omega\|_F,
\qquad p\ge2,
$$

where $\Omega=(\gamma_{ij})$ is the coordinate sensitivity matrix with zero diagonal. This bound is independent of the dimension of the underlying Hilbert space and accommodates heterogeneous interactions between coordinates.

We establish the sharpness of the concentration inequalities through matching lower bounds, demonstrating that the logarithmic-free rates are optimal up to universal constants in the corresponding regimes.

**Applications to statistical learning.** For deterministic learning algorithms, our framework establishes refined high-probability generalization bounds for Hilbert-valued statistics, including losses, excess losses, and gradients. Specifically, for a bounded statistic $F(S,Z)$ with coordinate-dependent stability parameters, we obtain

$$
\|\Delta(S)\|
\lesssim
\gamma_{\mathrm{rms}}\log(1/\delta)
+
\sqrt{
\frac{\operatorname{Var}_Z(F(S,Z))
\log(1/\delta)}{n}
}
+
\frac{M\log(1/\delta)}{n},
$$

with probability at least $1-\delta$. This simultaneously removes the extraneous $\log n$ factor from the stability term and improves the sampling term by retaining the population variance. For randomized algorithms under mean-square uniform stability, the same framework controls the conditional root mean square of the generalization gap, with high probability over the training sample.

**Applications to optimization.** We establish improved excess-risk guarantees for empirical risk minimization and gradient-based optimization methods under weaker geometric assumptions.

For Lipschitz losses satisfying empirical quadratic growth with parameter $\lambda$, we obtain, with probability at least $1-\delta$,

$$
R(A(S))-R^\star
\lesssim
\frac{L_\ell^2\log(e/\delta)}{\lambda n}
+
L_\ell\sqrt{\frac{\Delta_{\mathrm{opt}}(S)}{\lambda}},
$$

where $\Delta_{\mathrm{opt}}(S)$ is the realized empirical optimization error. This result removes the extraneous $\log n$ factor from the statistical term and all logarithmic factors from the optimization term, without requiring population quadratic growth or stability of the selected empirical minimizers. For strongly convex Lipschitz losses, it yields the optimal statistical rate of $O(1/n)$ at fixed confidence.

Separately, for nonnegative smooth losses under empirical Polyak–Łojasiewicz (PL) conditions, we establish a dimension-free excess-risk bound that holds simultaneously for all unconstrained empirical minimizers:

$$
R(\widehat w)-R^\star
\lesssim
\frac{Lv_\star\log(e/\delta)}{\mu^2 n}
+
\frac{LG^2\log^2(e/\delta)}{\mu^2 n^2},
$$

where $v_\star$ is the stochastic gradient variance at a population minimizer, $G$ bounds the stochastic gradient norm at that minimizer, and $\mu$ is the empirical PL parameter. The result accommodates nonconvex objectives and multiple empirical minimizers without requiring population strong convexity, population gradient domination, or algorithmic stability of the selected minimizers. In particular, it achieves a fast excess-risk rate of $O(1/n^2)$ at fixed confidence in the low-noise regime $v_\star=O(1/n)$, with bounded structural parameters. We also establish guarantees for constrained empirical minimization under appropriate normal-cone PL and self-bounding conditions.

For weighted projected subgradient descent with strongly convex Lipschitz losses, we obtain

$$
R(\bar w_{S,T})-R^\star
\lesssim
\frac{L_\ell^2}{\lambda}
\left(
\frac{\log(e/\delta)}{n}
+
\frac{1}{\sqrt T}
\right).
$$

For unconstrained gradient descent under the aforementioned empirical PL and smoothness assumptions, we establish

$$
\begin{aligned}
R(w_T)-R^\star
\lesssim {}&
\frac{Lv_\star\log(e/\delta)}{\mu^2 n} +
\frac{LG^2\log^2(e/\delta)}{\mu^2 n^2} + 
\frac{L}{\mu}
\left(1-\frac{\mu}{L}\right)^T
\Delta_{\mathrm{opt}}(w_0;S),
\end{aligned}
$$

where $\Delta_{\mathrm{opt}}(w_0;S)$ denotes the initial empirical suboptimality. These guarantees explicitly separate statistical error from optimization error, showing how gradient-based methods attain the corresponding statistical rates without requiring stronger stability assumptions or contraction of the gradient descent update.

**Why it matters.** This work closes a gap in the theory of algorithmic stability by establishing worst-case optimal generalization rates without the logarithmic dependence on sample size. Beyond resolving the original open questions, it provides a unified concentration framework for scalar and Hilbert-valued statistics, deterministic and randomized learning algorithms, and convex and nonconvex optimization problems. The results also demonstrate that strong statistical guarantees can be obtained without requiring the stability of individual empirical minimizers, broadening the applicability of stability-based learning theory.

## My Contribution

- **Resolved two open problems in statistical learning theory** by eliminating the extraneous $\log n$ factor from moment and high-probability generalization bounds, without strengthening the original assumptions.

- **Developed a new operator-theoretic concentration framework** combining Hoeffding decompositions, mixed coordinate replacement operators, variational decomposition, weak-type estimates, and Marcinkiewicz interpolation to establish dimension-free concentration inequalities on arbitrary product probability spaces.

- **Established sharpness through matching lower bounds** for heterogeneous coordinate sensitivities at $p=2$, uniform sensitivities throughout $2\le p\le n$, and worst-case moment and tail bounds for deterministic uniformly stable learning algorithms.

- **Derived refined generalization guarantees for deterministic and randomized learning algorithms**, improving both the stability and sampling terms in prior bounds for losses and gradients.

- **Established improved excess-risk guarantees for empirical risk minimization and gradient-based optimization methods**, accommodating nonconvex objectives and multiple empirical minimizers without requiring stability of the selected minimizers, and achieving fast excess-risk rates of $O(1/n^2)$ at fixed confidence in the low-noise regime.

- **Identified limitations in existing stability-based optimization analyses** by constructing counterexamples to previously claimed gradient-stability and excess-risk guarantees under Polyak–Łojasiewicz conditions.