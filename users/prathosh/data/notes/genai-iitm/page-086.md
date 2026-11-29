---
title: "Deep Generative Models (GenAI, IITM) class notes — page 86"
source: handwritten class notes (PDF from Chandan)
document: genai-iitm
page: 86
pages: 166
author: Prathosh A P
speakers:
  speaker_1: 'Prathosh A P'
transcribed_by: google/gemini-2.5-pro
---

$q(x_t|x_0)$ can be obtained using recursion as below:

We have,
$$ x_t = \sqrt{\alpha_t} \cdot x_{t-1} + \sqrt{1-\alpha_t} \cdot \epsilon_{t-1} \quad , \quad \epsilon_{t-1} \sim \mathcal{N}(0, I) $$
$$ = \sqrt{\alpha_t} \cdot \left( \sqrt{\alpha_{t-1}} \cdot x_{t-2} + \sqrt{1-\alpha_{t-1}} \cdot \epsilon_{t-2} \right) + \sqrt{1-\alpha_t} \cdot \epsilon_{t-1} $$
$$ \epsilon_{t-2} \sim \mathcal{N}(0, I) $$
$$ = \sqrt{\alpha_t \cdot \alpha_{t-1}} x_{t-2} + \underbrace{\sqrt{\alpha_t - \alpha_t \alpha_{t-1}} \cdot \epsilon_{t-2} + \sqrt{1-\alpha_t} \cdot \epsilon_{t-1}}_{T_2} $$

consider $T_2 = \sqrt{\alpha_t - \alpha_t \alpha_{t-1}} \cdot \epsilon_{t-2} + \sqrt{1-\alpha_t} \cdot \epsilon_{t-1}$
$$ = a \cdot \epsilon_1 + b \epsilon_2, \quad \epsilon_1, \epsilon_2 \sim \text{iid } \mathcal{N}(0, I) $$

$T_2$ is a linear combination of two normal RVs & $\therefore$ it'll lead to another Gauss. RV.
$$ T_2 = \epsilon^* \sim \mathcal{N}(0, (1-\alpha_t \alpha_{t-1}) I) $$
$$ x_t = \sqrt{\alpha_t \cdot \alpha_{t-1}} x_{t-2} + \left(\sqrt{1-\alpha_t \alpha_{t-1}}\right) \dot{\epsilon}_{t-2} $$
continuing the recursion till $x_0$, $\dot{\epsilon}_{t-2} \sim \mathcal{N}(0, I)$
