---
title: "Deep Generative Models (GenAI, IITM) class notes — page 39"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 39
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Classifiers (regressors trained on $D_s$ would fail on $D_T$.

**Unsupervised Domain Adaptation (UDA):**

Given $D_s = \{(x_i, y_i)\}_{i=1}^n \sim \text{iid } P_s$

$D_T = \{\hat{x}_j\}_{j=1}^m \sim \text{iid } P_T$

$P_s \neq P_T$ (Domain Shift)

objective: Given $D_s$ & $D_T$, learn features / classifier such that it performs well on both $P_s$ & $P_T$.

**Domain Adversarial Networks**

$\phi: X \rightarrow F$, $\phi(x) = f_s$
$\phi(\hat{x}) = f_t$

[Diagram showing the architecture of a Domain Adversarial Network. An input x or x-hat is passed through a feature extractor phi(x) to produce features f_s or f_t. These features are then passed to two heads: a classifier h_v(.) that predicts y_s from f_s, and a domain discriminator D_w(.) that tries to distinguish f_s from f_t.]

GAN that would match $P_{f_s} = P_{f_t}$

$\rightarrow$ Classifier for the source distribution.

$f_s \sim P_{f_s}$
$f_t \sim P_{f_t}$
$$ \phi^*, w^* = \arg \min_{\phi} \max_{w} \mathbb{E}_{P_{f_s}} \log D_w(f_s) + \mathbb{E}_{P_{f_t}} \log(1-D_w(f_t)) $$
