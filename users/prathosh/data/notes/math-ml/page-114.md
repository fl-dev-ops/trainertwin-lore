---
title: "Mathematical Foundations of ML class notes — page 114"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 114
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Transformer Architecture.**

[Figure: A block diagram showing the layers of a Transformer architecture, with data flowing upwards from an input x.]

The diagram shows the following stack of layers, from bottom to top:
- An input `x`
- `Multi head attn.`
- `Residual + norm` (with a residual connection from the input `x` to the input of this layer)
- `Fully Connect. layer`
- `linear + softmax`

A large brace on the right groups the `Multi head attn.`, `Residual + norm`, and `Fully Connect. layer` blocks, labeling this entire group as "Transformer".
