---
title: "Deep Generative Models (GenAI, IITM) class notes — page 35"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 35
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Inversion with GANS**

[Diagram: A block representing the generator $g_θ(z)$ takes an input $z \sim N(0,I)$ and produces an output $\hat{x} \sim p_θ(x)$.]

A trained GAN is a function from $Z \rightarrow X$

Suppose one is interested in inversion of the above function.

i.e, given $x_i \sim p_x$, Goal: find the corresponding $z_i$, i.e,
$z_i: g_{\theta^*}(z_i) = x_i$

Inversion is useful for
i) **Feature Extraction** : Given a dataset, obtain GAN-inverted vectors & use them as features for data.

ii) **Data manipulation | Editing** :
Suppose $x_i \sim p_x$ needs to be edited.
first get, $z_i: x_i = g_{\theta^*}(z_i)$ via inversion
$z_{edit} = f_{edit}(z_i)$, $x_{edit} = g_{\theta^*}(z_{edit})$.
