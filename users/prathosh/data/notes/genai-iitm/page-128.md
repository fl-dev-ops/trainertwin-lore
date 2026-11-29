---
title: "Deep Generative Models (GenAI, IITM) class notes — page 128"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 128
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Reinforcement Learning for LM alignment**

An AR language model, learns a distribution $P_\theta(x_t|x_{<t})$ over a set of tokens $x_t$.

The Goal of alignment is to ensure that the LM is compatible with a desired pre-defined rule/behavior specified by human annotations or fixed rules.

**An overview of Reinforcement Learning**

[Diagram: A cycle showing an Agent interacting with an Environment. The Agent provides a policy and action, the Environment provides a reward, leading to a new state.]

policy $\pi(a|s)$
State $s_t \subset S$
action $a_t \subset A$
Agent
$t_0, t_1, t_2, ...$
Environment
reward $r(s_t, a_t)$

new state $s'$
$p(s_{t+1}|s_t, a_t) :=$ transition kernel
