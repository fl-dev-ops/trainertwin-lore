---
title: "Deep Generative Models (GenAI, IITM) class notes — page 129"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 129
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Markov Decision Process (MDP):
$(S, A, P, r, \gamma, \rho)$

S: set of states, $S=\{s_1, s_2, ..., s_m\}$: State Space
A: set of actions, $A=\{a_1, a_2, ..., a_n\}$: Action Space
$P(s_{t+1}|s_t, a_t)$: probability that an action $a_t$, being in $s_t$ at time t, will lead to the state $s_{t+1}$ at time t+1.

$r: S \times A \rightarrow \mathbb{R}$: Reward function $r(s_t, a_t)$,
reward obtained by taking action $a_t$ at state $s_t$.

$\gamma \in (0,1)$: discount factor
$\rho(s_0)$: initial state distribution

policy $\pi_\theta(a_t|s_t)$: distribution over actions given state

The policy is parameterized by $\theta$.

Trajectory: $\tau = (s_0, a_0, s_1, a_1, s_2, a_2, ...)$
when the agent acts based on the policy $\pi_\theta$
