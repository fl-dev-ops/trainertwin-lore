---
title: "Deep Generative Models (GenAI, IITM) class notes — page 149"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 149
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

SSMs for discrete sequences
***

**Boxed:**
$$
x_k = \bar{A}x_{k-1} + \bar{B}u_k
$$
$$
y_k = \bar{C}x_k
$$

The above equations define' a seq-to-seq map from $u_k \rightarrow y_k$ via the state-space $x_k$.

**Training SSMs**
***

Assume the initial state vector to be zero.
$x_{-1} = 0$

with this, unrolling the SSM leads to the following recurrence,

$x_0 = \bar{B}u_0 \quad x_1 = \bar{A}\bar{B}u_0 + \bar{B}u_1$

$x_2 = \bar{A}^2\bar{B}u_0 + \bar{A}\bar{B}u_1 + \bar{B}u_2 \dots$

$y_0 = \bar{C}\bar{B}u_0 \quad , \quad y_1 = \bar{C}\bar{A}\bar{B}u_0 + \bar{C}\bar{B}u_1$

$y_2 = \bar{C}\bar{A}^2\bar{B}u_0 + \bar{C}\bar{A}\bar{B}u_1 + \bar{C}\bar{B}u_2 \dots$

$\Rightarrow y_k = \bar{C}\bar{A}^k\bar{B}u_0 + \bar{C}\bar{A}^{k-1}\bar{B}u_1 + \dots + \bar{C}\bar{A}\bar{B}u_{k-1} + \bar{C}\bar{B}u_k$

suppose $\bar{K} \in \mathbb{R}^L = (\bar{C}\bar{B}, \bar{C}\bar{A}\bar{B}, \dots, \bar{C}\bar{A}^{L-1}\bar{B})$
