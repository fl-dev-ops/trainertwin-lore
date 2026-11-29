---
title: "Mathematical Foundations of ML class notes — page 68"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 68
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Analysis of Bias & variance.**

Consider the Bias term:

$\mathbb{E}[\bar{h}(x) - h^*(x)]$ : quantifies the effect of a particular choice of hypothesis class.

**variance**:

$\underset{P_D}{\mathbb{E}} \underset{P_{xy}}{\mathbb{E}} \left[ h_D(x) - \bar{h}(x) \right]^2$ : measures the sensitivity of the hypothesis to the choice of dataset.
