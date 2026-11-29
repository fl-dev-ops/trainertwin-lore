---
title: "Deep Generative Models (GenAI, IITM) class notes — page 33"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 33
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Figure: A block diagram showing a generator network $g_\theta(z)$ taking input $z$ and producing output $\hat{x} \sim p_\theta$.]
$$ \theta^* = \underset{\theta}{\operatorname{argmin}} \ W(p_x \| p_\theta) $$

How to minimize $W(p_x \| p_\theta)$?

Kantorovic Rubinstein's duality:
$$ W(p_x \| p_\theta) = \max_{||T_w(x)||_L < 1} \left[ \underset{x \sim p_x}{\mathbb{E}} T_w(x) - \underset{\bar{x} \sim p_\theta}{\mathbb{E}} T_w(\bar{x}) \right] $$

$||T_w(x)||_L < 1$ ; 1-Lipschitz
$$ \Rightarrow \frac{||T_w(x_1) - T_w(x_2)||}{||x_1 - x_2||} \le 1 $$

$$ \theta^*, w^* = \underset{\theta}{\operatorname{argmin}} \max_{||T_w||_L < 1} \left[ \underset{x \sim p_x}{\mathbb{E}} T_w(x) - \underset{\bar{x} \sim p_\theta}{\mathbb{E}} T_w(\bar{x}) \right] $$

The above objective is very similar to GANs.
& $\therefore$ this method of minimizing Wass. metric is called the W-GAN.
