---
title: "Mathematical Foundations of ML class notes — page 67"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 67
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$R(h) = \underset{P_D}{\mathbb{E}} \underset{P_{xy}}{\mathbb{E}} \left[ (h_D(x) - \bar{h}(x))^2 \right] + \underset{P_{xy}}{\mathbb{E}} (\bar{h}(x) - y)^2$

Consider
$$ \underset{P_{xy}}{\mathbb{E}} \left[ (\bar{h}(x) - y)^2 \right] = $$
$$ \underset{P_{xy}}{\mathbb{E}} \left[ (\bar{h}(x) - h^*(x) + h^*(x) - y)^2 \right] $$
$$ = \underset{P_{xy}}{\mathbb{E}} \left[ (h^*(x) - y)^2 \right] + \underset{P_{xy}}{\mathbb{E}} \left( \bar{h}(x) - h^*(x) \right)^2 $$
$$ + 2 \underset{P_{xy}}{\mathbb{E}} \underbrace{\left( (\bar{h}(x) - h^*(x)) (h^*(x) - y) \right)}_{=0} $$

Finally,
$$ R(h) = \overbrace{\underset{P_D}{\mathbb{E}} \underset{P_{xy}}{\mathbb{E}} \left[ (h_D(x) - \bar{h}(x))^2 \right]}^{\text{variance of h}} + \overbrace{\underset{P_{xy}}{\mathbb{E}} \left[ (\bar{h}(x) - h^*(x))^2 \right]}^{\text{Bias}} $$
$$ + \underbrace{\underset{P_{xy}}{\mathbb{E}} \left[ (h^*(x) - y)^2 \right]}_{\substack{\text{Irreducible} \\ \text{"noise"}}} $$
