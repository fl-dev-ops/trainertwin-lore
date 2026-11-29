---
title: "Deep Generative Models (GenAI, IITM) class notes — page 156"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 156
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

vector fields define ODEs whose solutions are flows.

**Thm 1:** If $u: \mathbb{R}^d \times [0,1] \rightarrow \mathbb{R}^d$ is differentiable with bounded derivatives.
then ODE has a unique solution $\psi_t$.
$\psi_t$ is a diffeomorphism.

**Solve the ODE numerically:**

Eular Method:
$$X_{t+\alpha} = X_t + \alpha u_t(x_t) \quad t=0, \alpha, 2\alpha...$$
$\alpha$ is step-size.

**Flow Model**

$u_t^\theta: \mathbb{R}^d \times [0,1] \rightarrow \mathbb{R}^d$: model vector field.
$x_0 \sim P_{init}$

define $\frac{d}{dt} x_t = u_t^\theta(x_t)$: Model ODE

Goal: The end point of the above ODE,
$x_1 \sim P_{data} \iff \psi_1^\theta(x_0) \sim P_{data}$
