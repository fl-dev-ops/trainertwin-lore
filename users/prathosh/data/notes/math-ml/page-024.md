---
title: "Mathematical Foundations of ML class notes — page 24"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 24
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Question**: What $h$, minimizes the true risk for the above scenario?

Ans: Consider a hypothesis fn. as follows.
$$
h_B(x) = \begin{cases} 0 & \text{if } P(y=0|x) > P(y=1|x) \\ 1 & \text{if } P(y=1|x) \ge P(y=0|x) \end{cases}
$$
-> Baye's classifier.

**Claim**: $R(h_B) \le R(h)$
$\forall h \in \mathcal{H}$.

**proof**: Let $S_i(h) = \{x \in \mathbb{R}^d : h(x) = i\}$
$i=0,1$.

$S_0(h) \cap S_1(h) = \phi$
$S_0(h) \cup S_1(h) = \mathbb{R}^d \quad \forall h \in \mathcal{H}$.

Note $R(h) = \mathbb{P}(I_{h(x) \ne y})$
where $I_{h(x) \ne y}$ is
an indicator Bernoullic RV.
