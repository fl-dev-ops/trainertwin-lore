---
title: "Deep Generative Models (GenAI, IITM) class notes — page 114"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 114
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Represent the Input data sequence as a matrix:
$$ X \in \mathbb{R}^{T \times d} $$

find projections Q, K & V as follows:
$$ Q = \overset{T \times d}{X} \overset{d \times d_q}{W_q} \ , \ K = \overset{T \times d}{X} \overset{d \times d_k}{W_k} \ , \ V = \overset{T \times d}{X} \overset{d \times d_v}{W_v} $$

wher $W_q, W_k$ & $W_v$ are matrices that are learnable. , typically $d_q = d_k = d_v$

$$ Q, K \ \& \ V \in \mathbb{R}^{T \times d_v} $$

Each row of the above matrices correspond to the representation of a single input token.

**Attention :**

Given a query vector $q \in \mathbb{R}^{d_v}$, (a row of Q)

a set of all the key & value vectors
$K_i \in \mathbb{R}^{d_v}$, $V_i \in \mathbb{R}^{d_v}$ (rows of matrices K & V)

**step 1 :** Compute the similarities b/w the given query & all the keys.
