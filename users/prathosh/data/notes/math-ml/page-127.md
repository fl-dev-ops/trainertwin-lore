---
title: "Mathematical Foundations of ML class notes — page 127"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 127
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Ensemble Methods**

$\bar{h}(x) = \mathbb{E}_{P_D}[h(x)]$

In Ensemble methods, $\mathbb{E}_{P_D}$ is approximated via creating datasets by sampling with replacement.

**Bagging**: Sample with replacement to create an Ensemble.

suppose the dataset D contain N samples
Create B training sets by sampling
so that each new dataset $D_b$ has N samples.

prob. of a sample being picked $1/N$
prob. of $x_i \notin D_b = (1-1/N)^N$

$\underset{N \to \infty}{Lt} (1-1/N)^N = \frac{1}{e} = 0.36$

we train B i/d classifiers
$h_1(x), h_2(x) \dots h_B(x)$
