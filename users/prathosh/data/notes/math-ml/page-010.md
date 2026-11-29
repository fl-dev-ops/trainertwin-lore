---
title: "Mathematical Foundations of ML class notes — page 10"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 10
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Distribution Estimation**

Given $D = \{(x_i, y_i)\} \sim \text{iid } P_{xy}$

Examples:
i) Estimate $P_{y|x}$ : Classification, $y \in \{1, 2, .. K\}$
$P_{y|x}$ Regression, $y \in \mathbb{R}^K$

ii) Estimate $P_x, P_y$ or $P_{xy}, P_{x|y}$
$P_x$

In all conditionals, $P_{x|y} (x|y=y)$

**Probability density function:**

Give a CRV with a dist function $P_x$, density function $p_x: X \to \mathbb{R}^+$, s.t
$$P_x(x) = \int_{-\infty}^x p_x(x) dx$$

**The Challenge with ML**

**Boxed:** Given $D \sim$ iid from unknown $P_x$, Estimate $P_x$

Challenge: $P_x$ is completely unknown.
