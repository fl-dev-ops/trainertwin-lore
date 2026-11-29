---
title: "Mathematical Foundations of ML class notes — page 64"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 64
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Generalization in ML**

Given $D = \{x_i, y_i\}_{i=1}^N \sim \text{iid } \mathbb{P}_{xy}$

$$h^*(x) = \underset{h \in \mathcal{H}}{\text{argmin}} \left[ \underset{\mathbb{P}_{xy}}{\mathbb{E}} L(h(x), y) \right]$$

$$\hat{h}^*(x) = \underset{h}{\text{argmin}} \frac{1}{N} \sum_{i=1}^N L(h(x), y)$$

$D_{train} = \{(x_i, y_i)\}_{i=1}^N \sim \text{iid } \mathbb{P}_{xy}$

$D_{test} = \{(x_i', y_i')\}_{i=1}^{N'} \sim \text{iid } \mathbb{P}_{xy}$

perform ERM on $D_{train}$, to obtain $\hat{h}^*(x)$

Question: How would $\hat{h}^*(x)$ perform on $D_{test}$?
