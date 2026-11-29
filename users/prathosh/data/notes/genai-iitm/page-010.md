---
title: "Deep Generative Models (GenAI, IITM) class notes — page 10"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 10
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Generative Models**

Data
$D = \{x_1, x_2, \dots, x_n\} \sim \text{iid } P_x, x_i \in \mathbb{R}^d(x)$

**Goal**: Sample from $P_x$.

[Figure: A block diagram showing a random variable z from a normal distribution N(0,I) being input to a function g_theta(z), which outputs a random variable x-hat from a distribution P_theta(x-hat).]
$z \sim N(0,I) \rightarrow [g_\theta(z)] \rightarrow \hat{x} \sim P_\theta(\hat{x})$
$$ \theta^* = \underset{\theta}{\text{argmin}} \left[ D_f(P_x \| P_\theta) \right] $$

The above setup becomes a sampler for $P_x$,
if $P_\theta = P_x$.

**Objective**: Algorithm to minimize $D_f$ between $P_x$ & $P_\theta$, without knowing both of them, but having samples from both.

samples from $P_x$: dataset D.
samples from $P_\theta$: outputs of $g_\theta(z)$ for different z.

**Key Idea**: Integrals involving density functions can be approximated using samples drawn from the dist.

suppose we want to compute the following integral.
