---
title: "Deep Generative Models (GenAI, IITM) class notes — page 81"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 81
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consider the denominator in the second term

$$ q(x_t|x_{t-1}) = q(x_t|x_{t-1}, x_0) \quad \text{:: 1st order Markov.} $$
$$ = \frac{q(x_{t-1}|x_t, x_0) \cdot q(x_t|x_0)}{q(x_{t-1}|x_0)} \quad \text{: Baye's rule with 3 RVs.} $$

$q(x_{t-1}|x_t, x_0)$: dist. of $x_{t-1}$, given that the Encoding process has landed at $x_t$ at $t=t$, starting from $x_0$.

plugging the above expression on to the ELBO,
$$ \log \frac{p(x_T) p_\theta(x_0|x_1)}{q(x_1|x_0)} + \log \prod_{t=2}^T \frac{p_\theta(x_{t-1}|x_t)}{q(x_t|x_{t-1})} $$

$$ = \log \frac{p(x_T) p_\theta(x_0|x_1)}{q(x_1|x_0)} + \log \prod_{t=2}^T \left( \frac{p_\theta(x_{t-1}|x_t)}{\frac{q(x_{t-1}|x_t, x_0) \cdot q(x_t|x_0)}{q(x_{t-1}|x_0)}} \right) $$

$$ = \rule{3cm}{0.5pt} \quad \text{"} \quad \rule{3cm}{0.5pt} + \log \prod_{t=2}^T \left( \frac{p_\theta(x_{t-1}|x_t) q(x_{t-1}|x_0)}{q(x_{t-1}|x_t, x_0) \cdot q(x_t|x_0)} \right) $$
