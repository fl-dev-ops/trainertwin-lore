---
title: "Mathematical Foundations of ML class notes — page 9"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 9
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

All problems in Machine learning can be seen as

**Boxed:** Given $D \sim$ unknown $P_x$, Estimate $P_x$ & sample from it or conditionals on $P_x$.

Recall,

Given a dataset
$$D = \{ (x_i, y_i) \}_{i=1}^N \sim \text{iid } P_{xy} \text{ (unknown)}$$
$$x_i \in \mathbb{R}^d, \quad y_i \in \mathbb{R}^K \text{ or } \{1, 2, ..., K\}$$

Typically, X : input/features/data
Y : label/output.

X & Y are random variables defined on a sample space.

**Boxed:**
Fundamental problem of ML :

Given $D \sim$ unknown distribution,
a) Estimate the distribution
b) Sample from the distribution
