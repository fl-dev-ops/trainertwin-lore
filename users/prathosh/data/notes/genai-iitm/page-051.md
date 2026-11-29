---
title: "Deep Generative Models (GenAI, IITM) class notes — page 51"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 51
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$p_{\theta^t}(z=j|x) = \frac{N(x; \mu_j^t, \Sigma_j^t) \cdot \alpha_j^t}{\sum_{j=1}^{\tilde{M}} N(x; \mu_j^t, \Sigma_j^t) \alpha_j^t} \quad E$$

$$\theta^{t+1} = \underset{\theta}{\operatorname{argmax}} J_{\theta}(q_{t+1}^*)\quad M$$

The above is solved by differentiating $J_{\theta}(q_{t+1}^*)$ with respect to $\theta(\alpha, \mu, \Sigma)$ & solving for $\theta$.
$$\mu_{t+1}^* = \frac{\sum \gamma x}{\sum \gamma}$$

***

ELBO can be optimized for a Lat. variable model using the EM algorithm, provided $p_{\theta}(z|x)$ can be computed.

suppose for a Lat. var. model $p_{\theta}(z|x)$ can't be estimated, then EM fails.

**question**: How to learn a lat. var. model for cases where $p_{\theta}(z|x)$ is unknown?
