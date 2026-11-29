---
title: "Deep Generative Models (GenAI, IITM) class notes — page 112"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 112
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Auto-Regressive Models**

Data that is sequential in nature
$x = \{x_1, x_2, x_3, ..., x_T\}$ single data point $\sim p_x$

Eg: A natural language sentence, $x_i \in \mathbb{R}^d$
multi variate time series

**Goal:** Estimate $p_x$ & learn to sample from it

**Solution** : parameterize $p_x$ using $p_\theta$ & learn the parameters of $p_\theta$ by optimizing a divergence metric.

$$
\theta^* = \underset{\theta}{\operatorname{argmin}} D_{KL}(p_x || p_\theta)
$$
$$
= \underset{\theta}{\operatorname{argmax}} \mathbb{E}_{p_x} \log p_\theta(x)
$$

In Auto-Regressive Models,

**Boxed:**
$$
p_\theta(x) = p_\theta(x_1, x_2, x_3, ..., x_T) = \prod_{t=1}^T p_\theta(x_t | x_{<t})
$$

where $x_{<t} = \{x_1, ..., x_{t-1}\}$

**Examples of AR Models**

a) AR (Classical) : $x_t = \sum_{i=1}^p a_i x_{t-i} + \epsilon_i$
$a_i$: learnable model parameters
