---
title: "Deep Generative Models (GenAI, IITM) class notes — page 9"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 9
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Examples of f-divergence :**

a) $f(u) = u \log u$ : KL-divergence
$$D_f(p_x \| p_\theta) = \int_x p_\theta(x) f\left(\frac{p_x(x)}{p_\theta(x)}\right) dx$$
$$= \int_x p_\theta(x) \left[ \frac{p_x(x)}{p_\theta(x)} \cdot \log \frac{p_x(x)}{p_\theta(x)} \right] dx$$
$$= \int_x p_x(x) \log \frac{p_x(x)}{p_\theta(x)} dx = D_{KL}$$

$D_{KL}(p_x \| p_\theta) \neq D_{KL}(p_\theta \| p_x)$
$\hookrightarrow$ forward KL $\qquad \qquad \hookrightarrow$ reverse KL

ii) $f(u) = \frac{1}{2} \left( u \log u - (u+1) \log \left(\frac{u+1}{2}\right) \right)$ : JS-divergence

iii) $f(u) = \frac{1}{2} |u-1|$ : Total variation distance

---

**Algorithm for Df minimization.**
