---
title: "Deep Generative Models (GenAI, IITM) class notes — page 76"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 76
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$$
x_t = \sqrt{\alpha_t} \cdot x_{t-1} + \sqrt{1-\alpha_t} \cdot \epsilon_t \quad \epsilon_t \sim N(0, I) - (1)
$$

The above defines the Encoding or the Forward process of a DDPM.

Eq (1) : represents a 1st order markov chain.

1st order Markov Chain defines a series of RVs, $x_0, x_1, \dots x_T$ s.t
$$
x_t \perp \!\!\! \perp x_{t-2} \dots x_0 | x_{t-1}
$$

$\Rightarrow$ One can define a series of Conditional distributions on the latest variables as:
$$
q(x_t | x_{t-1}) = N(x_t; \underbrace{\sqrt{\alpha_t} \cdot x_{t-1}}_{\text{mean}}, \underbrace{(1-\alpha_t)I}_{\text{var}})
$$

because,
$$
x_t = \sqrt{\alpha_t} \cdot x_{t-1} + \sqrt{1-\alpha_t} \cdot \epsilon_t \quad \epsilon_t \sim N(0, I)
$$

$q(x_t | x_{t-1})$ : Conditional forward | Encoding distributions.

$q(x_T) \sim N(0, I)$ : stationary distribution of the Markov Chain.
