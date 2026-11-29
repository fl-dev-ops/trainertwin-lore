---
title: "Mathematical Foundations of ML class notes — page 6"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 6
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Define Joint probability distribution as
$$ \mathbb{P}_{x_1 x_2}(a, b) = \mathbb{P}[E: \text{intersection of inverse images of } (-\infty, a] \text{ & } (-\infty, b] \text{ under } x_1 \text{ & } x_2, \text{respectively}] $$

The above idea can be extended to d scalar Random variables.

**Define conditional probabilities / distributions**

If $A$ & $B \subset F$,
$$ \mathbb{P}(A|B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)} $$

Suppose $X$ & $Y$ are two RVs defined on $\Omega$,
$$ P_{x|y}(x|y=y) = \frac{P_{xy}}{P_y} $$
