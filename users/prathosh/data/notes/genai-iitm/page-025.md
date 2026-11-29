---
title: "Deep Generative Models (GenAI, IITM) class notes — page 25"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 25
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

The objective for the generator $g_\theta(z)$ is such that the classifier has to 'fail'.
Invert the optimization for the classifier
$\theta^* = \underset{\theta}{\text{argmin}} J(\theta, \omega)$

$$ \theta^*, w^* = \underset{\theta}{\text{arg min}} \underset{w}{\text{max}} [J(\theta, \omega)] $$
adversarial optimization

---

**Deep-Convolution GAN (DCGAN)**

Typical in a GAN,
$z \in \mathbb{R}^k$, $x \in \mathbb{R}^d$, $k \ll d$.

[Diagram: A schematic of an MLP with layers of increasing size, labeled 16, 32, 64, ..., leading to an output x in R^d]
Multi-layer perceptron (MLP)
$x \in \mathbb{R}^d \rightarrow$ reshape in the form of image
