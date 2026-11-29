---
title: "Mathematical Foundations of ML class notes — page 104"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 104
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**RNNs**

parameter sharing across "time"

$x = \{x_1, x_2 ... x_T\}$

$$
\left.
\begin{aligned}
z_t &= W_1 h_{t-1} + W_2 x_t + b_1 \\
h_t &= \sigma(z_t) \\
\hat{y}_t &= W_3 h_t + b_2
\end{aligned}
\right\} \text{single RNN cell}
$$

[Diagram: An RNN cell unrolled over time. At time t, inputs $h_{t-1}$ and $x_t$ are combined to produce $h_t$. This process repeats for time t+1 and continues to time T, where the final output $\hat{y}$ is used to compute the loss $L(\hat{y}, y)$.]

[Diagram: A simplified representation of an unrolled RNN, showing a sequence of inputs $x_1, ..., x_T$ at the bottom, a chain of hidden states passed horizontally, and a sequence of outputs $y_1, y_2, ...$ at the top.]

**Back-propagation in RNNs**

BPTT leads to vanishing gradients in long sequences.
