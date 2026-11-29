---
title: "Deep Generative Models (GenAI, IITM) class notes — page 150"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 150
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Then, it is easy to see that
$$ y_k = \bar{K} * u \text{, where } * \text{ represents the convolution operation.} $$

$\bar{K}$ is called the SSM Convolutional Kernel/Filter.

In practice, $y_k$ or the convolution is performed in the frequency domain using fast fourier transforms.

---
**Computing the Kernel $\bar{K}$**

In methods such as $S_4$, the Kernel is computed in the frequency domain using the generating function.

Consider the Generating function (z-transform) for $\bar{K} \in \mathbb{R}^L = (\bar{C}\bar{B}, \bar{C}\bar{A}\bar{B}, \dots, \bar{C}\bar{A}^{L-1}\bar{B})$

$$ \hat{\bar{K}}_L(z) = \sum_{i=0}^{L-1} k_i z^i \text{,}$$

here $k_i = \bar{C}\bar{A}^i\bar{B}$ & therefore,

$$ \hat{\bar{K}}_L(z) = \sum_{i=0}^{L-1} \bar{C}\bar{A}^i\bar{B} z^i $$
$$ = \bar{C} \underbrace{\left[ \sum_{i=0}^{L-1} (\bar{A}^i . z^i) \right]}_{\text{consider this expression}} \bar{B} $$
