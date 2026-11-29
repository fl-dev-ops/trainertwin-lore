---
title: "Mathematical Foundations of ML class notes — page 94"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 94
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Back-propagation Algorithm.**

[Figure: A diagram of a multi-layer neural network with input $x \in \mathbb{R}^d$ on the left and output $\hat{R}$ on the right. It shows three consecutive layers labeled $l-1^{th}$, $l^{th}$, and $l+1^{th}$. A neuron $k$ in layer $l-1$ is connected to a neuron $j$ in layer $l$ with a weight $w_{jk}^l$.]

**Notations** :
$l$: Current layer
$j$: index of a neuron in the $l^{th}$ layer
$k$: index of a neuron in the $l-1^{th}$ layer
$i$: index of a neuron in the $l+1^{th}$ layer

$w_{jk}^l$: weight connecting neuron k to neuron j
$b_j^l$: bias of neuron j in layer l.

Define
$$z_j^l = \sum_k w_{jk}^l a_k^{l-1} + b_j^l$$
$$a_j^l = \sigma(z_j^l)$$
