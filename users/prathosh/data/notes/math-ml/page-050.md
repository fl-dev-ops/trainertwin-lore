---
title: "Mathematical Foundations of ML class notes — page 50"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 50
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Let P be the probability of a point x "falling" within the region R.

$$ P = \int_R P_x(x) dx $$

---

Suppose we have n datapoints drawn from $P_x$ (iid).

If the event of a datapoint falling within the region R, be modeled as a Ber. RV,

the Max likelihood estimate for the parameter is given by

$$ P = \frac{k}{n} $$

where K is the no of points within the region.

from earlier,

$$ \frac{K}{n} = \int_R P_x(x) dx $$
