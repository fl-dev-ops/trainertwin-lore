---
title: "Deep Generative Models (GenAI, IITM) class notes — page 138"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 138
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

In the context of the policy gradient, we have,
$$ \nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta} \left[ \nabla_\theta \log \pi_\theta(a_t|s_t) . A_t \right] $$

suppose there exists another policy $\pi_{\theta_{old}}$ from which the trajectories are drawn.
$$ \nabla_\theta J(\theta) = \mathbb{E}_{\pi_\theta} \left[ \nabla_\theta \log \pi_\theta(a_t|s_t) . A_t \right] $$
$$ = \mathbb{E}_{\pi_{\theta_{old}}} \left[ \left(\nabla_\theta \log \pi_\theta(a_t|s_t) . A_t \right) . \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} \right] $$

consider
$$ \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} \nabla_\theta \log \pi_\theta(a_t|s_t) $$
$$ = \nabla_\theta \left[ \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} \right] = \nabla_\theta(r_t) $$

$\Rightarrow$ we can define a surrogate loss function
$$ L(\theta) = \mathbb{E}_{\pi_{\theta_{old}}} [r_t . A_t] \quad \text{where} $$
$$ r_t = \pi_\theta(a_t|s_t) / \pi_{\theta_{old}}(a_t|s_t) $$
