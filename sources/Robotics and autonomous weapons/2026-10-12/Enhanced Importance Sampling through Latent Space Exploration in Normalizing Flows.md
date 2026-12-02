---
type: source
kind: paper
title: "Enhanced Importance Sampling through Latent Space Exploration in Normalizing Flows"
author: ["Kruse, Liam A.", "Tzikas, Alexandros E.", "Delecki, Harrison", "Arief, Mansur M.", "Kochenderfer, Mykel J."]
issued: 2025-01-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.03394"
arxiv: "2501.03394"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation","Robot safety and harmful-action evaluation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Enhanced Importance Sampling through Latent Space Exploration in Normalizing Flows

**Provenance.**
- An arXiv preprint: v1 of 6 January 2025, and v2 of 13 May 2025, which is the version read. The arXiv comment says "Accepted at AAAI 2025".
- The published version is in *Proceedings of the AAAI Conference on Artificial Intelligence* 39(17), DOI 10.1609/aaai.v39i17.33978 (`bib`: issued 2025-04-11). It is open at https://ojs.aaai.org/index.php/AAAI/article/download/33978/36133 but was not compared with v2.
- The arXiv listing is CC BY 4.0, but the PDF itself carries "Copyright © 2025, Association for the Advancement of Artificial Intelligence (www.aaai.org). All rights reserved."
- Code is at https://github.com/sisl/LatentImportanceSampling.
- The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF (methods, Table 1, results, discussion, acknowledgements) and checked every quote. Table 1's column layout was cross-checked against the arXiv HTML rendering. The code was not run.

**Who is behind it.** Five authors from Stanford's Department of Aeronautics and Astronautics, including Mykel Kochenderfer, who leads a lab on safety validation of autonomous systems. Funding: "Toyota Research Institute (TRI) provided funds", and "The NASA University Leadership Initiative provided funds", each with a disclaimer that the article reflects only the authors' views. The authors evaluate their own method. No competing-interest statement.

## Facts

- What the method needs: importance sampling is valid "So long as the support of q(x) contains the failure domain" (Importance Sampling section). This is a standard result, not new. The method searches for failures in the latent space of a pre-trained normalizing flow, using ellipsoids fitted around user-supplied "representative" failure points. As of v2 (May 2025). ^f1
- The authors note that the representative failure points can be incomplete: "if the dataset is relatively small or the failure events are extremely rare, then the set X might not adequately cover the entire failure domain" (Cost Function Formulation). The fallback is to specify the set by hand. ^f2
- Test beds: "We use three autonomous system simulators to validate our proposed approach" (Data Simulators). These are a 3-D nonholonomic robot, an 8-D drifting racecar and a 12-D F-16 ground-collision-avoidance model. "We run 100 trials for the robot and racecar datasets and 20 trials for the F-16 dataset" (Results). There is no hardware test. ^f3
- Accuracy is mixed (Table 1, relative error of the failure-probability estimate against Monte Carlo):
  - F-16 (true probability 0.0043): every method underestimates. The latent methods are at −0.615 ± 0.001 and −0.614 ± 0.003; the target-space methods are at −1.000 ± 0.000 and −0.999 ± 0.003, meaning they found almost no failures.
  - Nonholonomic robot: the latent methods overestimate by 0.480 and 0.479, while target-space sequential importance sampling is at 0.058 ± 0.147.
  - The latent methods win clearly on coverage, density, negative log-likelihood and samples to convergence.
  ^f4
- Future work: the methods "will be used to validate real-world, black-box autonomous systems with high-fidelity simulators" (Discussion and Future Work). ^f5

## Views

- **Kruse et al.: sampling in latent space is better.** "Our latent IS methods outperform target IS methods on a range of simulated autonomous systems" (Discussion). Their reasoning is that the flow turns an irregular outcome density into a near-isotropic one that is easier to explore. The evidence is the coverage, density and efficiency metrics in Table 1. On absolute accuracy of the failure probability, the gain holds for the F-16 case, but on the robot case target-space SIS was closer (^f4). ^v1
