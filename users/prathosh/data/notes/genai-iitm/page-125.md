---
title: "Deep Generative Models (GenAI, IITM) class notes — page 125"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 125
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**A. Training using transformers for AR modeling**

Given a sequence of tokens
$$x = \{x_1, x_2, .., x_T\} \quad, \quad x_t \in V$$

$$p(x_1, x_2, .., x_T) = \prod_{t=1}^T P_\theta(x_t | x_{<t}) \text{ : AR model}$$

$P_\theta(x_t | x_{<t})$ is taken to be the output of the transformer at $t^{th}$ token.

Teacher forcing for training:
Input tokens: $\{x_1, x_2, .., x_{T-1}\}$
Target tokens: $\{x_2, x_3, .., x_T\}$

The transformer is trained to predict $x_t$ from $x_{<t}$ (all tokens prior to $x_t$)

loss function $$L = - \sum_{t=1}^T \log \hat{y}_{t, x_t}$$

where $\hat{y}_{t, x_t} = P_\theta(x_t | x_{<t})$ : output of
