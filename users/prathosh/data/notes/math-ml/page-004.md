---
title: "Mathematical Foundations of ML class notes — page 4"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 4
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Probability measure is one such measure.

$\mathbb{P} : \mathbb{F} \to [0,1]$

properties of $\mathbb{P}$
if $A, B \in \mathbb{F}$.
i) $\mathbb{P}(A) \ge 0 \quad \forall A \in \mathbb{F}$.
ii) $\mathbb{P}(\Omega) = 1, \mathbb{P}(\phi) = 0$
iii) $A, B$ s.t $A \cap B = \phi, \mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$

$(\Omega, \mathbb{F}, \mathbb{P})$ : Prob. Triplet.

---

Define a function $X$ (random variable) from $\Omega$ to $\mathbb{R}$.

$$ X: \Omega \to \mathbb{R} $$

$\Omega \to \mathbb{R}$
$\mathbb{F} \to$ B-sigma algebra, $(-\infty, x]$
$\mathbb{P} \to \mathbb{P}_x$ : distribution function

$$ P_x(x) \triangleq \mathbb{P} \left[ A : X^{-1}(-\infty, x] \right] $$

$(\Omega, \mathbb{F}, \mathbb{P}) \xrightarrow{\text{R.v. } X} (\mathbb{R}, B, \mathbb{P}_x)$ : work with this.
