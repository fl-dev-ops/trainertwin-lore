---
title: "Deep Generative Models (GenAI, IITM) class notes — page 4"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 4
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$x_i$: Instances of a vector valued Random variable of size $d$.

***

**Generative Modeling**

Given $D = \{x_1, x_2, x_3, ..., x_n\} \sim iid \mathbb{P}_x, (\text{unknown})$

**Goal**: Estimate $\mathbb{P}_x$ & learn to sample from it.

General principle of Gen. Models:

i) Assume a parametric family on $\mathbb{P}_x$, denoted by $\mathbb{P}_\theta$

$\mathbb{P}_\theta$: Represented using Deep Neural Networks. (Model)

ii) Define & estimate a divergence (distance) metric between $\mathbb{P}_\theta$ & $\mathbb{P}_x$.

iii) Solve an optimization problem over the parameters of $\mathbb{P}_\theta$, to minimize the above divergence Metric.
