---
title: "Deep Generative Models (GenAI, IITM) class notes — page 56"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 56
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$J_\theta(q_\phi) = \mathbb{E}_{q_\phi(z|x)} \log P_\theta(x|z) - D_{KL}(q_\phi(z|x) || P_\theta(z))$

**To compute the gradients of $J_\theta(q_\phi)$ w.r.t $\phi$**

$\nabla_\phi \mathbb{E}_{q_\phi(z|x)} \log P_\theta(x|z) \quad , \quad z \sim q_\phi(z|x)$

The above term is similar to

$\nabla_\psi \mathbb{E}_{P_\psi(v)} f_\psi(v)$
$P_\psi(v) = q_\phi(z|x)$
$f_\psi(v) = \log P_\theta(x|z)$
$v \leftrightarrow z|x$
$\psi \rightarrow \phi$

$\nabla_\psi \mathbb{E}_{P_\psi(v)} f_\psi(v) = \nabla_\psi \int_v P_\psi(v) f_\psi(v) dv$

$= \int_v \nabla_\psi (P_\psi(v) \cdot f_\psi(v)) dv$

$= \int_v (\nabla_\psi f_\psi(v)) \cdot P_\psi(v) dv + \int_v (\nabla_\psi P_\psi(v)) f_\psi(v) dv$

$= \mathbb{E}_{P_\psi(v)} \nabla_\psi f_\psi(v) +$
is not an expectation & $\therefore$ can't be computed

$\Rightarrow \nabla_\phi \mathbb{E}_{q_\phi(z|x)} \log P_\theta(x|z)$ can't be computed
$z \sim q_\phi(z|x)$.
