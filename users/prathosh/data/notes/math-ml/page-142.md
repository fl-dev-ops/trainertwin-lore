---
title: "Mathematical Foundations of ML class notes — page 142"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 142
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

In NCE, in addition to $P_x$, define another density function. $P_n \neq P_x$
$\hookrightarrow$ "noise"

Sample M points
$D' = \{y_1, y_2, ..., y_M\}$ n iid $P_n$

Denote $D_u = \{v_1, v_2, ..., v_{M+N}\}$ as the union of $D \cup D'$.

assign binary class label
$$ c_j = \begin{cases} 1 & \text{if } v_j \in D \\ 0 & \text{if } v_j \in D' \end{cases} $$

Consider the class-conditional densities
$p(u|c=1) = P_\theta \quad P(c=1) = \frac{N}{N+M}$
$p(u|c=0) = P_n. \quad P(c=0) = \frac{M}{N+M}$
