---
title: "Deep Generative Models (GenAI, IITM) class notes — page 30"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 30
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Eg:
Suppose $P_x$ & $P_{\hat{x}}$ are two 1-d discrete pmf.

[Figure: Two bar charts showing a "redistribution" from a discrete pmf P_x to another discrete pmf P_x_hat.]

The mass in $p_x$ can be redistributed such that $p_x$ transforms (get converted into) $P_{\hat{x}}$.

A redistribution scheme can be represented as a joint distribution b/w $p_x$ & $P_{\hat{x}}$.

[Figure: A table representing a joint distribution π(x, x_hat), with rows corresponding to x and columns to x_hat. The marginals P_x and P_x_hat are indicated.]
| | $\hat{x}_1$ | $\hat{x}_2$ | $\hat{x}_3$ | ... | $\hat{x}_L$ | $P_{\hat{x}} \rightarrow$ |
|---|---|---|---|---|---|---|
| $x_1$ | 0.1 | 0.2 | 0.6 | | 0.05 | } Joint dist. |
| $x_2$ | | | | | | } b/w $x, \hat{x}$ |
| $\vdots$ | | | | | | } $\pi(x, \hat{x})$ |
| $x_K$ | | | | | | } |
| $\downarrow P_x$ | | | | | | |

Every re-distribution scheme is a joint distribution and is called a "transport-plan".

Quantify the effort involved in a "transport plan".
