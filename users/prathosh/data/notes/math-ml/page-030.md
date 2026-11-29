---
title: "Mathematical Foundations of ML class notes — page 30"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 30
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
P_{\theta}(v_i=a_j) = P_1^{z_i^1} \times P_2^{z_i^2} \cdots \times P_m^{z_i^m}
$$
$$
z_i = [0 \cdots 0 \underset{j^{th} pos.}{1} 0 \cdots 0]
$$
$$
P_{\theta}(v_i) = \prod_{j=1}^{M} P_j^{z_i^j} \quad, \theta = \{P_1, P_2 \cdots, P_M\}
$$
$$
\theta^* = \underset{\theta}{argmax} \frac{1}{N} \sum_{i=1}^{N} \log P_{\theta}(v_i)
$$
$$
= \underset{\theta}{argmax} \frac{1}{N} \sum_{i=1}^{N} \log \prod_{j=1}^{M} P_j^{z_i^j}
$$
$$
= \underset{P_j}{argmax} \left[ \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{M} z_i^j \log P_j \right]
$$

adding constraints to the above problem,
$$
0 \le p_j \le 1 \quad \& \quad \sum_{j=1}^{M} p_j = 1
$$

New objective.
$$
\underset{\theta}{argmax} \quad l(\theta)
$$
s.t $\quad 0 \le p_j \le 1 \quad \& \quad \sum_{j=1}^{M} p_j = 1$
