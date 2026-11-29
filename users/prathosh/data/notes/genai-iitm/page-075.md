---
title: "Deep Generative Models (GenAI, IITM) class notes — page 75"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 75
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Encoding | Forward process:**

$X_0 \rightarrow X_1 \rightarrow X_2 \rightarrow \dots \rightarrow X_T$
data point, latent vectors corresponding to $X_0$.

$dim(X_t) = dim(X_0) = \mathbb{R}^d \quad \forall t$

T : hyperparameter

**Define the Encoding | Forward process in DDPM**

$X_1 = \sqrt{\alpha_1} X_0 + \sqrt{1-\alpha_1} \epsilon_1 \quad, \epsilon_1 \sim N(0, I)$
$X_2 = \sqrt{\alpha_2} X_1 + \sqrt{1-\alpha_2} \cdot \epsilon_2 \quad, \epsilon_2 \sim N(0, I)$
$\vdots$
$X_t = \sqrt{\alpha_t} \cdot X_{t-1} + \sqrt{1-\alpha_t} \cdot \epsilon_t \quad \epsilon_t \sim N(0, I)$

where $\alpha_1 \dots \alpha_T$ are fixed scalars $[0,1]$

[Diagram: A visual representation of the forward process, where a clear image of a house is progressively corrupted by adding noise at each step, eventually becoming pure noise.]

$X_0$
Data $\rightarrow$ add noise $\rightarrow$
$X_1$
noisy data $\rightarrow$ add noise $\rightarrow$
$X_2$
noisy-noisy data . . . $\rightarrow$
$X_T$
"noise only"
