---
title: "Mathematical Foundations of ML class notes — page 130"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 130
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Eg: Random Forests:

Ensemble of Decision trees

a randomly sampled subset of data dimensions are chosen at each node of every individual tree to reduce "p".

---

**Boosting algorithms**

The Ensemble is built, iteratively in an incremental manner.

Let $h_m(x)$ denote the classifier learned at the $m^{th}$ iteration.
for $m=1$ to $B$
$$H_m(x) = H_{m-1}(x) + \alpha_m h_m(x)$$

where $H_m(x)$ is the incremental Ensemble obtained at the $m^{th}$ iteration.

**Question** : Given $H_{m-1}(x)$, how to train $h_m(x)$ to that loss is reduced?
