---
title: "Deep Generative Models (GenAI, IITM) class notes — page 94"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 94
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Training of a DDPM:

Given a data point $x_0$ from the true data dist.
Repeat until convergence: $\alpha_1 \dots \alpha_T$ are fixed $[0, 1]$ $T \approx 1000$
pick a $t \sim$ uniform $[0, T]$
$x_t^m \sim N(x_t; \sqrt{\bar{\alpha}_t} x_0, 1-\bar{\alpha}_t I) : q(x_t|x_0)$
$x_t^m = \bar{\alpha}_t x_0 + \sqrt{(1-\bar{\alpha}_t)} \cdot \epsilon_t$ , $\epsilon_t \sim N(0, I)$
$\theta^{k+1} \leftarrow \theta^k - \beta \nabla_\theta J_\theta(q)$
where $J_\theta(q) = \sum_{m=1}^M || \hat{x}_\theta(x_t^m) - x_0 ||_2^2$
$M \subset \{0, T\}$

[Diagram: A U-net model with parameters $\theta$ takes inputs $x_t, t$, performs a forward pass to output $\hat{x}_\theta(x_t)$, which is used to calculate the loss $\sum_{m=1}^M ||\hat{x}_\theta(x_t^m) - x_0||_2^2$. A backward pass then computes the gradient $\nabla_\theta$ for gradient descent.]

End of training DDPM
