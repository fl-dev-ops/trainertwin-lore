---
title: "Deep Generative Models (GenAI, IITM) class notes — page 124"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 124
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$PE() \in \mathbb{R}^{T \times dm}$

finally, $x_j = x_j + PE(j) \in \mathbb{R}^{dm.}$
$\forall j \in \{1, 2, ..., T\}$

---

**The final Transformer Architecture**

[Diagram: A block diagram of a Transformer block. Input x goes to "Input Embeddings". The output is added with "PE" (Positional Encoding). This goes to a "Multi head attention block", followed by "Residual + norm". This then goes to a "Fully connected lay.", followed by another "Residual + norm". The output of the attention block is added to its input before the first norm layer, and the output of the fully connected layer is added to its input before the second norm layer. The final output goes to a "linear + softmax" layer to produce y.]
