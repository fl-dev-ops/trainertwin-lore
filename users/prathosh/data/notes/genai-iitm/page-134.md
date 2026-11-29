---
title: "Deep Generative Models (GenAI, IITM) class notes — page 134"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 134
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

∴ $R_t - V^{\pi}(s_t)$ is a single sample estimator of $A^{\pi}(s_t, a_t)$

$$
\therefore \nabla_{\theta} J(\theta) = \mathbb{E}_{\tau \sim p_{\theta}} \left[ \sum_{t=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) [R_t - b(s_t)] \right]
$$
$$
= \mathbb{E}_{\tau \sim p_{\theta}} \left[ \sum_{t=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) [R_t - V^{\pi}(s_t)] \right]
$$

**Boxed:**
$$
\nabla_{\theta} J(\theta) \approx \mathbb{E}_{\tau \sim p_{\theta}} \left[ \sum_{t=0}^{\infty} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) A^{\pi_{\theta}}(s_t, a_t) \right]
$$

***

**Expressing an AR-LM as an RL-policy**

In an AR-LM, we predict a token $x_t$ given the historical tokens.
$$
P_{\theta}(x_t | x_{<t})
$$

In the context of RL, the LM itself is taken as a policy, $\pi_{\theta}(a_t | s_t)$
