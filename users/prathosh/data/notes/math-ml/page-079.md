---
title: "Mathematical Foundations of ML class notes — page 79"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 79
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Optimality via maximizing the margin**

Consider lin. seperable data.

Since it is lin. seperable, $\exists \epsilon > 0$ s.t
$W^T x_i + b \ge \epsilon \quad \forall x_i : y_i = 1$
$W^T x_i + b \le -\epsilon \quad \forall x_i : y_i = -1$

Now, W & b can be rescaled, such that
$\hat{W}^T x_i + \hat{b} \ge 1 \quad \forall x_i : y_i = 1$
$\hat{W}^T x_i + \hat{b} \le -1 \quad \forall x_i : y_i = -1$

The above can be combined as
$$ y_i(W^T x_i + b) \ge 1 \quad \forall i. $$

For lin. sep. case, $\exists$ W & b s.t
$$ y_i(W^T x_i + b) \ge 1 \quad \forall i $$

also, there exists no data point b/w the hyperplanes, $W^T x + b = 1$ & $W^T x + b = -1$ (margins)
