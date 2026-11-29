---
title: "Deep Generative Models (GenAI, IITM) class notes — page 12"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 12
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

If $f(u)$ is a convex function, then, there exists a conjugate function $f^*(t)$ defined as follows:

$$f^*(t) = \overset{(\text{max})}{\sup_{u \in \text{dom} f}} \left\{ ut - f(u) \right\}$$
[Figure: a convex curve labeled f(u)]

properties of the conjugate $f^*(t)$:

i) $f^*(t)$ is also convex
ii) $[f^*(t)]^* = f(u) \Rightarrow$
$$f(u) = \sup_{t \in \text{dom} f^*} \left\{ tu - f^*(t) \right\}$$

$$D_f(P_x \| P_\theta) = \int_x P_\theta(x) f\left(\underbrace{\frac{P_x(x)}{P_\theta(x)}}_{u}\right) dx$$

$$= \int_x P_\theta(x) f(u) dx \qquad u = \left(\frac{P_x(x)}{P_\theta(x)}\right)$$

$$f(u) = \sup_t \left\{ tu - f^*(t) \right\}$$

$$D_f( ) = \int_x P_\theta(x) \sup_t \left\{ tu - f^*(t) \right\} dx$$
