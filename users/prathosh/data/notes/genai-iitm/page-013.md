---
title: "Deep Generative Models (GenAI, IITM) class notes — page 13"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 13
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
= \int_x p_\theta(x) \sup_t \left\{ t \cdot \left[ \frac{p_x(x)}{p_\theta(x)} \right] - f^*(t) \right\} dx
$$

$$
= \sup_{T(x) \in \mathbb{T}} \int_x p_\theta(x) \left\{ T(x) \frac{p_x(x)}{p_\theta(x)} - f^*(T(x)) \right\} dx
$$

$\therefore$ The inner optimization problem involves $x$ & the solution for it is dependent (a fn. of $x$).

$T: \mathcal{X} \to \text{dom } f^*$ (space of functions containing solutions for the inner opt. prob).
$T(x) \in \mathbb{T}$

$$
D_f \ge \sup_{T(x) \in \mathbb{T}} \int_x p_\theta(x) \left\{ T(x) \frac{p_x(x)}{p_\theta(x)} - f^*(T(x)) \right\} dx
$$

The space of functions $\mathbb{T}$, that we are optimizing over **may not** contain the optimal $T^*(x)$, that is the soln. for the inner opti at all $x$.
