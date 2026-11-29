---
title: "Deep Generative Models (GenAI, IITM) class notes — page 136"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 136
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Proximal policy optimization (PPO)**

Recall, in the RL framework, a LM is viewed as a policy $\pi_\theta$ & policy gradient algorithm is used for alignment.

policy gradient algo:
$$ \theta^{t+1} \leftarrow \theta^t + \alpha \nabla_\theta J(\theta) $$
where, $\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim P_\theta} \left[ \nabla_\theta \log \pi_\theta (a_t|s_t) A^\pi(s_t, a_t) \right]$

Suppose $\hat{g}$ is a sample estimate for the above gradient,
$$ \hat{g} = \frac{1}{T} \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t|s_t) \hat{A}_t $$
where $\hat{A}_t$ is the estimated advantage, $a_t, s_t$ are the actions & states drawn from the roll-out.

The above estimator (for $\hat{g}$) is on-policy, $\Rightarrow$ it requires fresh samples for each update from the current policy.
