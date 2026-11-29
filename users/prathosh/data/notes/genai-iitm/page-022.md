---
title: "Deep Generative Models (GenAI, IITM) class notes — page 22"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 22
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Interpretation of a GAN as Classifier-Guided Generative Sampler**

$D = \{x_1, x_2, ..., x_n\} \sim iid \ P_x$

[Diagram: A generator block $g_\theta(z)$ takes input $z \sim N(0,I)$ and outputs $\hat{x} \sim p_\theta(\hat{x})$. A separate discriminator block $D_w(x)$ takes either $x$ or $\hat{x}$ as input and outputs 1 or 0.]

**Goal**: $p_\theta(\hat{x})$ to be close to $p_x(x)$.

Suppose there is a binary classifier
$$ D_w(x) = \begin{cases} 1 & \text{if } x \sim P_x \\ 0 & \text{if } x \sim P_\theta \end{cases} $$

$D_w(x)$ is a binary classifier between the samples of $P_x$ & $P_\theta$.

**question**: Can $D_w(x)$ be used for making $P_\theta$ & $P_x$ closer?

**Answer**: Tweak $\theta$ (parameters of $g_\theta$) till the classifier 'fails' to distinguish b/w the samples of $P_x$ & $P_\theta$.
