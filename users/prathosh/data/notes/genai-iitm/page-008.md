---
title: "Deep Generative Models (GenAI, IITM) class notes — page 8"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 8
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Variational Divergence Minimization**

Define divergence metrics between distributions.

**f-Divergence** :

Given two probability distribution functions, with the corresponding density functions denoted by $P_x$ & $P_\theta$, the f-divergence between them is defined as follows:
$$ D_f(P_x || P_\theta) = \int_x P_\theta(x) f\left(\frac{P_x(x)}{P_\theta(x)}\right) dx $$

$f(u) : \mathbb{R}^+ \rightarrow \mathbb{R}$, convex, left-semi continuous
$f(1) = 0$

$x$: space on which the $P_x$ & $P_\theta$ are supported

**properties of f-divergence** :

i) $D_f() \ge 0$ for any choice of $f()$.
ii) $D_f(P_x || P_\theta) = 0$ iff $P_x = P_\theta$.

a function $f(u)$ is convex iff. $\forall u_1, u_2 \in U$ & $0 \le \alpha_1, \alpha_2 \le 1$, $\alpha_1 f(u_1) + \alpha_2 f(u_2) \ge f(\alpha_1 u_1 + \alpha_2 u_2)$
