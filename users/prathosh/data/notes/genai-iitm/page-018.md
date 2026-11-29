---
title: "Deep Generative Models (GenAI, IITM) class notes — page 18"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 18
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**GAN Architecture**

[Figure: A block diagram showing the GAN architecture with a generator and a discriminator. The generator takes a random vector z as input and produces a fake sample x-hat. The discriminator takes both real samples x and fake samples x-hat as input and outputs a probability.]

generator
$z \sim N(0,I) \rightarrow [G_\theta(z)] \rightarrow \hat{x} \sim p_\theta(\hat{x})$
$\downarrow$
Neural Networks
(MLP, FNN, CNN)

$x \rightarrow [D_\omega(x)] \rightarrow [0,1]$
$\hookrightarrow$ NN (CNN, MLP)
Discriminator / Binary Classifier

$$J_{GAN}(\theta, \omega) = \underset{x \sim p_x}{\mathbb{E}} \log D_\omega(x) + \underset{\hat{x} \sim p_\theta}{\mathbb{E}} \log(1 - D_\omega(\hat{x}))$$

**Implementation of GAN in practiece**

Input: $D = \{x_1, x_2, x_3, \dots, x_n\} \sim \text{iid } p_x$
$x \in \mathbb{R}^d$

$$w^* = \underset{w}{\text{argmax}} \underset{p_x}{\mathbb{E}}(\log D_\omega(x)) + \underset{p_\theta}{\mathbb{E}}(\log 1 - D_\omega(\hat{x}))$$

$$\approx \underset{w}{\text{argmax}} \left[ \frac{1}{B_1} \sum_{i=1}^{B_1} \log D_\omega(x_i) + \frac{1}{B_2} \sum_{j=1}^{B_2} \log(1 - D_\omega(\hat{x}_j)) \right]$$

$x_1, \dots, x_{B_1} \sim p_x$
$\hat{x}_1, \dots, \hat{x}_{B_2} \sim p_\theta$, $\hat{x}_j = g_\theta(z_j)$
