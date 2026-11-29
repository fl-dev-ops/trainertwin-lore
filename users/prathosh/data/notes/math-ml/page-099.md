---
title: "Mathematical Foundations of ML class notes — page 99"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 99
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Convolutional Neural Networks**

Regularized MLP suited for "grid-like" topological data.

Eg: Image, 3D volumes

**CNNs**: MLP with two specific "hard" regularizers on the parameter space

i) Local Receptive field
ii) Parameter sharing

$x \in \mathbb{R}^d$

MLP

[Figure: A diagram of a neural network with sparse, local connections between layers, illustrating a local receptive field. An image of a house is drawn to the right.]

Local Receptive field: connect only a subset of data/activations to every neuron in each layer.
