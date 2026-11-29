---
title: "Deep Generative Models (GenAI, IITM) class notes — page 91"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 91
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ J_\theta(q) = \underset{q(x_1|x_0)}{\mathbb{E}} - \|x_0 - \mu_\theta(x_1)\|_2^2 + \left[ - \sum_{t=2}^T \underset{q(x_t|x_0)}{\mathbb{E}} \left[ \frac{1}{2\sigma_q^2} \| \mu_\theta(x_t) - \mu_q \|_2^2 \right] \right] $$

$$ \theta^* = \underset{\theta}{\text{argmax}} \ J_\theta(q) $$

Basic idea is to express the unknown $\mu_\theta(x_t)$ using a function approximator (NN).

[Figure: A diagram of a U-net architecture. Input $x_t, t$ goes into a U-net block parameterized by $\theta$, which first decreases dimension then increases dimension. The output is $\mu_\theta(x_t)$. An arrow points from the U-net block down to text "Regressor on $\mu_q$". Another arrow points from the output to the expression $\| \mu_\theta - \mu_q \|^2$.]

One NN which predicts $\mu_\theta(x_t)$ for any $x_t$.
To ensure that NN has an idea of "time", another fixed variable $t$, corresponding to the "time" of $x_t$ is given as input.

$t$ is converted into a vector using sinusoidal positional Embeddings.
