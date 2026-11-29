---
title: "Mathematical Foundations of ML class notes — page 134"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 134
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Ada Boost**

Given a data set $D = \{(x_i, y_i)\}_{i=1}^N \sim iid \ P_{xy}$
$$ y_i \in \{-1, 1\} $$

**Adaboost Algo:**

Init: weights to datapoints uniformly
$$ w_i^1 = \frac{1}{N} \quad i=1 \dots N $$

For $m=1$ to $M$: do

i) Train a weak learner $h_m(x)$, "respecting" the current weights on data $w_i^m$.

ii) Estimate the weighted error:
$$ \epsilon_m = \frac{\sum_{i=1}^N w_i^m \mathbb{I}(y_i \neq h_m(x_i))}{\sum_{i=1}^N w_i^m} $$

iii) Estimate the optimal step size:
$$ \alpha_m = \frac{1}{2} \log \left( \frac{1-\epsilon_m}{\epsilon_m} \right) $$
