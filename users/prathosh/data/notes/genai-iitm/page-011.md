---
title: "Deep Generative Models (GenAI, IITM) class notes — page 11"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 11
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ I = \int_x h(x). p_x(x) dx \quad \text{where } h(x) \text{ is a function & } p_x(x) \text{ the density fn.} $$

we have samples drawn iid from $p_x$.
$x_1, x_2 \dots, x_n \sim iid \ p_x$

$$ I = \underset{p_x}{\mathbb{E}}[h(x)] $$

**Law of Large Numbers:**

**Boxed:**
$$ \underset{n \to \infty}{Lt} \frac{1}{n} \sum_{i=1}^n h(x_i) \approx \underset{p_x}{\mathbb{E}}[h(x)] $$
$$ x_i \sim iid \ p_x $$
$$ = \int h(x) p_x(x) dx $$

If the f-div. can be expressed in terms of expectations of functions w.r.t $p_x$ & $p_\theta$, then one can compute & optimize them

**Expressing $D_f$ in terms of Expectations over $p_x$ & $p_\theta$**

$$ D_f(p_x \| p_\theta) = \int_x p_\theta(x) f\left(\frac{p_x(x)}{p_\theta(x)}\right) dx $$

**Conjugate function for a convex function:**
