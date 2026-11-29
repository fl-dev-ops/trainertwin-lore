---
title: "Mathematical Foundations of ML class notes — page 11"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 11
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Question**: How to estimate a density function given its samples?

Consider we have a dataset D.
$D = \{x_i\}_{i=1}^N \sim \text{iid } P_x$

i) Assume a parametric functional form on $P_x$, denoted by $P_\theta$. $x \in \mathbb{R}^d$ "Model choice"
Eg: $P_\theta^a(x) = W_1^T x + W_2$, $W_1 \in \mathbb{R}^d, W_2 \in \mathbb{R}$
$\theta = \{W_1, W_2\}$

$P_\theta^b(x) = \mathcal{N}(x; \mu, \Sigma)$
$\theta = \{\mu, \Sigma\}$, $\mu \in \mathbb{R}^d, \Sigma \in \mathbb{R}^{d \times d}$

$\theta$: parameters.

ii) Define or _compute_ a distance metric between $P_x$ & $P_\theta$.

Let d denote the "distance metric"
blw $p_x$ & $p_\theta$.

$d(P_x, P_\theta) : P_x \times P_\theta \rightarrow \mathbb{R}^+$
