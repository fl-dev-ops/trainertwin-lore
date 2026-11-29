---
title: "Deep Generative Models (GenAI, IITM) class notes — page 31"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 31
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Suppose some mass is moved from $x$ to $\hat{x}$.

$\|x - \hat{x}\|_2$: distance of the movement.

$\pi(x, \hat{x})$: amount of mass that was moved.

$\pi(x, \hat{x}) \cdot \|x - \hat{x}\|$: "work-done" in moving the mass from $x$ to $\hat{x}$.

Avg. work done in a transport plan:
$$
\int_{x, \hat{x}} \pi(x, \hat{x}) \cdot \|x - \hat{x}\| dx d\hat{x}
$$
$$
= \mathbb{E}_{\pi(x, \hat{x})} \|x - \hat{x}\|
$$

Given that multiple transport plans (joint dist.) exist b/w $x$ & $\hat{x}$, which of them correspond to the least amount of work?

Suppose $\gamma(x, \hat{x})$ is a transport plan, b/w $P_x$ & $P_{\hat{x}}$
$$
\int_x \gamma(x, \hat{x}) dx = P_{\hat{x}}
$$
$$
\int_{\hat{x}} \gamma(x, \hat{x}) d\hat{x} = P_x
$$
