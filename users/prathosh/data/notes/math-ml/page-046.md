---
title: "Mathematical Foundations of ML class notes — page 46"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 46
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Bayesian Methods for density Estimation
---

Recall, in ML estimate the parameter set ($\theta$) is consider deterministic.

When n is small, ML estimate may not be optimal.

Eg: consider ML estimate for a Ber. RV.
$$ \theta_{ML} = \frac{\text{no of times the trail has yeilded 1}}{n} $$

suppose $D = \{1, 1, 1, 1\}$
$$ \theta_{ML} = 1 $$

The above estimate is not "optimal" if the true value is "around 0.5".

Bayesian Estimation: Incorporate the prior belief / information about the param.
