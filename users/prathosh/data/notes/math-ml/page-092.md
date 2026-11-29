---
title: "Mathematical Foundations of ML class notes — page 92"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 92
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Universal Approximation Theorem**

Let $X$ be a compact subset of $\mathbb{R}^n$ & $C(X)$ denote the space of all continuous functions $f: X \rightarrow \mathbb{R}$, $X \in \mathbb{R}^d$.

Let $\sigma: \mathbb{R} \rightarrow \mathbb{R}$, s.t is bounded, continuous & $\lim_{t \to \infty} \sigma(t) = 1$ & $\lim_{t \to -\infty} \sigma(t) = 0$.

Then for any given target fn. $f \in C(X)$ & $\epsilon > 0$, $\exists$ an MLP with a single hidden layer with $N$ neurons s.t
$$h(x) = W_2 \sigma(W_1 x + b)$$
satisfies $\sup_{x \in X} |h(x) - f(x)| < \epsilon$

where $W_2$ & $W_1$ are parameters.
$W_2 \in \mathbb{R}^{1 \times N}$ $W_1 \in \mathbb{R}^{N \times d}$
$x \in \mathbb{R}^{d \times 1}$
