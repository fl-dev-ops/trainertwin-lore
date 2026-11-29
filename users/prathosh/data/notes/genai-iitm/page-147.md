---
title: "Deep Generative Models (GenAI, IITM) class notes — page 147"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 147
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**State Space Models (SSMs)**

Suppose $u(t)$ & $y(t)$ represent the Input & output sequences, respectively. (uni-dimensional)

SSM is defined as follows:

**Boxed:**
$$
\begin{aligned}
x'(t) &= Ax(t) + Bu(t) \\
y(t) &= Cx(t) + Du(t)
\end{aligned}
$$

$x(t)$ is an N-dimensional hidden space vector.
A, B, C, D are the learnable Model parameters.
$x'(t)$ denotes the time-derivative of $x(t)$.

Typically D matrix is omitted since it be be realized via a learnable skip connection.

The final continuous time SSM is given by:

**Boxed:**
$$
\begin{aligned}
x'(t) &= Ax(t) + Bu(t) \\
y(t) &= Cx(t)
\end{aligned}
$$

where A, B & C are learnable Model parameters.
