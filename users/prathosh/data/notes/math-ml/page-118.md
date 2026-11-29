---
title: "Mathematical Foundations of ML class notes — page 118"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 118
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

[Diagram: A block diagram showing a multi-task learning architecture. An input x goes through a shared network g_phi to produce a representation z. This representation z is then fed into two separate networks: f_theta(z) for a classification task (ERM) and h_nu(z) for a regression task.]

multi-task learning

***

**Knowledge distillation**

Suppose $x, y \sim \mathbb{P}_{xy}$.

$g_{\phi}()$ is trained on a task.
$\rightarrow$ teacher Network

Let $f_{\theta}()$ be another NN (typically
$\rightarrow$ student network
with lesser parameters than $g_{\phi}$)

**Question**: How to get the performance of the student network to match that of the teacher?
