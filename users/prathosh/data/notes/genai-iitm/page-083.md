---
title: "Deep Generative Models (GenAI, IITM) class notes — page 83"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 83
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\mathbb{E}_{q(x_{1:T}|x_0)} \left( \text{Term} \right)
$$

since the sub-terms in (Term) depends only on subsets of $x_{1:T}$, the outer expectation can be written appropriately.

$$
J_\theta(q) = \mathbb{E}_{q(x_1|x_0)} \log p_\theta(x_0|x_1) + \mathbb{E}_{q(x_T|x_0)} \log \frac{p(x_T)}{q(x_T|x_0)}
$$
$$
+ \sum_{t=2}^T \mathbb{E}_{q(x_{t-1}, x_t|x_0)} \log \frac{p_\theta(x_{t-1}|x_t)}{q(x_{t-1}|x_t, x_0)}
$$

Consider $\mathbb{E}_{q(x_{t-1}, x_t|x_0)} ( \quad ) = \mathbb{E}_{q(x_t|x_0)} \cdot \mathbb{E}_{q(x_{t-1}|x_t, x_0)} ( \quad )$
property of the cond expectation

Rewriting the ELBO using the property of cond exp.
