---
title: "Mathematical Foundations of ML class notes — page 15"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 15
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Suppose we have N samples drawn iid

$$ D = \{v_1, v_2, v_3, \dots, v_N\} \sim \text{iid } P_v $$
$$ v_i \in \mathbb{R}^d $$

Goal : Estimate $P_v$, given D.

Assume $P_\theta(v)$ as the model density

compute $$ D_{KL}(P_v \| P_\theta) = \int_v P_v(v) \log \frac{P_v(v)}{P_\theta(v)} dv $$

$$ \theta^* = \underset{\theta}{\text{argmin}} D_{KL}(P_v \| P_\theta) $$

$$ = \underset{\theta}{\text{argmin}} \left[ \int \cancel{P_v(v) \log P_v(v)} dv - \int P_v(v) \log P_\theta(v) dv \right] \quad \text{Independent of } \theta. $$

$$ = \underset{\theta}{\text{argmin}} - \int_v P_v(v) \log P_\theta(v) dv $$

$$ = \underset{\theta}{\text{argmin}} - \underset{P_v}{\mathbb{E}} \log P_\theta(v) $$

from the Law of Large numbers.
