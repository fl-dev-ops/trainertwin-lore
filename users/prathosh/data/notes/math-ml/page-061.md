---
title: "Mathematical Foundations of ML class notes — page 61"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 61
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**objective**: Transform a K-dimensional real vector into K-dim one-hot.

suppose $v \in \mathbb{R}^K$

define a function $softmax(v)$

$$softmax(v)_j = \frac{exp(v_j)}{\sum_j exp(v_j)}$$

$z_j = softmax(v)_j$ ,
then $z = [z_1 z_2 \dots z_K]$

$0 \le z_j \le 1$ , $\sum_j z_j = 1$.

In the context of linear-models,
for K-class classification

$h_\theta(x) = softmax(\theta_{k \times d} x_{d \times 1})$

The range of $h_\theta(x)$ is $[0,1]^K$

**Logistic Classifier / Regressors**
