---
title: "Mathematical Foundations of ML class notes — page 103"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 103
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Recurrent Neural Networks**

Suited for sequential data

Consider a data point to be of following nature

$X = \{x^1, x^2, \dots, x^T\}$ : single data point.
where $x^t \in \mathbb{R}^d$

Eg: natural language
clinical time-series
video

Example tasks on such data:

i) sequence classification
emotion extraction from text.

ii) sequence to sequence regression
machine translation.

In sequential data, every datapoint may be of different length & thus MLP cannot handle them.
