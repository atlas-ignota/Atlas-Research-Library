---
type: source
kind: post
title: "Humans Are Not Chinchillas: Revisiting “How Quick and Big Would A Software Intelligence Explosion Be?”"
author: ["Tillman, James"]
issued: 2026-10-05
publisher: "Forethought"
link: "https://newsletter.forethought.org/p/humans-are-not-chinchillas-revisiting"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory", "Internal power seizure"]
topics: ["Automating AI research and the intelligence explosion","AI trajectory scenarios to 2030"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Humans Are Not Chinchillas: Revisiting “How Quick and Big Would A Software Intelligence Explosion Be?”

**Provenance.** A post on Forethought's newsletter dated 5 October 2026. It is marked "A guest post by James Tillman" and also says "This article was created by Forethought". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full text and footnotes. The two charts (the modified parameter distributions and the resulting probabilities) are images and did not come through as text, so no probabilities are recorded here. The model was not re-run. The post revisits Davidson and Houlden's 2025 Forethought model, which is not in the library.

**Who is behind it.** James Tillman, writing for Forethought, an organization. Tillman thanks Tom Davidson and Will MacAskill for specific arguments in the footnotes. No funding statement. Stance: a critique, from inside Forethought's own programme, of the parameter choices that made the earlier model's takeoff fast. It is a sensitivity analysis, not a new empirical estimate.

## Facts

- **What was changed.** "I alter the distribution of two of these: r and the takeoff ceiling" (Parameter Values & Model Output). The other two of the four central parameters were left as they were. ^f1
- **The returns anchor is a judgement call.** Tillman argues that Epoch's r ≈ 1.4 for computer vision is undependable, because "at least half the papers lean heavily on research outside of image processing". Tillman writes: "I will somewhat arbitrarily choose 1.0 as my central estimate", and "I then smear out this estimate from 0.33 to 3.0" (Adjustment to "r"). ^f2
- **The Chinchilla argument.** Exact Chinchilla scaling applied to the brain implies that "extending the learning period of a human by 1% has 144x greater returns than increasing the brain size by 1%". Tillman calls this evolutionarily implausible (Humans Are Not Chinchillas). Tillman cuts the headroom from rebalancing data and parameters to "on the order of 0 to 2 OOMs", against "the prior estimate of from 1 to 5 OOMs" (same section). ^f3
- **Starting inefficiency.** One AI must replace many specialists; Tillman estimates a "minimum basis set" of 10 to 1,000 people, and therefore expects the first AI that can fully automate AI R&D (ASARA) "to have been trained between 0 and 4 OOMs less efficiently than human training, rather than between 2 and 6 OOMs less efficiently" (Training Multiple Humans Takes More Compute). ^f4

## Views

- **Tillman: big compressions are less likely.** With Tillman's parameters, "≥3 years of total AI progress fitting into 1 year remains somewhat likely, but ... it is less likely that ≥10 years of total AI progress will fit into 1 year" (Introduction). Tillman's all-things-considered view is that ten years in one is "somewhat unlikely", though "I would nevertheless put higher odds on ≥10 years of progress in 1 year than does the model". Tillman describes the uncertainty as high. The result "depends more on the ceiling than on r" (Conclusion). ^v1
- **Tillman: what follows from this.** "The above moves me to think that such an isolated concentration of power is somewhat less likely than I thought before". Tillman also moves towards thinking the "industrial explosion" will carry much of AI's impact (Conclusion), and warns that modelling the quality of intelligence directly, rather than as more copies, "may suggest a sharper and higher takeoff" (Conclusion). ^v2
