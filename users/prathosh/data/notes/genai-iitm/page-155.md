---
title: "Deep Generative Models (GenAI, IITM) class notes — page 155"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 155
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Flow Matching**

**Trajectory**:
$x: [0, 1] \rightarrow \mathbb{R}^d$
time 't'

**vector Field**:
$u: \mathbb{R}^d \times [0, 1] \rightarrow \mathbb{R}^d$
$(x, t) \rightarrow u_t(x)$

$u_t(x) \in \mathbb{R}^d$: velocity in space.

Formalize trajectory & vector field using an ODE.

$$
\frac{d}{dt} x_t = u_t(x_t)
$$

$$
x_0 = x_0 \quad \text{initial condition.}
$$

The solution set to the above family of ODEs can be given via the flow function

**Flow**: $\psi: \mathbb{R}^d \times [0, 1] \rightarrow \mathbb{R}^d$
$(x_0, t) \rightarrow \psi_t(x_0)$
$\psi_0(x_0) = x_0$ & $x_t = \psi_t(x_0)$
