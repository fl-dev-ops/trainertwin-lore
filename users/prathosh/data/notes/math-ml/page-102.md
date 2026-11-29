---
title: "Mathematical Foundations of ML class notes — page 102"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 102
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Examples of CNN- End-to-End
---

i) Classification

[Figure: A diagram showing the flow of a classification CNN. An input 3D cube with dimensions p, q, r, labeled "Input Image", goes through a series of Conv and pool layers. The output is flattened into a vector of size K, which is then fed into an MLP to produce K-classes.]
Input Image -> Conv -> pool -> Conv -> pool -> Conv -> ... -> flattening -> MLP -> K-classes

ERM.

Lenet, Alexnet, Resnet, Inceptionnet

ii) Fully convolutional

Semantic - segmentation

[Figure: A diagram showing the flow of a fully convolutional network for segmentation. An input 3D cube with dimensions p, q, r goes through a series of Conv and pool layers, resulting in an output 3D cube with dimensions p, q, K.]
Input cube (p, q, r) -> Conv -> pool -> Conv -> ... -> Output cube (p, q, K)

u-net

[Figure: A schematic of an encoder-decoder architecture. "Enc." is on the left with arrows converging towards the middle, and "Dec." is on the right with arrows diverging from the middle.]
Enc. <-> Dec.
