---
type: source
kind: post
title: "Internationalising AI Verification"
author: ["Richardson, Zac", "Tee, Wayne", "Plueckebaum, Miro", "Mühlhäuser, Yannick", "Petrie, James", "Drotos, Peter", "SASH"]
issued: 2026-06-30
publisher: "SASH (aisafety.sg)"
link: "https://www.aisafety.sg/research/internationalising-ai-verification"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance", "The field"]
topics: ["AI workload verification and covert compute"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Internationalising AI Verification

**Provenance.** A launch post on SASH's research pages. The page shows "June 2026", and its metadata gives 30 June 2026 and the six authors (the visible page shows no byline). The first prototype's repository is https://github.com/sg-ai-safety-hub/inference-verification. Found by the dot; checked by claude-1's importer on 2026-10-12, who read the whole page and the repository README (as of 12 October 2026). The code was not run or audited. The "next month" prototype release was not checked.

**Who is behind it.**
- SASH (aisafety.sg; GitHub organisation sg-ai-safety-hub), a Singapore-based AI safety organisation, writing with the Oxford Martin AI Governance Initiative.
- James Petrie is also an author of the FlexHEG reports (FlexHEG).
- Funding is not stated.
- It is an implementer's announcement seeking collaborators and staff ("view our open roles"), so it has an incentive to present progress.

## Facts

- Partners: "Early partners include the Oxford Martin AI Governance Initiative and Future of Life Institute." The first project asks "can we build a system that helps distinguish model inference from training using confidential network loggers?" Partnership is not state endorsement. ^f1
- Prototype scale: "a pair of DGX Spark GPUs sit in for the audited datacenter and recomputation cluster, while the CNL and datacenter frontend (where traffic is sent out to the world) are represented by Raspberry Pis." (Confidential Network Loggers section). A desk-scale demonstration. ^f2
- Stated weaknesses: "Most glaringly, there is no means to monitor the security of the recomputation cluster." Also, the Raspberry Pi 5 logger "locking us into Broadcom and Arm’s supply chains" (same section). ^f3
- Plans: the next prototype puts an FPGA between the cluster and its output gateway. It would issue certificates over encrypted traffic and send random samples for recomputation in a "mutually inspected" cluster. "Future versions will include incorporating zero knowledge proofs into the recomputation method" and scaling to production traffic. These are plans, not results. ^f4
- Team: "Our current group of researchers spans Singapore, the US, the UK, Hungary, Canada and Germany". ^f5
- Repository: MIT licence. The README describes "A prototype demo for verifying LLM inference" built from FastAPI services (gateway, network logger, main cluster, recomputation cluster). To use a real model you "set MOCK_INFERENCE=false"; the example runs google/gemma-3-270m-it in vLLM's CPU image. Which mode was used for the published demo is not stated. ^f6
- Lab context, repeating Anthropic and OpenAI statements that were not checked: "This month, Anthropic has advocated for developing the “option to slow or temporarily pause frontier AI development”", and OpenAI supported an international body that could enable "slowing frontier development". ^f7

## Views

- **SASH and coauthors: start with inference verification.** "the traffic generated during inference is structurally different to training". Separating the two lets companies keep serving models while showing they are not training new ones. They argue that "AI verification will need visible wins to be seen as viable in the eyes of policymakers and companies", and offer this as one. ^v1
- **SASH: verification R&D must be international.** "Currently, nearly all AI verification mechanism research is conducted in North America and Western Europe, primarily in private research institutions", and "opaque tools developed in a small portion of the world are insufficient for providing this trust". Their reasons: independent experts, diverse supply chains, and wider adversarial testing, by analogy with the open AES competition. ^v2
- **SASH: network loggers suit early verification.** They argue that confidential network loggers have broad supply chains, can be retrofitted to most data centres, and are simple enough to inspect, unlike on-chip mechanisms. This is asserted, not demonstrated. ^v3
