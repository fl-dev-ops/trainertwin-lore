---
title: "Mathematical Foundations of ML class notes — page 25"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 25
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
R(h) = \underset{P_{xy}}{\mathbb{E}} \left[ L(h(x), y) \right]
$$
$$
= \mathbb{P}(h(x) \neq y)
$$
$$
= \mathbb{P}(h(x)=1, y=0) + \mathbb{P}(h(x)=0, y=1)
$$
$$
= \mathbb{P}(x \in S_1(h), y=0) + \mathbb{P}(x \in S_0(h), y=1)
$$
$$
= \mathbb{P}(y=0) \mathbb{P}_{x|y}(x \in S_1(h) | y=0) + \mathbb{P}(y=1) \mathbb{P}_{x|y}(x \in S_0(h) | y=1)
$$
$$
= \mathbb{P}(y=0) \int_{S_1(h)} P_{x|y=0}(x|y=0) dx + \mathbb{P}(y=1) \int_{S_0(h)} P_{x|y=1} dx
$$

since $S_1(h) \cap S_0(h) = \phi$,

$\forall x \in \mathbb{R}^d$, we only consider one
of the two integrals.
