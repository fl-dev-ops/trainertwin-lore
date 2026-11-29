---
title: "Mathematical Foundations of ML class notes — page 66"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 66
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Define an "average" hypothesis as
$$ \bar{h}(x) = \mathbb{E}_{P_D}[h_D(x)] $$

Consider average Risk on all dataset:
$$ R(h) = \mathbb{E}_{P_D}[R(h_D)] $$
$$ = \mathbb{E}_{P_D} \mathbb{E}_{P_{XY}} \left[ ||h_D(x) - y||_2^2 \right] $$
$$ = \mathbb{E}_{P_D} \mathbb{E}_{P_{XY}} \left[ ||h_D(x) - \bar{h}(x) + \bar{h}(x) - y||_2^2 \right] $$
$$ = \mathbb{E}_{P_D} \mathbb{E}_{P_{XY}} \left[ (h_D(x) - \bar{h}(x))^2 \right] + \mathbb{E}_{P_D} \mathbb{E}_{P_{XY}} (\bar{h}(x) - y)^2 $$
$$ + \underbrace{2 \mathbb{E}_{P_D} \mathbb{E}_{P_{XY}} (h_D(x) - \bar{h}(x))(\bar{h}(x) - y)}_{=0} $$
