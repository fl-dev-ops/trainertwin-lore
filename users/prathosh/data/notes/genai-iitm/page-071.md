---
title: "Deep Generative Models (GenAI, IITM) class notes — page 71"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 71
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$\hat{Z}_e(x_i) = \begin{bmatrix} | & | & & | \\ | & | & & | \\ | & | & & | \end{bmatrix}_{K \times P}$ Each row is a vector from the dictionary L

Each column of $\hat{Z}_e(x_i)$ is vector quantized.

***

**Training a VQ-VAE**

$J_\theta(q) = \|x - \hat{x}_\theta(\hat{z}_q)\|_2^2 + \| Z_e^\phi(x_i) - Z_q(x) \|_2^2$

In addition to the Encoder & Decoder parameters, the latent dictionary is also learned.
$z_j^{t+1} \leftarrow z_j^t - \alpha \nabla_{z_j}(J_\theta(q))$

***

**Inference in a VQ-VAE**

a) Embedding Extraction (posterior Inference)

[Diagram: An input $x_{test}$ goes into a block labeled $q_{\phi^*}$ which outputs $\hat{z}_e(x_{test}) \in \mathbb{R}^{k \times p}$]

$\hat{z}_q(test) = \underset{j=1..M}{\operatorname{argmin}} \| \hat{z}_e(x_{test}) - z_j \|_2^2$
