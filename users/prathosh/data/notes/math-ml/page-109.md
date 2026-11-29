---
title: "Mathematical Foundations of ML class notes — page 109"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 109
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Attention Mechanism & Transformers**

$X \xrightarrow{\phi} Z$
Representations | Embeddings.

$$h(x) = \underbrace{o(W_2 \sigma(W_1 x))}_{\phi(x)}$$

**Attention** :

[Diagram: An encoder-decoder RNN architecture with attention. The encoder on the left takes inputs $x_1, x_2, ..., x_T$ and produces hidden states $h_1, h_2, ..., h_T$. The decoder on the right produces outputs $y_1, y_2, ..., y_{T'}$. Attention weights $\alpha_1, \alpha_2$ are shown connecting the decoder to the encoder hidden states, which are then combined.]

$$y_t = \mathcal{F} \left( y_{t-1}, \sum_{t=1}^{\tau} \alpha_t h_t \right)$$
