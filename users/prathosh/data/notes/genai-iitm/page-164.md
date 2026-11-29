---
title: "Deep Generative Models (GenAI, IITM) class notes — page 164"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 164
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$= \int_0^1 \int p_t(x) (u_t^\theta)^T \left[ \int u_t^{tar}(x|z) \frac{p_t(x|z) \cdot p_{data}(z)}{p_t(x)} dz \right] dx dt$

$= \int_0^1 \int_x \int_z (u_t^\theta)^T \cdot u_t^{tar}(x|z) \cdot p_t(x|z) \cdot p_{data}(z) \cdot dz \cdot dx \cdot dt$

$= \mathbb{E}_{t \sim U, z \sim p_{data}, x \sim p_t(\cdot|z)} \left[ (u_t^\theta)^T \cdot u_t^{tar}(x|z) \right]$

$L_{FM}(\theta) = \mathbb{E}_{t \sim U, z \sim p_{data}, x \sim p_t(\cdot|z)} \left\| u_t^\theta(x) \right\|^2 -$

$2 \mathbb{E}_{t \sim U, z \sim p_{data}, x \sim p_t(\cdot|z)} \left[ (u_t^\theta)^T \cdot u_t^{tar}(x|z) \right] + C_1$

$+ \left\| u_t^{tar}(x|z) \right\|^2 - \left\| u_t^{tar}(x|z) \right\|^2$

$= L_{CFM}(\theta) + C_2 + C_2 \quad \square$
