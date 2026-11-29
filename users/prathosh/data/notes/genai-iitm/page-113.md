---
title: "Deep Generative Models (GenAI, IITM) class notes — page 113"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 113
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\epsilon_i \sim N(0, \sigma^2)$ : Gauss noise.

b) Neural AR Models:
$$P_\theta(x_t | x_{<t}) = \text{Neural Network}(x_{<t})$$
MLP/CNN

c) Recurrent Neural Networks (RNNs):
$$h_t = f_\theta(h_{t-1}, x_{t-1})$$
$$x_t = g_\phi(h_t)$$

where $f_\theta$ & $g_\phi$ are learnable non-linear functions.

parameter sharing across time | sequences.
$h_1 = f_\theta(h_0, x_0) \quad h_2 = f_\theta(h_1, x_1) \quad h_t = f_\theta(h_{t-1}, x_{t-1})$
$x_1 = g_\phi(h_1) \quad x_2 = g_\phi(h_2) \quad x_t = g_\phi(h_t)$

Vanishing gradients: The gradients will have very low magnitude with higher sequence lengths.

**Attention Mechanism:**
Given $x = \{x_1, x_2, \dots, x_T\}, x_i \in \mathbb{R}^d$ (token)

First Compute three set of representations, namely query, key & value, for each of the input token.
