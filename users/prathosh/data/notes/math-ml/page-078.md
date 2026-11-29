---
title: "Mathematical Foundations of ML class notes — page 78"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 78
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Example:**

$x \in \mathbb{R}^2$, $y \in \{-1, 1\}$
$x_i: \{x_i^1, x_i^2\}$

[Figure: A 2D plot showing two linearly separable clusters of data points. The y-axis is labeled $x^2$ and the x-axis is labeled $x^1$. The cluster in the lower left is labeled $X; y=-1$. The cluster in the upper right is labeled $x: y=1$. A black line labeled $g(x)=w^Tx+b$ separates the two clusters. Two parallel purple lines, $w^Tx+b=1$ and $w^Tx+b=-1$, form a margin around the separating line. The distance between these two margin lines is indicated by an orange double-headed arrow labeled $2\epsilon$.]

**Linear Seperability**: A Dataset D is linearly seperable iff $\exists$ w & b
s.t
$w^T x_i + b > 0 \quad \forall x_i : y_i = 1$
$w^T x_i + b < 0 \quad \forall x_i : y_i = -1$

Linearly seperable data will have infinitely many discriminant functions.

**Question**: Is there an "optimal" discriminant fn among all these?
