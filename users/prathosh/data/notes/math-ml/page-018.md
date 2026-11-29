---
title: "Mathematical Foundations of ML class notes — page 18"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 18
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Eg: Assume $p_{\theta}() \sim N( ; h_{\theta}(v), I)$

$h_{\theta}(v)$: hypothesis function / Model.

b) optimization is mostly numerical.

Consider the problem of supervised regression

$X \in \mathbb{R}^d$, $y \in \mathbb{R}$

Data $D = \left\{ (x_i, y_i) \right\}_{i=1}^N \sim \text{iid } p_{xy}$

Estimate $p_{y|x}$

$p_{\theta}(y|x) = N(y; h_{\theta}(x), I)$: Model
___

$h_{\theta}(x): X \rightarrow \mathbb{R}$
