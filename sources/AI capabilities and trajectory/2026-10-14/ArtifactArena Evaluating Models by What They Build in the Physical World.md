---
type: "source"
kind: "paper"
title: "ArtifactArena: Evaluating Models by What They Build in the Physical World"
author: ["Tiwary*, Kushagra","Mayo*, David","Behari, Nikhil","Sun, Xiangzhou","Alabdulkareem, Abdulrahman","Galatzer-Levy, Isaac","Katz, Boris","Cheung, Brian"]
issued: "2026-10-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.06511v1"
arxiv: "2610.06511"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

**Prompt-content provenance.** The source contains text aimed at AI readers or model prompts. That text was treated as source data; its directives are omitted from this note.

# ArtifactArena: Evaluating Models by What They Build in the Physical World

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinned v1 design§2.3,§2.4,results§3.1,limitations§3.5 and§6.8 inspected;code/raw matches not audited.

**Provenance.** Developer benchmark preprint v1; methods/results/limitations checked. Contains model prompts, omitted here.

**Who is behind it.** MIT/UCSF/NYU collaborators assess their own arena; benchmark-development incentives apply.

## Facts
- Robots are evaluated "inside MuJoCo"; authors explicitly distinguish this from working physical hardware (§3.5; 2026-10-05v1; original benchmark). ^f1
- Each harness gets "10 API calls", repeated three times; verifier-guided refinement achieves best Elo for 15 of 21 models (§§2.3, 3.1; same edition/date; original evaluation). ^f2

## Views
- Authors propose competitive artifacts as extensible capability tests; transfer to physical fabrication remains a forecast. ^v1

## Summary
ArtifactArena asks models to co-design robot morphology and control for head-to-head simulated competition. It compares independent sampling, verifier-guided refinement and open-ended search under equal API-call counts. The task provides executable feedback rather than relying on judges' opinions about a written answer. Its results show that harness choice can materially change model performance, with verifier-guided refinement often strongest. Library inference: model identity alone is an incomplete unit for capability comparisons. The budget, feedback, candidate selection and tournament opponent set also define the evaluated system. Equal API calls do not establish equal token use, simulation work, cost or wall-clock time. Selecting each model's strongest artifact answers a best-of-search question rather than typical one-shot reliability. Likewise, Elo is relative to the submitted opponents and game rules; it is not an absolute engineering-competence measure. The authors explicitly retain a simulation-to-reality boundary. Their section on physical implementation discusses design revisions inside the setup and should not be mistaken for fabrication evidence. A useful independent extension would measure manufacturing constraints, sensing limits, repair and repeatability on real hardware, while retaining failed designs and all search costs. The benchmark offers informative evidence about simulated co-design and verifier use while leaving broader autonomous manufacturing claims open.

## Key numbers
- 10 calls/harness; 3 runs; VGH best15/21(§§2.3, 3.1).

## Methods and limits
- Best-artifact selection; intervals omit within-run selection; API counts do not equalize total compute; no hardware validation.
