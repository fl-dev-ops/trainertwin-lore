---
title: "Mathematical Foundations of ML class notes — page 35"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 35
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

We have the likelihood function $l(\theta)$
$$l(\theta) = \log p_\theta(x)$$
$$= \log \sum_z p_\theta(x,z)$$

Suppose $q(z)$ is some density over $z$.
$$l(\theta) = \log \sum_z \left[ p_\theta(x,z) \cdot \frac{q(z)}{q(z)} \right]$$
$$= \log \sum_z q(z) \cdot \left( \frac{p_\theta(x,z)}{q(z)} \right)$$
[Annotation under the term $\frac{p_\theta(x,z)}{q(z)}$: fn. of z]
$$= \log \underset{q(z)}{\mathbb{E}} \left[ \frac{p_\theta(x,z)}{q(z)} \right]$$

using Jensen's inequality & noting that
$\log$ is a concave function,
$$ \log \underset{q(z)}{\mathbb{E}} \left[ \frac{p_\theta(x,z)}{q(z)} \right] \ge \underset{q(z)}{\mathbb{E}} \log \left[ \frac{p_\theta(x,z)}{q(z)} \right] $$
$$ l(\theta) \ge F_\theta(q) $$
