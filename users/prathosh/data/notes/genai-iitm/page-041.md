---
title: "Deep Generative Models (GenAI, IITM) class notes — page 41"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 41
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Evaluation of Generative Models**

**Question**: How to validate a trained gen. model?

Given $D_{true} = \{x_1, x_2, ..., x_n\}$ ~ i.i.d $p_x$ (real-data, Inp. data)

$D_{gen} = \{\hat{x}_1, \hat{x}_2, ..., \hat{x}_n\}$ ~ i.i.d $p_{\theta^*}$ (generated data)

**Goal**: Compare $D_{true}$ & $D_{gen}$.

A popular metric to compare $D_{true}$ & $D_{gen}$.

**Frechet Inception Distance (FID)**

**FID**: Wasserstein's metric b/w $D_{true}$ & $D_{gen}$

i) Take a pretrained Inception network (Deep CNN) trained on Imagenet (Image data).

ii) pass $D_{true}$ & $D_{gen}$ through the above Inception network.

[Diagram: A block representing the Inception network $I_{\psi}(x)$ with inputs $x \sim p_x$ and $\hat{x} \sim p_{\theta^*}$. An output arrow emerges after a dashed line indicating the $l^{th}$ layer, which is noted as a hyper-parameter.]

Extract the features for $D_{true}$ & $D_{gen}$
