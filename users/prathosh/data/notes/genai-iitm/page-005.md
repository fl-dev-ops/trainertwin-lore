---
title: "Deep Generative Models (GenAI, IITM) class notes — page 5"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 5
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Example** :

There is a R.V $z \in \mathbb{R}^k$ and has some arbitrary but known distribution.
$$z \sim N(0, I)$$

suppose $g_\theta(z) : Z \to X$, then
$\hat{x} = g_\theta(z)$ has a different distribution than that of $z$ & the distribution of $\hat{x}$, depends of the function $g_\theta()$.

Suppose $g_\theta(z)$ is a Neural Network.
Denote the density of $\hat{x} = g_\theta(z)$ using $p_\theta(\hat{x})$.

[Figure: A block diagram showing an input z drawn from N(0,I) passing through a block labeled g_theta(z) to produce an output x_hat drawn from p_theta(x_hat).]
$z \sim N(0,I) \rightarrow [g_\theta(z)] \rightarrow \hat{x} \sim p_\theta(\hat{x})$

$$ \theta^* = \underset{\theta}{\operatorname{argmin}} \left\{ D(P_x \| P_\theta) \right\} $$

suppose $D(P_x \| P_\theta)$ denote a divergence measure between $P_x$ & $P_\theta$, $D \ge 0$, $D=0$ iff $P_x = P_\theta$.
