---
title: "Deep Generative Models (GenAI, IITM) class notes — page 15"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 15
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Realization of VDM**

Given Data $D = \{x_1, x_2, \dots, x_n\} \sim \text{iid } P_x$

[Figure: A block diagram showing a generator network. An input $z \sim N(0, I)$ goes into a block labeled $g_\theta(z)$, which produces an output $\hat{x} \sim P_\theta()$. The overall goal is written as $\theta^* = \arg\min_\theta D_f(P_x || P_\theta)$.]

$$ D_f(P_x || P_\theta) \ge \max_{T(x) \in T} \left[ \mathbb{E}_{P_x} T(x) - \mathbb{E}_{P_\theta} f^*(T(x)) \right] $$

$ \theta^* = \arg\min_\theta D_f(\text{ }) $

$ \approx \arg\min_\theta [\text{lower bound on } D_f] $

$ = \arg\min_\theta \left[ \max_{T(x)} \left( \mathbb{E}_{P_x} T(x) - \mathbb{E}_{P_\theta} f^*(T(x)) \right) \right] $

<-- w.r.t the parameters of $g_\theta(z)$
--> w.r.t a class of functions $T(x) \in T$

Represent $T$ via neural networks $T_w(x)$ where $w$ are the parameters of the new. network.

with this, the objective will become:

$$ \theta^*, w^* = \arg\min_\theta \max_w \left[ \mathbb{E}_{P_x} T_w(x) - \mathbb{E}_{P_\theta} f^*(T_w(x)) \right] $$
