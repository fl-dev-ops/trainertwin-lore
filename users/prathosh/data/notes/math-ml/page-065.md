---
title: "Mathematical Foundations of ML class notes — page 65"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 65
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consider $L: h(x) \times \mathcal{Y} \rightarrow \mathbb{R}^{+}$
$$L(\cdot) = ||h(x)-y||_2^2$$
$$x \in \mathbb{R}^d \quad y \in \mathbb{R}$$

$$R(h) = \underset{P_{xy}}{\mathbb{E}} \left[ ||h(x)-y||_2^2 \right]$$

$$h^*(x) = \underset{h}{\operatorname{argmin}} \left[ R(h) \right]$$
$$= \mathbb{E}(y|x)$$
$$= \int_y y P_{y|x}(y|x) dy$$

Define $h_D(x)$ to be a hypothesis "learned" using a dataset D.
$\hookrightarrow$ solve ERM

Let $P_D$ be the distribution according to which we sample a dataset from $P_{xy}$.
