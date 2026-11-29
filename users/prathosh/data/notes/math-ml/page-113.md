---
title: "Mathematical Foundations of ML class notes — page 113"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 113
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Normalizations are used to regularize z.

i) Batch normalization
ii) layer normalization.

$$
\hat{z} \leftarrow \left(\frac{z - \mu_z}{\sigma_z}\right) \gamma + \beta
$$

$$
\mu_z = \frac{1}{B} \sum z_i
$$
$$
\sigma_z = \text{var}(z_i)
$$

[Diagram showing a sequence starting with a bar labeled x, followed by three stages labeled z1, z2, and z3. Stages z1 and z2 each consist of two bars with an arrow labeled "norm" pointing from the first to the second. Stage z3 consists of a single bar.]
