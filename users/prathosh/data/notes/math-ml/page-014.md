---
title: "Mathematical Foundations of ML class notes — page 14"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 14
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Define
$$ \underset{P_x}{\mathbb{E}} -\log Q(x) = H(P, Q) $$
$$ \hookrightarrow \text{cross-entropy} $$

Consider
$$ -H(P) + H(P, Q) $$
$$ + \sum p(x) \log p(x) - \sum P_x \log q(x) $$

$$ D_{KL}(P || Q) = \sum p(x) \log \frac{p_x(x)}{q_x(x)} $$

**KL-divergence**.

To show:
$$ D_{KL}(P || Q) \neq D_{KL}(Q || P) $$
$$ D_{KL} \ge 0 $$
$$ D_{KL} = 0 \quad \text{iff} \quad \mathbb{P} = \mathbb{Q} $$

$$ D_{KL}(P_x || q_x) = \int_x P_x(x) \log \frac{P_x(x)}{Q_x(x)} dx $$
