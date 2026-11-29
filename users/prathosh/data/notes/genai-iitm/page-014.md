---
title: "Deep Generative Models (GenAI, IITM) class notes — page 14"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 14
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$D_f \ge \sup_{T(x) \in \dot{T}} \int_x P_\theta(x) \left\{ T(x) \frac{P_x(x)}{P_\theta(x)} - f^*(T(x)) \right\} dx$

$\ge \sup_{T(x)} \left[ \int_x P_x(x) \cdot T(x) dx - \int_x P_\theta(x) f^*(T(x)) dx \right]$

**Boxed:** $D_f \ge \sup_{T(x)} \left[ \underset{P_x}{\mathbb{E}} T(x) - \underset{P_\theta}{\mathbb{E}} f^*(T(x)) \right]$
