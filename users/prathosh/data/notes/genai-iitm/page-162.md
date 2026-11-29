---
title: "Deep Generative Models (GenAI, IITM) class notes — page 162"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 162
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= -\text{div} \int p_t(x|z) \cdot u_t^{\text{tar}}(x|z) \cdot p_{\text{data}}(z) dz$.

$= -\text{div} \left( p_t(x) \underbrace{\int \frac{p_t(x|z) \cdot u_t^{\text{tar}}(x|z) p'_{\text{data}}(z)}{p_t(x)} dz}_{"u_t^{\text{tar}}"} \right)$

$\partial p_t(x) = -\text{div} \left( p_t(x) u_t^{\text{tar}} \right) \quad \square$.

**Learning the Marginal Vector Field**

$L_{FM}(\theta) = \mathbb{E}_{t \sim U[0,1], x \sim p_t} \left[ || u_t^{\theta}(x) - u_t^{\text{tar}}(x) ||_2^2 \right]$

The above loss can't be optimized for $u_t^{\text{tar}}$ is unknown.

Define a surrogate loss function, CFM as follows:

$L_{CFM}(\theta) = \mathbb{E}_{t \sim U, z \sim p_{\text{data}}, x \sim p(\cdot|z)} \left[ || u_t^{\theta}(x) - u_t^{\text{tar}}(x|z) ||_2^2 \right]$
