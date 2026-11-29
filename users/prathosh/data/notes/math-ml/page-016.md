---
title: "Mathematical Foundations of ML class notes — page 16"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 16
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ \underset{P_v}{\mathbb{E}} \log P_\theta(v) \approx \frac{1}{N} \sum_{i=1}^N \log P_\theta(v_i) $$
where $v_i \sim iid \ P_v$.

$$ \frac{1}{N} \sum_{i=1}^N \log P_\theta(v_i) \longrightarrow \underset{P_v}{\mathbb{E}} \log P_\theta(v) $$
as $N \to \infty$.

$$ \theta^* = \underset{\theta}{\operatorname{argmin}} \left[ -\frac{1}{N} \sum_{i=1}^N \log P_\theta(v_i) \right] $$
$v_i \sim iid \ P_v$.

$\equiv$ minimal $D_{KL}$ estimator.

$$ = \underset{\theta}{\operatorname{argmax}} \left[ \frac{1}{N} \sum_{i=1}^N \log P_\theta(v_i) \right] $$

$P_\theta(v_i) \equiv$ likelihood of $v_i$ under $P_\theta$.

$\equiv$ maximum likelihood estimator.
