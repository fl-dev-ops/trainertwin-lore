---
title: "Deep Generative Models (GenAI, IITM) class notes — page 142"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 142
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

Suppose there were training data which had $\{(s,a), \text{reward}\}$ tuples then reward model can be trained using supervised learning framework.
$r_\phi$ is parameterized using a NN & learned via ERM.

However, obtaining such data is not easy.

$\therefore$ Alternative data formats (approaches are sought for reward model training.

Data : preferential data :
$x$ : input | state | prompt
$y_w$ : preferred output/response
$y_l$ : non-preferred output/response

$(x, y_w, y_l)$ : preferential data

question : Given preferential data, how would one build a reward model?
