---
title: "Deep Generative Models (GenAI, IITM) class notes — page 26"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 26
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

DC-GAN, upconvolutional or Transpose convolutional layers are used in the gerators.

[Diagram: A block diagram showing a latent vector z being passed through a transpose/upconvolutional layer to generate an image x, which is represented as a 3D tensor.]
$z \in \mathbb{R}^{16}$ -> Transpose | upconv. -> Data is Images $x \in \mathbb{R}^{r \times c \times 3}$

---

**Conditional GANS (c-GANS)**

Data $D = \{(x_1, y_1), (x_2, y_2) \dots, (x_n, y_n)\} \sim \text{iid } P_{xy}$

Eg: x : Images y: class-label (corrs. x) textual Embedding (corrs. x)

**Objective** : Sample from the Conditional distribution $P_{x|y}$ (instead of $P_x$)

**Solution** : Estimate $P_{x|y}$ & make $P_\theta$ approach $P_{x|y}$.

Modify the generator & discriminator to operate on the samples of the Conditional distributions
