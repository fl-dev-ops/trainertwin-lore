---
title: "Deep Generative Models (GenAI, IITM) class notes — page 103"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 103
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\downarrow$
unconditional score

$\downarrow$
Classifier gradient

predict: unconditional score
[Diagram: A U-net model takes inputs y, x_t, and t to predict an unconditional score, minimizing $|| \epsilon_t - \hat{\epsilon}_\theta ||_2^2$. A separate pre-trained classifier/regressor takes x_t to compute p(y|x_t), and its gradient $\nabla_{x_t} \log p(y|x_t)$ is used to guide the U-net's training.]
The diagram shows a U-net with parameter $\theta$. Inputs are $y$ and $x_t, t$. The U-net first decreases dimension, then increases dimension. The output is related to the loss $|| \epsilon_t - \hat{\epsilon}_\theta ||_2^2$, and is interpreted as $\hat{\epsilon}_\theta (\nabla_x \log p(x_t))$. The gradient for training is shown as $\nabla_\theta || \epsilon_t - \hat{\epsilon}_\theta ||_2^2 + \nabla_{x_t} \log p(y|x_t)$.
Below this, a block diagram shows $x_t$ as input to a pre-trained "Classifier/Regression" block, which outputs $p(y|x_t)$. A feedback arrow from the output is labeled $\nabla_{x_t} \log p(y|x_t)$.

Classifier / Regressor is trained seperately to predict $y$ (class label or Embedding) from $x_t$.

Training the classifier at different noise levels is difficult.

**Classifier - Free Guidance**

$\nabla \log p(x_t|y) = \nabla \log p(x_t) + \nabla \log p(y|x_t)$

$\nabla \log p(y|x_t) = \nabla \log p(x_t|y) - \nabla \log p(x_t)$
$\qquad \qquad \qquad \qquad \qquad \qquad \qquad \hookrightarrow \text{Baye's law}$
