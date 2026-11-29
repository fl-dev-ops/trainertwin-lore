---
title: "Deep Generative Models (GenAI, IITM) class notes — page 57"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 57
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**The solution: Reparameterization Trick**

Recall, $\nabla_\psi \mathbb{E}_{p_\psi(v)} f_\psi(v)$ cannot be computed. $v \sim p_\psi(v)$.

Express the distribution $p_\psi(v)$ in terms of another distribution (another auxiliary RV) which is independent of the parameters $\psi$.

Suppose there exists an auxiliary RV, $\epsilon \sim p_\epsilon$
$p_\epsilon$ is not dependent on $\psi$.

$v = g(\epsilon)$, then,

$\mathbb{E}_{p_\psi(v)} f_\psi(v) = \mathbb{E}_{p_\epsilon} f_\psi(g(\epsilon))$ : Law of the Unconscious Statistician

$\nabla_\psi \mathbb{E}_{p_\psi(v)} f_\psi(v) = \nabla_\psi \mathbb{E}_{p_\epsilon} f_\psi(g(\epsilon))$

$\approx \frac{1}{M} \sum_{j=1}^M \nabla_\psi \left[ f_\psi(g(\epsilon_j)) \right]$
$\epsilon \sim p_\epsilon$
$\epsilon_j \sim p_\epsilon$
