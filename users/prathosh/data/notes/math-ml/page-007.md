---
title: "Mathematical Foundations of ML class notes — page 7"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 7
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Marginal distribution**

If x & y are two RVs, marginal of x is defined as
$$P_x = \int_{range(y)} P_{xy} dy$$
$$P_y = \int_{range(x)} P_{xy} dx$$

***

**Example:**

Consider an image of dimensions p x q.

[Diagram: A rectangle with width p and height q. A small square is drawn in the top-left corner.]
can be viewed as a $\mathbb{R}^{pq}$-dim vector.

In general, any datapoint is a d-dim vector

Every datapoint is an element in the range space of a random variable. X

The distribution function indicates/quantifies the likelihood of observing a datapoint under x.
