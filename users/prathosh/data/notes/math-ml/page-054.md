---
title: "Mathematical Foundations of ML class notes — page 54"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 54
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

NN estimate for $p(x, y_i) = \frac{k_i}{nV}$

To construct a Baye's classifier

$$p(y_i|x) = \frac{p(x, y_i)}{\sum_y p(x, y_i)}$$

$$= \frac{k_i/nV}{\sum_{j=1}^{M} \frac{k_j}{nV}}$$

$$p(y_i|x) = \frac{k_i}{K}$$

$$h_B(x) = i \quad \text{if} \quad p(y_i|x) > p(y_j|x)$$

$$= i \quad \text{if} \quad \frac{k_i}{K} > \frac{k_j}{K}$$

$$= i \quad \text{if} \quad K_i > K_j$$

k-nearest neighbour classifier.
