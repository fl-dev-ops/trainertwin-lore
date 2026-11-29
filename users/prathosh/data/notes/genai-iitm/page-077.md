---
title: "Deep Generative Models (GenAI, IITM) class notes — page 77"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 77
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Define the Model via a decoding distribution

$$ P_{\theta}(x_0, x_1, x_2, \dots, x_T) = p_{\theta}(x_T) \prod_{t=1}^{T} P_{\theta}(x_{t-1}|x_t) $$
[Annotations on the formula: $x_0$ is labeled "data", and $x_1, x_2, \dots, x_T$ are labeled "lat. Var"]

where $P_{\theta}(x_{t-1}|x_t) \triangleq \mathcal{N}(x_{t-1}; \mu_{\theta}(x_t), \Sigma_{\theta}(x_t))$

$P_{\theta}$ defines a latent variable model with multiple latent variables, similar to VAE, where we define $P_{\theta}(x, z)$: joint dist. b/w data & lat. var.

The definition of the model distribution $P_{\theta}()$ in a DDPM, arises because of the Markovian (1st order) assumption in the reverse direction, with Gaussian transitions containing learnable parameters.

$$ P_{\theta}(x_{t-1}|x_t) \triangleq \mathcal{N}(x_{t-1}; \mu_{\theta}(x_t), \Sigma_{\theta}(x_t)) $$
$\mu_{\theta}(x_t)$ & $\Sigma_{\theta}(x_t)$ are learned via ELBO.
