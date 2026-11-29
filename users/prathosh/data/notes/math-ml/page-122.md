---
title: "Mathematical Foundations of ML class notes — page 122"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 122
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Decision Trees**

Non-parametric Methods

The core-idea is to split the data space into regions via binary questions on data dimensions.

suppose $D = \{(x_i, y_i)\} \sim iid P_{xy}$
$x \in \mathbb{R}^d \quad y \in \{1, 2, ..., K\}$

At any given node m, which represents a Region $R_m \subset \mathbb{R}^d$, containing $N_m$ samples. the tree-algorithm asks a binary question as follows:

Suppose $x^j$ denote the $j^{th}$ dimension of $x$.
& t be a scalar thershold.

Split: If $x^j \le t$, go left
$x^j > t$, go right

The optimization objective for splitting
At every node, search over every data dim. & threshold $(j, t)$, that minimizes the node "impurity"
