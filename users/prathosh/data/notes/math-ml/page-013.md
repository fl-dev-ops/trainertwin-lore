---
title: "Mathematical Foundations of ML class notes — page 13"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 13
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Distributional Divergence.**

**Objective** : Given a pair of distribution functions defined on the same sample space. define/quantify "distance" b/w them.

Given an event $A \in \mathbb{F}$,

define $I(A) \triangleq -\log \mathbb{P}(A)$

suppose x is a DRV, then the "surprisal" associated with it is quantified as follows:

$$ \underset{\mathbb{P}_x}{\mathbb{E}} \left[ -\log \mathbb{P}(x_i) \right] $$
**Boxed:** $\underset{\mathbb{P}_x}{\mathbb{E}} f(x) = \sum P_x f(x)$

Entropy
$$ H(\mathbb{P}_x) = \sum_i -P(x_i) \log P(x_i) \quad : \text{avg information in } \mathbb{P}_x $$

suppose $\mathbb{P}_x$ & $\mathbb{Q}_x$ are two distributions. on the same sample space.
