---
title: "Deep Generative Models (GenAI, IITM) class notes — page 152"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 152
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

with this,
$$ (I - \bar{A}z)^{-1} = diag\left(\frac{1}{1-\lambda_1 z}, \frac{1}{1-\lambda_2 z}, \dots\right) $$
$$ \therefore \quad \bar{C}(I-\Lambda z)^{-1} \bar{B} = \sum_i \frac{\bar{C}_i \bar{B}_i}{1-\lambda_i z} $$

**Boxed:**
$$ \therefore \quad \hat{K}_{\Lambda}(z) = \sum_i \frac{\bar{C}_i \bar{B}_i}{1-\lambda_i z} $$

ii) A more general case where
$$ \bar{A} = \Lambda - PQ^* \quad , \text{where P & } Q^* \text{ are rank-1 matrices, that are learnable.} $$
$\bar{A}$ is diagonal plus low rank (DPLR)

Applying Woodbury identity,

**Boxed:**
$$ \hat{K}_{DPLR}(z) = \left[ K_{z, \Lambda}(\bar{C}, \bar{B}) - K_{z, \Lambda}(\bar{C}, P) (1+K_{z, \Lambda}(Q^*, P))^{-1} K_{z, \Lambda}(Q^*, \bar{B}) \right] $$
where $K_{z, \Lambda}(C, B) = \sum_i \frac{C_i B_i}{g(z) - \lambda_i}$ for some fn. of z, g(z).
