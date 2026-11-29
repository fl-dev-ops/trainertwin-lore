---
title: "Deep Generative Models (GenAI, IITM) class notes — page 141"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 141
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
L_{PPO-full}(\theta) = -L_{PPO}(\theta) + \alpha \mathbb{E}\left[(V_\theta(s_t) - R_t)^2\right] - \beta \mathbb{E}\left[H(\pi_\theta)\right]
$$

$(V_\theta(s_t) - R_t)^2$: loss to estimate the value function $V_\theta(s_t)$
$R_t$: Computed true-reward.

$H(\pi_\theta)$: Entropy of the policy $\pi_\theta$.

$$
\theta_{PPO}^* = \underset{\theta}{\operatorname{argmin}} L_{PPO-full}(\theta).
$$

---

**Reward-Modelling**

$$
R: S \times A \rightarrow \mathbb{R}
$$

Takes a state and an action as inputs and associates that pair with a real number, that indicates how "good" the action was.
$$
r(s, a) \rightarrow \mathbb{R}
$$
