---
type: source
kind: paper
title: "A reporting checklist for large language models in behavioural science"
author: ["Feuerriegel, Stefan", "Barrie, Christopher", "Crockett, M. J.", "Globig, Laura K.", "McLoughlin, Killian L.", "Mirea, Dan-Mircea", "Spirling, Arthur", "Yang, Diyi", "Althoff, Tim", "Antoniak, Maria", "Argyle, Lisa P.", "Ashokkumar, Ashwini", "Atari, Mohammad", "Bailey, Hannah", "Bauer, Kevin", "Bhatt, Umang", "Chai, Yidong", "Chakraborty, Tanmoy", "Chandra, Yanto", "Chen, Huimin", "Daumé, Hal", "De Francisci Morales, Gianmarco", "Dehghani, Morteza", "Dillion, Danica", "Eichstaedt, Johannes C.", "Forster, Kerstin", "Geissler, Dominique", "Gray, Kurt", "Griffiths, Thomas L.", "Jochen, Hartmann", "Hauser, Oliver P.", "He, James K.", "Hemrajani, Rahul", "Holzmeister, Felix", "Hwang, Angel Hsing-Chi", "Hu, Tiancheng", "Ivanova, Anna A.", "Köbis, Nils", "Kyrychenko, Yara", "Lakkaraju, Himabindu", "Liu, Jia", "Maarouf, Abdurahman", "Maier, Sebastian", "Meincke, Lennart", "Mihalcea, Rada", "Mittelstadt, Brent", "Mohammad, Saif M.", "Naaman, Mor", "Netzer, Oded", "Oh, Alice", "Ong, Desmond C.", "Pierri, Francesco", "Plank, Barbara", "Rahwan, Iyad", "Rahwan, Talal", "Rao, Pooja S. B.", "Robertson, Claire E.", "Rothschild, David M.", "Salganik, Matthew J.", "Schulz, Eric", "Shah, Chirag", "Shrestha, Yash Raj", "Shutova, Ekaterina", "Siegel, Alexandra A.", "Simchon, Almog", "Sun, Huan", "Toetzke, Malte", "Van Bavel, Jay J.", "Vaccaro, Michelle", "Wortman Vaughan, Jennifer", "Vayena, Effy", "Vaz-de-Melo, Pedro O. S.", "Vecchione, Briana", "Wang, Angelina", "West, Robert", "Willer, Robb", "Wulff, Dirk U.", "Zhang, Renwen", "Zhang, Simone", "Rathje, Steve", "Horta Ribeiro, Manoel"]
issued: 2026-06-09
publisher: "Nature Human Behaviour"
link: "http://dx.doi.org/10.1038/s41562-026-02492-7"
doi: "10.1038/s41562-026-02492-7"
oa-url: "https://www.repository.cam.ac.uk/bitstreams/0b46aa23-50f0-4665-a7ad-1c41f57abea8/download"
oa-version: "submittedVersion"
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
accessed: 2026-10-13
tier: 1
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A reporting checklist for large language models in behavioural science

**Provenance.** Imported from a dot draft; bibliography verified with the library helper. Read the [Cambridge manuscript and supplement](https://www.repository.cam.ac.uk/bitstreams/0b46aa23-50f0-4665-a7ad-1c41f57abea8/download), especially the checklist, Delphi procedure, limitations and disclosures. Page references count PDF pages starting at 1. Removed an unrelated duplicate DOI. The helper's license field is a publisher mining-policy link, not a statement that the paper is openly licensed.

**Who is behind it.** A large interdisciplinary behavioural-science and computational-research panel led by Feuerriegel and colleagues. All authors participated in the Delphi survey. Coauthorship was offered for completing both rounds. Funding includes DFG and other public and university sources; disclosures name company funding and part-time employment at Google, Apple and Amazon among some authors (PDF p. 11). The panel promotes reporting standards, and its consensus is not independent evidence of their effectiveness.

## Facts

- GUIDE-LLM comprises "14 items" covering scope, systems, prompts, privacy, validation, reproducibility and interests (PDF p. 6, checklist introduction; Table 1 on p. 8). As of the 2026 manuscript; original checklist construction. ^f1
- Inclusion required "more than two-thirds" support (PDF p. 6). The authors report 68 first-round and 80 second-round experts, with 12 additional second-round participants as a disclosed preregistration deviation (pp. 5–6 and 20). As of the 2025–2026 Delphi rounds; original methods reporting. ^f2

## Views

- Feuerriegel and coauthors recommend concise disclosure of the model's role, configuration, access mode, persistent memory, prompts, human validation and output processing. Their reasoning is that undocumented choices obstruct inspection and replication; they explicitly say configuration reporting cannot guarantee reproducibility (PDF p. 9). No experimental adoption-effect estimate or numerical confidence is supplied. ^v1

## Summary

GUIDE-LLM standardizes information that researchers should disclose when language models generate labels, materials, participant-facing interventions or other research inputs. It also applies when models themselves are being studied. Its useful contribution is a common account of a scientific workflow: what the model did, which system produced the outputs, how people validated them, and what transformations occurred before analysis.

The authors used two Delphi rounds to narrow candidate items to a minimum reporting checklist. The threshold represents agreement among recruited experts, rather than a test that checklist adoption improves scientific outcomes. The online supplement retains optional items that failed the consensus threshold, including contamination risks, comparisons with other methods and potential systematic bias. Their omission from the minimum list does not establish that they are unimportant for a particular study.

The checklist helps readers find hidden degrees of freedom and request robustness checks. It cannot preserve a withdrawn hosted model, determine whether human validation samples represent the target population, or establish that a measurement captures its intended construct. Those are additional scientific and infrastructure problems. Reporting completeness should support appraisal of an evaluation rather than serve as a certification that its findings are valid.

## Key numbers

- 14 retained items: PDF p. 6; Fact 1.
- 68 then 80 Delphi participants; inclusion above two-thirds: pp. 5–6; Fact 2.
- 12 added second-round participants: p. 20.
- Training-leakage reporting received 56.2% inclusion support and remained optional: Supplementary Table 2, p. 22.

## Methods and limits

Two-round reactive Delphi using a literature-informed draft and purposive/snowball recruitment. Panel members overlap the authors; geographic representation remains uneven. Consensus measures preferences about minimum reporting, rather than construct validity or causal improvements to replication.
