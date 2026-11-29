---
title: "Deep Generative Models (GenAI, IITM) class notes — page 40"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 40
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$ \phi^*, \psi^* = \underset{\psi, \phi}{\operatorname{argmin}} \; BCE(y, h_\psi(f_s)) $$

$\phi$ has two objectives: a) adversarial objective
b) classification objective.

During Inference, the same classifier $h_\psi(\cdot)$ can be used on both the source & target dist. as long as, the features are used in the input.

Given $\hat{x}_{test} \sim P_T$ ,
$$ f_t^{test} = \phi^*(\hat{x}_{test}) $$
$$ \hat{y}_{test} = h_{\psi^*}(f_t^{test}) $$

since $\phi$ would ensure that $P_{f_s} = P_{f_t}$ ,

$h_\psi$ will function the same way irrespective of the domain.
