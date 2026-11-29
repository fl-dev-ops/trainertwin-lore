---
title: "Mathematical Foundations of ML class notes — page 77"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 77
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Max-Margin classifiers** or Support Vector **Machines**.

Consider a Binary classification problem.
$x \in \mathbb{R}^d$ & $y \in \{-1, 1\}$

**Discriminant functions**:

Recall that, a binary classifier can be represented as,
$$h(x) = \begin{cases} 1 & g(x) > 0 \\ -1 & \text{otherwise.} \end{cases}$$

where $g(x) = \text{function of } x$.
$g(x): \mathbb{R}^d \to \mathbb{R}$.

$g(x)$: discriminant function.

For some specific cases of class-cond. densities, $g(x)$ will be linear.
