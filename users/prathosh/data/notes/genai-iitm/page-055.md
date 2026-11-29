---
title: "Deep Generative Models (GenAI, IITM) class notes — page 55"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 55
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**VAE**

Given $D = \{x_i\}_{i=1}^n \sim \text{iid } P_x$

$P_\theta(x) = \int_z P_\theta(x,z) dz$ : Model.

The following objective is optimized.

$$J_\theta(q) = \mathbb{E}_{q(z|x)} \log P_\theta(x|z) - D_{KL}(q(z|x) || P_\theta(z))$$

$q(z|x)$ & $P_\theta(x|z)$ are represented using prob. NNs.

[Figure: A block diagram showing an Encoder-Decoder architecture. Input x goes to the Encoder block labeled q_phi(z|x), which outputs parameters of q_phi(z|x). A sample z is drawn from this distribution and fed into the Decoder block labeled P_theta(x|z), which outputs parameters of P_theta(x|z).]

Encoder:
$x \rightarrow [q_\phi(z|x)] \rightarrow$ outputs params. of $q_\phi(z|x)$

Sample $z \sim q_\phi(z|x)$

Decoder:
$z \rightarrow [P_\theta(x|z)] \rightarrow$ outputs params of $P_\theta(x|z)$

There is no direct connection b/w the Enc & Dec.

$\phi$ & $\theta$ denotes the weights of Enc & Dec, respectively.

$\phi^*, \theta^* = \underset{\theta, \phi}{\text{argmax}} J_\theta(q_\phi)$

$$
\left.
\begin{aligned}
\phi^{t+1} &\leftarrow \phi^t + \alpha \nabla_\phi J_\theta(q_\phi) \\
\theta^{t+1} &\leftarrow \theta^t + \alpha \nabla_\theta J_\theta(q_\phi)
\end{aligned}
\right\}
\begin{gathered}
\text{Gradient} \\
\text{descent} \\
\text{to learn the} \\
\text{Enc. & Dec.}
\end{gathered}
$$
