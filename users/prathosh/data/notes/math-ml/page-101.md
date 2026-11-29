---
title: "Mathematical Foundations of ML class notes — page 101"
source: handwritten class notes (PDF from Chandan)
document: math-ml
page: 101
pages: 146
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

**CNN**

[Figure: A diagram showing a 3D convolution operation. An input tensor of size q x p x r is convolved with L filters of size k x k x r, resulting in an output tensor of size (floor((q-k)/s)+1) x (floor((p-k)/s)+1) x L.]
$$
\stackrel{r}{\boxed{\phantom{XX}}_{p}^{q}} \quad \circledast \quad \left\{ \begin{matrix} \stackrel{r}{\boxed{\phantom{X}}_{k}^{k}} \\ \vdots \\ \stackrel{r}{\boxed{\phantom{X}}_{k}^{k}} \end{matrix} \right\} L\text{-filters} \quad = \quad \stackrel{L \swarrow}{\boxed{\phantom{XX}}_{\lfloor \frac{P-K}{S} \rfloor+1}^{\lfloor \frac{Q-K}{S} \rfloor+1}}
$$

**Hyper params**:
no of filters in each layer
filter size
stride/padding
no of layers/depth

**pooling operations**

[Figure: A diagram illustrating a 2D pooling operation. An input matrix of size q x p is operated on, resulting in an output matrix of size q/2 x p/2.]
$$
\boxed{\phantom{XXXX}}_{p}^{q} \quad \circledast \begin{bmatrix} 1/4 & 1/4 \\ 1/4 & 1/4 \end{bmatrix} \quad = \quad \boxed{\phantom{XX}}_{p/2}^{q/2}
$$
avg. pooling
max. pooling
