---
title: "Deep Generative Models (GenAI, IITM) class notes — page 20"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 20
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**To train the Discriminator: Computing $\nabla_w J_{GAN}$**
$\max_w$

keep $\theta$ constant, $D=\{x_1, x_2, ..., x_n\}$

[Diagram: A flowchart showing the training process for the discriminator. A generator block $g_\theta(z)$ with fixed $\theta$ takes noise inputs $z_1...z_{B_2}$ (where $z \sim N(0,I)$) and produces fake samples $g_\theta(z_1)...g_\theta(z_{B_2}) \sim P_\theta(\hat{x})$. A discriminator block $D_w()$ takes two sets of inputs: real samples $x_1, x_2...x_{B_1}$ and the fake samples $g_\theta(z_1)...g_\theta(z_{B_2})$ (labeled $\hat{x}_1...\hat{x}_{B_2}$). The discriminator outputs two terms corresponding to the loss function: $\frac{1}{B_1} \sum_{i=1}^{B_1} \log D_w(x_i)$ for the real samples and $\frac{1}{B_2} \sum_{j=1}^{B_2} \log(1-D_w(g_\theta(z_j)))$ for the fake samples. The process is labeled "Forward prop.". A backward arrow indicates "Backward prop." where the gradient $\nabla_w J_{GAN}(\theta, w)$ is computed to update the weights $w$ using the rule $w^{t+1} \leftarrow w^t + \alpha_1 \nabla_w J_{GAN}$.]

$B_1 = \{x_1, x_2, ..., x_{B_1}\} \subset D \sim P_x$

Sample $z_1, z_2, ..., z_{B_2} \sim N(0, I)$
pass $z_1 .. z_{B_2}$ through $g_\theta()$ with fixed $\theta$.

$$
J_{GAN}(\theta, w) = \left[ \frac{1}{B_1} \sum_{i=1}^{B_1} \log D_w(x_i) + \frac{1}{B_2} \sum_{j=1}^{B_2} \log(1-D_w(g_\theta(z_j))) \right]
$$

$$
w^{t+1} \leftarrow w^t + \alpha \nabla_w J(\theta, w)
$$
$\hookrightarrow \max$
