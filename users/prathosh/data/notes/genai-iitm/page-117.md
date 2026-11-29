---
title: "Deep Generative Models (GenAI, IITM) class notes — page 117"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 117
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Transformers for Auto-Regressive Modeling**

In Auto-Regressive Models,

**Boxed:** $$p_\theta(x) = p_\theta(x_1, x_2, x_3, \dots, x_T) = \prod_{t=1}^T p_\theta(x_t | x_{<t})$$

where $x_{<t} = \{x_1, \dots, x_{t-1}\}$

$x_i \in V$ (vocabulary)

In a transformer-based architecture $p_\theta(x_t | x_{<t})$ is modeled using the attention mechanism.

---

**Transformers to model $p_\theta(x_t | x_{<t})$**

Given a data matrix, denoted by $X$

$$
X = \begin{bmatrix}
- & - & x_1 & - & - \\
- & - & x_2 & - & - \\
& & \vdots & & \\
& & x_T & &
\end{bmatrix}_{T \times d_m}
\quad x_i \in V
$$

$d_m$: model dimension (512, 754)
