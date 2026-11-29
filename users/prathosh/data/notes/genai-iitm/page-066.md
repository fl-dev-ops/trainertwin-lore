---
title: "Deep Generative Models (GenAI, IITM) class notes — page 66"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 66
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Inference with a trained VAE**

**i) Data Generation or sampling**

Consider the following sampling procedure.
$$P_\theta(x) = \int_z P_\theta(x,z) dz$$

i) sample a $z_{new} \sim p(z) = [N(0,I)]$

ii) sample a $x_{new} \sim P_\theta(x|z)$, using Decoder of the VAE.

[Diagram: A box labeled "Dec" representing the decoder $P_\theta(x|z)$. Inputs are $z \sim q_\phi(z|x)$ and $z_{new} \sim N(0,I)$. The output is $\hat{x}_\theta(z) = \text{mean of } P_\theta(x|z)$.]

The KL term in ELBO, will ensure that $q_\phi(z|x) = p(z) = N(0,I) \forall x$.

If the VAE is well trained, $q_\phi(z|x) = N(0,I) \forall x$.
$\Rightarrow$ sampling from $N(0,I) \Rightarrow$ sampling from $q_\phi(z|x)$.
