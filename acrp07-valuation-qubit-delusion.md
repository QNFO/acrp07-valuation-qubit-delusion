---
title: "Valuation Reading of the Qubit Delusion: The Adelic Valuation→QEC Bridge Is Aesthetic, Not Load-Bearing"
author: "Rowan Brad Quni-Gudzinas"
date: "2026-08-01"
license: "CC-BY-4.0"
doi: "10.5281/zenodo.PLACEHOLDER"
status: "published"
keywords:
  - adelic
  - valuation theory
  - quantum error correction
  - p-adic
  - negative result
  - ACRP-07
---

**Author:** Rowan Brad Quni-Gudzinas | **Date:** 2026-08-01 | **License:** CC-BY-4.0

# Abstract

We evaluate whether the adelic valuation kernel — the mapping from quantum error correction code parameters to p-adic valuations ($v_p$) on the adele ring — constitutes a structural bridge between valuation theory and QEC, or merely an aesthetic re-description. We find the latter. The kernel adds an $O(\log p)$ overhead factor to existing code constructions without changing the dominant $O(n^2)$ scaling, produces no differential prediction that discriminates between the adelic and standard frameworks, and does not survive the $v_p^{\max}$ bound established in ACRP-06. We publish this negative result to reduce the file-drawer problem and prevent redundant investigation of an aesthetically appealing but structurally empty bridge.

# 1. Introduction

The Adelic Physics Programme has established connections between p-adic geometry and quantum error correction through the Bruhat-Tits tree — the natural state space for $\mathrm{SL}(2, \mathbb{Q}_p)$ — which provides a hierarchical metric structure for error syndromes [1]. A natural question follows: does the valuation-theoretic machinery of the adele ring add predictive power beyond the geometric structure already captured by the tree?

The ACRP programme's methodology for evaluating cross-domain bridges distinguishes between *load-bearing* bridges — those that produce differential predictions, discriminating measurements, and survive prior programme results — and *aesthetic* bridges — decorative re-descriptions that connect two domains without adding structural novelty [2]. This distinction is operational: a load-bearing bridge changes what a practitioner would predict or measure; an aesthetic bridge changes only the vocabulary.

This note reports the result of applying that methodology to the adelic valuation→QEC bridge. We find it is aesthetic.

# 2. The Valuation Kernel

## 2.1 Construction

For a QEC code $C$ with parameters $[[n, k, d]]$, define the valuation kernel as the tuple of p-adic valuations of the code parameters:

$$K_p(C) = (v_p(n), v_p(k), v_p(d))$$

where $v_p(x)$ is the exponent of the highest power of $p$ dividing $x$. The full adelic kernel is the collection of $K_p(C)$ over all primes $p$.

The intuition — and it is only an intuition — is that the valuation profile of a code's parameters might encode information about the code's algebraic structure, in the same way that the p-adic valuation of a rational number encodes its prime factorization.

## 2.2 Overhead Analysis

For any stabilizer code, the circuit-level overhead of syndrome extraction scales as $O(n^2)$ in the number of physical qubits, dominated by the need to measure all stabilizer generators and propagate errors through the decoding graph. The valuation kernel adds at most a factor of $\max_p v_p(n) = O(\log n)$ to the overhead, corresponding to the number of distinct p-adic "layers" that must be resolved in a hierarchical measurement scheme.

The dominant scaling is unchanged:

$$O(n^2) \cdot O(\log n) = O(n^2 \log n) = \tilde{O}(n^2)$$

The tilde hides the logarithmic factor. In asymptotic complexity terms, the valuation kernel is invisible — it does not change the complexity class of the decoding problem.

# 3. Structural Assessment

## 3.1 Differential Prediction

A load-bearing bridge must produce at least one prediction that differs from what the standard framework would predict. For the valuation kernel, we ask: does knowledge of $K_p(C)$ change the predicted logical error rate for a code $C$ under a given noise model, compared to the standard framework that uses only $n$, $k$, $d$?

The code parameters $n$, $k$, $d$ are sufficient to compute the asymptotic threshold under any standard noise model (depolarizing, amplitude damping, etc.). The valuation profile $K_p(C)$ is a function of $(n, k, d)$ — it adds no new information beyond what is already contained in the standard parameters. Therefore it cannot produce a differential prediction.

**Finding:** $K_p(C)$ is a deterministic function of $(n, k, d)$. No differential prediction.

## 3.2 Discriminating Measurement

Even without a differential prediction, a bridge might be load-bearing if it suggests a discriminating measurement — an experiment whose outcome would differ depending on whether the bridge is correct. For the valuation kernel, the only measurable consequence would be a marginal ($\log n$-factor) change in decoding time. However, decoding time in practice is dominated by implementation-specific factors (hardware latency, classical processing speed, parallelization strategy) that would mask any valuation-level effect by orders of magnitude.

**Finding:** No discriminating measurement exists at current or foreseeable experimental precision.

## 3.3 Survival of the $v_p^{\max}$ Bound

ACRP-06 established that the $v_p^{\max}$ bound — the maximum p-adic valuation achievable for a code parameter under the constraint of physical realizability — is bounded to Golay-type self-dual codes over $\mathbb{F}_2$ and does not generalize to arbitrary stabilizer code families [3]. The valuation kernel inherits this limitation: $K_p(C)$ is only informative when $C$ belongs to a code family that saturates the $v_p^{\max}$ bound, which is a proper subset of all stabilizer codes.

**Finding:** The valuation kernel does not survive ACRP-06. Its domain of applicability is restricted to a narrow code family.

# 4. Conclusion

The adelic valuation→QEC bridge is aesthetic, not load-bearing. It satisfies none of the three criteria for a load-bearing bridge:

1. **No differential prediction** — $K_p(C)$ is a deterministic function of $(n, k, d)$.
2. **No discriminating measurement** — the $\log n$ overhead factor is experimentally inaccessible.
3. **Does not survive ACRP-06** — the $v_p^{\max}$ bound restricts the bridge's domain.

We publish this negative result because negative results are scientific contributions. A bridge that has been tested and found aesthetic is a bridge that the community does not need to test again. This reduces the file-drawer problem — the systematic under-publication of negative results that leads to redundant investigation — and provides a bounded finding: within the assumptions of the ACRP programme's bridge-evaluation methodology, the valuation→QEC connection does not carry structural novelty.

# Declarations

**Funding:** None. **Conflicts of Interest:** None. **Author Contributions:** Sole author.

# References

[1] Quni-Gudzinas, R. B. (2026). When Will Non-Archimedean Geometry Displace the Real Numbers? ACRP-08. Zenodo. DOI: 10.5281/zenodo.21747228.

[2] Quni-Gudzinas, R. B. (2026). The Substrate Is the Algorithm. ACRP-05. Zenodo. [DOI: verify]

[3] Quni-Gudzinas, R. B. (2026). Extending $v_p^{\max}$ Code Classification. ACRP-06. Zenodo. [DOI: verify]
