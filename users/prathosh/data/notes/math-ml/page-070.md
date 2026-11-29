---
title: "Mathematical Foundations of ML class notes — page 70"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 70
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Pragmatic way of trading B & V
---

Typically, in a small-sample setting the following behavior is observed.

[Figure: A plot of Error vs "model complexity". Two curves are shown: "Error on Dtrain" which decreases with complexity, and "Error on Dval / Dtest" which is U-shaped. The plot is divided into an "underfitting" region (high bias, low variance) and an "overfitting" region (low bias, high variance).]

**Tip**: Always start with a hypothesis that operates in the low bias & high var (overfit) region via overparameterization.
