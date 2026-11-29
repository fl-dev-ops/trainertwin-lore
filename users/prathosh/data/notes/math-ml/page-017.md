---
title: "Mathematical Foundations of ML class notes — page 17"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 17
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Joint likelihood of the data

$$l_{\theta}(D) = \prod_{i=1}^{N} P_{\theta}(v_i) \quad \because \text{iid}$$

$$\hat{l}_{\theta}(D) = \sum_{i=1}^{N} \log P_{\theta}(v_i)$$

$$\theta^* = \underset{\theta}{\operatorname{argmax}} \frac{1}{N} \sum_{i=1}^{N} \log P_{\theta}(v_i).$$

***

How to solve the ML Estimation problem in practice?

a) How to Choose $P_{\theta}$ ?

b) How to solve the optimization problem?

a) $P_{\theta}$ is Choosen using a Canonical function approximator.
