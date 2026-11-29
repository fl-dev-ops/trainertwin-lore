---
title: "Mathematical Foundations of ML class notes — page 100"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 100
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

ii) parameter-sharing

[Figure: A multi-layer neural network. An input layer X has 9 nodes. The top 4 nodes connect to a neuron in the next layer with weights w1, w2, w3, w4. The next 4 nodes (overlapping) connect to a second neuron with the same weights w1, w2, w3, w4. This pattern repeats. These neurons then connect to subsequent layers with weights θ1, θ2.]

Parameters of every receptive field is kept the same.

---

[Figure: A diagram showing a 2D convolution. A large square of size q x p is convolved with a kernel of size K1 x K1. The expression is written as: q circledast a K1xK1 kernel = an output square of size (q-K1+1) x (P-K1+1). Above the expression is written "Conv. σ( )".]

[Figure: A second diagram showing a 2D convolution. A large square is convolved with a kernel of size K2 x K2. The expression is written as: circledast a K2xK2 kernel = an output square of size (Q-K2+1) x (P-K2+1). Above the expression is written "σ( )".]
