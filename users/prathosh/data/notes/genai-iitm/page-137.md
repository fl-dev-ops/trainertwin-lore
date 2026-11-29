---
title: "Deep Generative Models (GenAI, IITM) class notes — page 137"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 137
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Importance Sampling**

problem: compute $\mathbb{E}_{x \sim p_x}[f(x)]$

$\mathbb{E}_{p_x}(f(x)) = \int_x p(x) \cdot f(x) dx$

suppose $q(x)$ is another distribution on $x$.

$\mathbb{E}_{p_x} f(x) = \int_x p(x) \cdot f(x) \cdot \frac{q(x)}{q(x)} dx$

$= \int_x \frac{p(x)}{q(x)} \cdot f(x) q(x) dx$

$= \mathbb{E}_{x \sim q(x)} \left[ \frac{p(x)}{q(x)} \cdot f(x) \right]$

**Boxed:** $\mathbb{E}_{x \sim p(x)}(f(x)) = \mathbb{E}_{x \sim q(x)} \left( \frac{p(x)}{q(x)} \cdot f(x) \right)$
