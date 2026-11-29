---
title: "Mathematical Foundations of ML class notes — page 107"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 107
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
\Rightarrow \frac{\partial h_T}{\partial h_t} = \prod_{k=t}^{T-1} \frac{\partial h_{k+1}}{\partial h_k}
$$

In a vanilla RNN, vanishing grad happens since $\frac{\partial h_{k+1}}{\partial h_k} = diag(\sigma'(\cdot)).W$

Solution is to make $\frac{\partial h_{k+1}}{\partial h_k} \approx I$

The state update should be additive.

$$
h_t = \alpha_t \odot h_{t-1} + \beta_t \odot \tilde{h}_t
$$
where $h_{t-1}$ is the previous state
$$
\tilde{h}_t = \sigma\left(W_2 x_t + W_1 h_{t-1}\right)
$$
$\alpha_t$ & $\beta_t$ are "modulators"

**The gradients for the above networks.**

Consider
$$
\frac{\partial h_t}{\partial h_{t-1}} = diag(\alpha_t) + \underbrace{\frac{\partial \alpha_t}{\partial h_{t-1}} diag(h_{t-1}) + \frac{\partial (\beta_t \odot \tilde{h}_t)}{\partial h_{t-1}}}_{\mathcal{E}_t}
$$
