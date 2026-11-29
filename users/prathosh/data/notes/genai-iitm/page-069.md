---
title: "Deep Generative Models (GenAI, IITM) class notes — page 69"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 69
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

VAE can be viewed as an auto-encoder with a regularized latent space.
(Regularized Auto-Encoder)

Typical regularized cost in ML looks like
$\rightarrow$ reg. const
$$ L_{\theta}() + \lambda \cdot \Omega(\theta) $$
Cost fn. $\leftarrow$ $\hookrightarrow$ regularization fn.

In a VAE, viewed as regularized AE, the regularization constant is absent.

VAE can be made to trade-off b/w cost & regularization by adding a regularization constant to ELBO.

$$ \hat{J}_{\theta}(q_{\phi}) = \|x - \hat{x}_{\theta}(z)\|_2^2 + \beta D_{KL}[q_{\phi}(z|x) \| p(z)] $$
$\beta$-VAE, $0 \le \beta \le 1$, $\beta$-hyper parameter

higher $\beta \rightarrow$ lead to posterior collapse, better generation
lower $\beta \rightarrow$ reconstructions are better, generation will suffer $\therefore q_{\phi}(z|x) \neq p(z)$
