---
title: "Mathematical Foundations of ML class notes — page 135"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 135
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

iv) update the weights on datapoints
$$ w_i^{m+1} = w_i^m \exp(-\alpha_m y_i h_m(x_i)) $$

v) Find the Ensemble:
$$ H_m(x) = H_{m-1}(x) + \alpha_m h_m(x) $$

End For.

---

**AdaBoost as Grad. Boosting**

$$ H_m(x) = H_{m-1}(x) + \alpha_m h_m(x) $$

$$ \alpha_m, h_m = \underset{\alpha, h}{\text{argmin}} \sum_{i=1}^N L(y_i, H_m(x)) $$

For Adaboost, the loss fn. that is used
$$ L(y, h(x)) = \exp(-y.h(x)) : \text{Exp. loss.} $$

$$ \Rightarrow \sum_{i=1}^N \exp \left[ -y_i \left[ H_{m-1}(x_i) + \alpha h(x_i) \right] \right] $$
