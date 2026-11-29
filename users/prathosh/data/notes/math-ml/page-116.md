---
title: "Mathematical Foundations of ML class notes — page 116"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 116
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consider a sequence
$$ x = \{x_1, x_2 \dots x_T\} $$

To incorporate the ordinality of the input sequence, another fixed "temporal variable" needs to be added.

$$ t = \{0, 1, 2, \dots 3\} $$

$$ \hat{x}_i = x_i + t_i $$

scalar t gets ignored & a fixed vector of dim d needs to be consider.

$$ f: t \to \hat{t}, \mathbb{R} \to \mathbb{R}^d $$
↳ positional Embedding

Eg: sinusoidal Embedding

[Figure: A plot showing three sinusoidal waves of increasing frequency over time, representing different dimensions of a sinusoidal embedding.]
