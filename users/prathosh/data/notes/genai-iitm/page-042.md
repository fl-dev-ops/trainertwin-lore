---
title: "Deep Generative Models (GenAI, IITM) class notes — page 42"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 42
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

from an $l^{th}$ layer of $I_{\psi^*}(x)$.
$$
\hat{D}_{true} = \{ z_{true}^1, z_{true}^2, \dots, z_{true}^{\hat{n}} \}
$$
$$
\hat{D}_{gen} = \{ z_{gen}^1, z_{gen}^2, \dots, z_{gen}^{\hat{n}} \}
$$
$z_{true}^i$ = output of the $l^{th}$ layer of $I_{\psi^*}()$
$z_{gen}^i$ = output of the $l^{th}$ layer of $I_{\psi^*}()$

iii) Compute mean & co-var for $\hat{D}_{gen}, \hat{D}_{true}$
$$
\mu_{true} = \frac{1}{n} \sum_{i=1}^{\hat{n}} z_{true}^i
$$
$$
\Sigma_{true} = \frac{1}{n} \sum_{i=1}^{\hat{n}} z_{true}^i (z_{true}^i)^T
$$

Similarly compute, $\mu_{gen}, \Sigma_{gen}$

iv) $\left. \begin{array}{l} z_{true} \sim N(\mu_{true}, \Sigma_{true}) \\ z_{gen} \sim N(\mu_{gen}, \Sigma_{gen}) \end{array} \right\}$ Assumption.

v) FID = $W(N(\mu_{true}, \Sigma_{true}) || N(\mu_{gen}, \Sigma_{gen}))$
$$
= \underbrace{||\mu_{true} - \mu_{gen}||_2^2}_{\text{scalar}} + \underbrace{tr\left(\Sigma_{true} + \Sigma_{gen} - 2(\Sigma_{true}\Sigma_{gen})^{1/2}\right)}_{\text{scale}}
$$
