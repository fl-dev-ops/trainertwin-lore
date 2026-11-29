---
title: "Deep Generative Models (GenAI, IITM) class notes — page 67"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 67
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\hat{x}_{\theta}(z_{new})$ is the output of Decoder for $z_{new} \sim N(0,I)$

Either i) use $\hat{x}_{\theta}(z_{new})$ as the novel generated datapoint, $\hat{x}_{\theta}(z_{new}) \in \mathbb{R}^d$

ii) $x_{new} \sim N(\hat{x}_{\theta}(z_{new}), I)$ : novel generated data point.

$\therefore p_{\theta}(x|z) = N(\hat{x}_{\theta}(z), I)$.

b) **VAEs for latent posterior Inference or Embedding or Feature Extraction**

Consider the trained Encoder of a VAE.

[Diagram: A block diagram of an Encoder. Input $x_{test}$ goes into a box labeled "Encoder" containing $q_{\phi^*}(z|x)$. The outputs are $\mu_{\phi^*}(x_{test})$ and $\Sigma_{\phi^*}(x_{test})$, which define $z_{test} \in \mathbb{R}^k$. The word "latent" is written below the input arrow.]

The Embedding or the feature vector for $x_{test}$ is given by, a) $z_{test} = \mu_{\phi^*}(x_{test})$
b) $z_{test} \sim N(\mu_{\phi^*}(x_{test}), \Sigma_{\phi^*}(x_{test}))$
