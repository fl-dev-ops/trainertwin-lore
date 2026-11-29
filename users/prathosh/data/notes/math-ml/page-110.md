---
title: "Mathematical Foundations of ML class notes — page 110"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 110
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Given a data point
$x = \{x_1, x_2, ..., x_T\}, x_i \in \mathbb{R}^d$ (token)

**Objective**: Learn a projection/representation that encodes the interaction b/w the tokens.

Let X be a matrix, having the data
$$X \in \mathbb{R}^{T \times d}$$

Define linear projections of X using three matrices.
$Q = \overset{T \times d}{X} \overset{d \times d_q}{W_q}$ where $W_q, W_v$ & $W_k$ are learnable.
$K = X \overset{d \times d_k}{W_K}$
$V = X \overset{d \times d_v}{W_v}$

Assume $d_k = d_v = d_k$

**Defining the Attention vector.**
Given a row of $Q$, denoted by $q \in \mathbb{R}^{d_v}$
compute the following to get the "attention".
