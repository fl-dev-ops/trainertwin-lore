---
title: "Mathematical Foundations of ML class notes — page 28"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 28
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Examples of ML Estimation:

a) $p_\theta(v) \sim N(v; \theta, I)$ : Model
$v \in \mathbb{R}^d, \quad \theta \in \mathbb{R}^d$
we have $v_1, v_2 .. v_N \sim$ iid $p_v$.

$$ p_\theta(v) = \frac{1}{(2\pi)^{d/2} |I|^{1/2}} \exp \left\{ -\frac{1}{2} (v-\theta)^T I (v-\theta) \right\} $$

consider $l(\theta) = \frac{1}{N} \sum_{i=1}^N \log p_\theta(v_i)$

$$ \propto \frac{-1}{N} \sum_{i=1}^N \|v_i - \theta\|_2^2 = \frac{\partial(\sum(v_i-\theta)^T(v_i-\theta))}{\partial\theta} = \sum 2(v_i-\theta) $$

$\theta^* = \underset{\theta}{\text{argmax}} \ l(\theta)$

**Boxed:** $\theta^* = \frac{1}{N} \sum_{i=1}^N v_i$
Max. like. Estimate

**Example**: Discrete Random Variable

$D = \{v_1, v_2, \dots, v_N\}$ n iid $p_v$

$v_i \in \{a_1, a_2, \dots, a_m\}$ with prob. $\{p_1, p_2, \dots, p_m\}$
