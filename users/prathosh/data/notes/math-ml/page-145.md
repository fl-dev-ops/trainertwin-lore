---
title: "Mathematical Foundations of ML class notes — page 145"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 145
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Info-NCE**

Extend the problem of NCE to a multi-class classification problem.

Suppose $x_i$ is a datapoint, define $x_i^+$ & $x_i^-$ as positive & negative counterparts of $x_i$.

$$ L_{InfoNCE} = - \mathbb{E}_{D_x} \left[ \log \frac{\exp g_\theta(x_i^+)}{\sum_{j=1}^k \exp g_\theta(x_j^-) + \exp g_\theta(x_i^+)} \right] $$

where $g_\theta()$: DNN.

[Diagram: An input x goes into a block labeled g_theta(), producing an output g_theta(x) = z. An arrow from the output is labeled Softmax.]

**SimCLR**

Eg: $x$ an image

$x^+$: Augmented versions of $x$. rotation, decolouring etc.

$x^-$: Any other image than $x$ that has different "semantics".
