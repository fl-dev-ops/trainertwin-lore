---
title: "Mathematical Foundations of ML class notes — page 37"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 37
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \log p_{\theta}(x) - \sum_{z} q(z) \log \frac{p_{\theta}(x) \cdot p_{\theta}(z|x)}{q(z)}$

$= \cancel{\log p_{\theta}(x)} - \cancel{\log p_{\theta}(x)} - \sum q(z) \log \frac{p_{\theta}(z|x)}{q(z)}$

$= \sum_{z} q(z) \log \frac{q(z)}{p_{\theta}(z|x)}$

$= D_{KL} \left( q(z) \,\|\, p_{\theta}(z|x) \right)$

$= l(\theta) - F_{\theta}(q)$

Max $F_{\theta}(q) = l(\theta)$, by construction.

$\therefore l(\theta) - F_{\theta}(q) = 0$ iff $D_{KL} \left( q(z) \,\|\, p_{\theta}(z|x) \right) = 0$

**Boxed:** $\Rightarrow q^*(z) = p_{\theta}(z|x)$

**An iterative Algorithm for optimizing $l(\theta)$.**

Initialize $\theta'$

For $t=1$ to convergence.
do:
