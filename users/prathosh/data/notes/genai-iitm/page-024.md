---
title: "Deep Generative Models (GenAI, IITM) class notes — page 24"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 24
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

The objective is to maximize the log-likelihood of $x$ coming from $p_x$.

$$ w^* = \arg \max_w \left[ \mathbb{E}_{x \sim p_x} \log D_w(x) \right] : \text{maximize the likelihood of } x \sim p_x. $$

Classifier should also maximize the likelihood of $\hat{x}$ not coming from $p_x$ when $\hat{x} \sim p_\theta$.

$\mathbb{E}_{\hat{x} \sim p_\theta} \log(1 - D_w(\hat{x}))$ : likelihood that $\hat{x} \not\sim p_x$.

$$ w^* = \underset{w}{\operatorname{argmax}} \mathbb{E}_{\hat{x} \sim p_\theta} \log \left[ 1 - D_w(\hat{x}) \right] : \text{maximizing the likelihood of } \hat{x} \not\sim p_x $$

The combined objective for the Classifier training:

$$ w^* = \underset{w}{\operatorname{argmax}} \underbrace{\left\{ \mathbb{E}_{x \sim p_x} (\log D_w(x)) + \mathbb{E}_{\hat{x} \sim p_\theta} \log \left[ 1 - D_w(\hat{x}) \right] \right\}}_{J(\theta, w)} $$
