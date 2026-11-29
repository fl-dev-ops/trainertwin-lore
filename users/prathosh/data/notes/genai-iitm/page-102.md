---
title: "Deep Generative Models (GenAI, IITM) class notes — page 102"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 102
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Goal : sample from the conditional distribution $p(x_0|y)$ ?

**Question** : How to modify a DDPM to sample from the cond. dist. $p(x_0|y)$ ?

**Classifier Guidance** :

Recall that DDPMs are score-predictors, predicting the true score of the un-conditional or marginal distribution, $\nabla_{x_t} \log p(x_t)$

From a conditional sampling perspective, the goal is to predict or regress over the conditional score, $\nabla_{x_t} \log p(x_t|y)$

$\nabla_{x_t} \log p(x_t|y) = \nabla_{x_t} \log \left( \frac{p(x_t) \cdot p(y|x_t)}{p(y)} \right)$

$= \nabla_{x_t} \log p(x_t) + \nabla_{x_t} \log p(y|x_t) - \nabla_{x_t} \log p(y)$

---

$\nabla_{x_t} \log p(x_t|y) = \nabla_{x_t} \log p(x_t) + \nabla_{x_t} \log p(y|x_t)$
