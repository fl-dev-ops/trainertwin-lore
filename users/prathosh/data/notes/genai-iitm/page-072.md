---
title: "Deep Generative Models (GenAI, IITM) class notes — page 72"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 72
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

b) **sampling in VQ-VAE**

[Diagram: A block labeled $P_\theta$ takes input $\hat{z}_q(x)$ and produces output $\hat{x}_\theta$]

To be to able to sample from the decoder of VQ-VAE, we need to sample from the distribution of $\hat{z}_q()$.

To learn to sample from the dist. of $\hat{z}_q()$, a generative model is fit to samples of $z_q$. Eg: GMM on the samples from the o/p of Encoder corresponding to all I/p datapoints.

Sample from the learned dist. of $z_q$ & use it as the input to the Decoder.

---
End of VAEs
