---
title: "Deep Generative Models (GenAI, IITM) class notes — page 144"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 144
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Direct preference Optimization (DPO)**

**Goal** : optimize the policy (LM) using the preferential data without the reward Model.

Recall that the constrained policy optimization objective is given by:

$$
L_{policy} = \mathbb{E}_{\pi_\theta} \left[ r_\phi(x,y) - \beta D_{KL}(\pi_\theta || \pi_{ref}) \right]
$$

$$
\pi^* = \arg\max_{\pi} L_{policy}(\pi)
$$

It can be shown that,

$$
\pi^*(y|x) = \frac{1}{z(x)} \pi_{ref}(y|x) \exp\left(\frac{1}{\beta} r_\phi(x,y)\right)
$$

$$
z(x) = \sum_y \pi_{ref}(y|x) \exp\left(\frac{1}{\beta} r_\phi(x,y)\right)
$$

However, $\pi^*(y|x)$ can't be computed $\because$ $z(x)$ is not tractable.
