---
title: "Mathematical Foundations of ML class notes — page 124"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 124
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

b) GINI Impurity:

measures the probability of incorrectly classifying a randomly chosen element if it were randomly labelled.

prob of choosing a datapoint from class K is $P_k$.

prob. of incorrectly labelling is $(1-P_k)$

$$
\text{Gini}(R_m) = \sum_{k=1}^{K} P_k (1-P_k)
$$

choose the split $(j,t)$ that minimizes the Gini impurity.

---

**Regression Trees.**

If $Y \in \mathbb{R}$ (continuous), discrete class prob. based metrics can't be used.

If a sample is falling in region $R_m$, define the prediction within $R_m$ as
$$
\hat{y}_m = \frac{1}{N_m} \sum_{i \in R_m} y_i.
$$
