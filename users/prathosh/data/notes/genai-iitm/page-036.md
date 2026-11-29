---
title: "Deep Generative Models (GenAI, IITM) class notes — page 36"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 36
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Question**: How to modify a GAN such that the inversion is possible?

**Bi-directional GAN**

In a naive GAN, $g_\theta(z): Z \to X$
$D_w(x): X \to [0,1]$

In Bi-GAN, in addition $g_\theta(z)$ & $D_w(x)$, there is another function, called the Encoder or the Invertor
$$ E_\phi: X \to Z $$

[Diagram: A block diagram of a Bi-directional GAN. A generator $g_\theta(z)$ takes input $z \sim N(0,I)$ and outputs $\hat{x} \sim P_\theta(\hat{x})$. An encoder $E_\phi(x)$ takes input $x \sim P_x$ and outputs $\hat{z} \sim P_\phi(\hat{z})$. A discriminator $D_w$ takes pairs $(g_\theta(z), z)$ and $(x, E_\phi(x))$ as input and outputs a value in $[0,1]$.]

In BiGAN, the $D_w()$ is designed to classify b/w the data tuples of the form
$$ \left(x, E_\phi(x)\right) \ \& \ \left(g_\theta(z), z\right), \begin{array}{l} x \sim P_x, E_\phi(x) \sim P_\phi(z) \\ z \sim N(0,I), g_\theta(z) \sim P_\theta \end{array} $$

In a naive GAN, $D_w$ classifies b/w
$x \ \& \ g_\theta(z)$
