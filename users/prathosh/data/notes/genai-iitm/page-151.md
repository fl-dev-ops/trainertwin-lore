---
title: "Deep Generative Models (GenAI, IITM) class notes — page 151"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 151
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Consider $$ \sum_{i=0}^{L-1} (\bar{A}^i z^i) = (I - \bar{A}^L z^L)(I - \bar{A}z)^{-1} $$
$\therefore$ matrix geometric series

with large L, ($L \to \infty$),
$(I - \bar{A}^L z^L) \to I$, & $\therefore$
$$ \hat{K}_L(z) = \sum_{i=0}^{L-1} \bar{C} \bar{A}^i \bar{B} z^i $$
$$ = \bar{C} \left[ \sum_{i=0}^{L-1} (\bar{A}^i \cdot z^i) \right] \bar{B} $$
$$ = \bar{C} \left[ (I - \bar{A}^L z^L)(I - \bar{A}z)^{-1} \right] \bar{B} $$
$$ = \bar{C} (I - \bar{A}z)^{-1} \bar{B} \quad \text{for } L \to \infty $$

**Boxed:**
$$ \therefore \hat{K}_L(z) = \bar{C} (I - \bar{A}z)^{-1} \bar{B} $$

Special cases: (Structured State Space for Seq S4)

i) **Diagonal $\bar{A}$** :
Suppose $\bar{A} = \Lambda = \text{diag}(\lambda_1, \lambda_2, \dots, \lambda_N)$
