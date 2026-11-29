---
title: "Deep Generative Models (GenAI, IITM) class notes — page 3"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 3
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**Generative Models**

Examples : ChatGPT, Gemini, Claud etc
Conditional text generator
-> natural language, code

Dalle, stable diffusion
Conditional Image Generators

Speech generators : text -> wav file / speech

Starting point : Data

Data $D = \{x_1, x_2, ..., x_n\} \sim iid \mathbb{P}_x$ (unknown)

$x_i \in \mathbb{R}^d$, d-dimensionality of the data

eg: $x_i$: Images
[Figure: A cube representing a 3-channel image with dimensions r=400, c=400, and 3.]
d: 480,000

$X$: Random variable with a distribution $\mathbb{P}_x$

suppose $D = \{x_1, x_2, ..., x_n\}_{n=1000}$

$x_i \perp x_j$, $x_i \sim \mathbb{P}_x$
