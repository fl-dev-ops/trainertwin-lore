---
title: "Mathematical Foundations of ML class notes — page 91"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 91
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Neural Networks.**
$x \in \mathbb{R}^d \qquad y \in \mathbb{R}$
$h_\theta(x) = \sigma(W_2^T \sigma(W_1^T x))$ : Neural Network.
$\hookrightarrow$ composite function comprising alternating linear & non-linear mappings.

$sgn(W^T x)$ : perceptron

**Multi-layer perceptron (MLP)**
$$
x \in \mathbb{R}^d \qquad y \in \mathbb{R}^k
$$
$$
h_\theta(x) = W_3 \left[ \sigma \left( W_2 \left[ \sigma(W_1 x) \right] \right) \right] : \text{3 layer NN.}
$$
$$
\theta = \left[ W_1, W_2, W_3 \right] \qquad \begin{aligned} W_1 \in \mathbb{R}^{l_1 \times d} \\ W_2 \in \mathbb{R}^{l_2 \times l_1} \\ W_3 \in \mathbb{R}^{k \times l_2} \end{aligned}
$$

$\sigma()$ : element-wise non-linearity
Eg: $\sigma(t) = \frac{1}{1+e^{-t}}$
