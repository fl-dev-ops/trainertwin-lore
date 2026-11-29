---
title: "Mathematical Foundations of ML class notes — page 55"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 55
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Equivalence b/w ERM & distribution Est.**

Suppose
$$D = \{x_i, y_i\}_{i=1}^n \sim \text{iid } \mathbb{P}_{xy}$$

In the prob. approach, the main problem is to estimate distributions from D,
↳ $P_x, P_{xy}, P_{y|x}$
via divergence minimization.

In the risk minimization approach.
the main problem is to estimate
a function $h: X \to Y$, from D, via
Empirical risk minimization

prob approach, Given D,
$$ \hat{\theta} = \underset{\theta}{\text{argmin}} \ D_{KL}(P_x \| P_\theta) $$

ERM, Given D,
$$ h^* = \underset{h \in \mathcal{H}}{\text{argmin}} \frac{1}{N} \sum_{i=1}^n L(h(x_i), y) $$
