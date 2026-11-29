---
title: "Mathematical Foundations of ML class notes — page 125"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 125
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Impurity metric for the Regression Case**

$$I(R_m) = \frac{1}{N_m} \sum_{i \in R_m} (y_i - \hat{y}_m)^2$$

---

i) How to choose candidate thresholds for a split?

For a node m containing $N_m$ samples, extract all the $N_m$ values for the feature $x^j$,

sort the values, remove duplicates,
rank-order them $u_1 < u_2 < u_3 \dots u_p$
$$p \le N_m$$

Define $t_i$ for $i=1 \dots p-1$
$$t_i = \frac{u_i + u_{i+1}}{2}$$

ii) stopping Criteria / pruning.

a) maximum Depth,
Define $D_{max}$ as the maximum possible depth (h parm).
