---
title: "Deep Generative Models (GenAI, IITM) class notes — page 38"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 38
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

GAN Inversion via Latent Regression

[Figure: A block diagram showing a latent variable $z \sim N(0,I)$ being fed into a generator block $g_\theta(z)$ to produce an output $\hat{x} \sim P_\theta(\hat{x})$. This $\hat{x}$ is then fed into an encoder block $E_\phi(\tilde{x})$ to produce $\hat{z}$. The loss $\|z - \hat{z}\|_2^2$ is indicated, and the relation $\hat{z} = E_\phi(\tilde{x})$ is written. A separate diagram shows a discriminator block $D_w$ taking either $x$ or $\tilde{x}$ as input and outputting a value in $[0,1]$.]

$$
L(\theta, w, \phi) = \left[ \mathbb{E}_{x \sim p_x} \log D_w(x) + \mathbb{E}_{\hat{x} \sim p_\theta} \log(1-D_w(\hat{x})) \right]
$$
$$
+ \lambda \mathbb{E}_{\hat{x} \sim p_\theta} \left( \|z - E_\phi(\hat{x})\|_2^2 \right) \quad \lambda: \text{Hyperparam.}
$$

---

**Adversarial Learning for handling Domain Shift**

Suppose we have data from a distribution
$D_s = \{(x_1, y_1), (x_2, y_2) \dots, (x_n, y_n)\} \sim \text{iid } P_s$
$D_s$: Source distribution.

Task: classification, estimate $p_s(y|x)$.

During test time, data comes from a dist. $D_T$ that is different from $D_s$.
$$
D_T \neq D_s.
$$
