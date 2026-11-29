---
title: "Deep Generative Models (GenAI, IITM) class notes — page 153"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 153
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

In $S_4$, A matrix is initialized to be a special matrix called the Hippo Matrix.

for multi-dimensional data, SSMs are applied dimension-wise. Each dimension of the data is processed seperalety using one SSM.

Training is via the usual Empiral risk minimization using some loss function.

---

**Selective State-space Models (MAMBA)**

In $S_4$, the kernel is fixed :: the model parameters $(A,B,C)$ don't vary with time.

$\Rightarrow$ simple tasks such as selective copying cannot be accomplished with $S_4$.

To solve the above problem, MAMBA makes the parameters time-dependent.

Mathematically,
$$x_{k+1} = A(u_k)x_k + B(u_k)u_k$$
$$y_k = C(u_k)x_k$$
