---
title: "Deep Generative Models (GenAI, IITM) class notes — page 163"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 163
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Thm:** $L_{FM}(\theta) = L_{CFM}(\theta) + C$
$$ \Rightarrow \nabla_{\theta} L_{FM}(\theta) = \nabla_{\theta} L_{CFM}(\theta) $$
$$ \Rightarrow \theta^* = \underset{\theta}{\text{argmin}} L_{CFM}(\theta) $$
$$ u_t^{\theta^*} = u_t^{tar} $$

**Proof:**
$$ L_{FM}(\theta) = \mathbb{E}_{t \sim U, x \sim p_t} \left\| u_t^{\theta}(x) - u_t^{tar}(x) \right\|^2 $$
$$ \mathbb{E} \left[ \left\| u_t^{\theta}(x) \right\|^2 - 2 [u_t^{\theta}(x)]^T u_t^{tar}(x) + \left\| u_t^{tar}(x) \right\|^2 \right] $$
$$ = \mathbb{E}_{t \sim U, z \sim p_{data}, x \sim p_t(\cdot|z)} \left[ \left\| u_t^{\theta}(x) \right\|^2 \right] - $$
$$ 2 \mathbb{E}_{t \sim U, x \sim p_t} \left[ u_t^{\theta} \cdot u_t^{tar} \right] + C_1 (\text{Ind of } \theta) $$

Consider the cross-term,
$$ \mathbb{E}_{t \sim U, x \sim p_t} \left[ u_t^{\theta} \cdot u_t^{tar} \right] = \int_0^1 \int_{\mathbb{R}^d} p_t(x) (u_t^{\theta})^T u_t^{tar}(x) dx dt $$
