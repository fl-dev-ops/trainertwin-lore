---
title: "Deep Generative Models (GenAI, IITM) class notes — page 157"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 157
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Flow Matching**

$x_0 \sim P_{init} \qquad dx_t = u_t^\theta(x_t) \cdot dt$

Flow Model

**Question**: How to choose $u_t^\theta$ s.t $x_1 \sim P_{data}$? Given samples from $P_{data}$.

**Probability path**:

$(P_t)_{0 \le t \le 1}$ a collection of distributions.
specifying $x_t \sim P_t$.

**Conditional & Marginal probability paths.**

$D = \{z_1, z_2 \dots z_n\} \sim iid \ P_{data}$

define dirac delta (distributions) $\delta_z \ \forall$
$z_i \in \mathbb{R}^d$

Define a conditional probability path as
