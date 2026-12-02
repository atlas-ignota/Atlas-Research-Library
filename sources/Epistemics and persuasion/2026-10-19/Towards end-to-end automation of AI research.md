---
type: source
kind: paper
title: "Towards end-to-end automation of AI research"
author: ["Lu, Chris", "Lu, Cong", "Lange, Robert Tjarko", "Yamada, Yutaro", "Hu, Shengran", "Foerster, Jakob", "Ha, David", "Clune, Jeff"]
issued: 2026-03-25
publisher: "Nature"
link: "https://doi.org/10.1038/s41586-026-10265-5"
doi: "10.1038/s41586-026-10265-5"
accessed: 2026-10-19
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards end-to-end automation of AI research

**Provenance.** Later journal synthesis by the human developers of The AI Scientist. Read publisher HTML and the [Oxford repository's published PDF](https://ora.ox.ac.uk/objects/uuid%3A92d16200-fbe1-4564-b4d4-694e96223b39/files/rsb397b75p), especially abstract, human evaluation, limitations and conflicts. Nature's direct PDF helper request returned a cookie page; Oxford supplied the actual article. Bib verified. The article combines template-based and template-free research, building on arXiv 2408.06292 and the separately documented [[The AI Scientist-v2 - Workshop review and code audit]]. No separate note for the 2024 precursor was found in this run.

**Who is behind it.** Sakana AI, Oxford, UBC and Vector Institute authors. Disclosures identify several employees/consultants of Sakana and explain Clune's affiliations and lack of Sakana financial compensation. This is a peer-reviewed developer evaluation of the system, not the generated compositional paper itself being published in Nature.

## Facts

- The journal abstract carefully calls the milestone "passed the first round of peer review" and states the workshop had "an acceptance rate of 70%" (p. 914). As of March 25, 2026; original published developer account, not main-track acceptance. ^f1
- The paper says organizers thought the manuscript "would have been accepted in all likelihood were it not withdrawn" under the protocol (Human evaluation results, p. 916). As of March 2026; developer report of organizer judgment, consistent with the March 2025 blog's lack of completed meta-review. ^f2
- The authors disclose manual filtering at each stage, including idea relevance, correct/runnable implementation and manuscript formatting, while stating selected scientific content was not modified (Human evaluation results, p. 916). Exact wording: "We manually filtered the most promising outputs at each stage". As of March 2026; original process disclosure. ^f3
- The final paper contrasts workshop and main-track context: "70% for the ICLR 2025 ICBINB workshop" versus "32% for the ICLR 2025 main conference" (Limitations, p. 917). As of 2025 venue statistics as reported in March 2026; repeats linked conference records (references 38–39), not independently recomputed here. ^f4

## Views

- Lu and colleagues expect better base models and more test-time compute to improve scientific output, while acknowledging hallucinations, incorrect implementations and an unknown ceiling on major conceptual novelty (Limitations, p. 917). Their automated quality grading supports a development trend rather than independent scientific correctness. ^v1
- They warn of review overload, inflated credentials and reuse of ideas without credit, and describe withdrawing generated submissions as a precaution until community standards develop (pp. 917–918). ^v2

## Summary

The Nature article presents an end-to-end AI research pipeline in both template-guided and template-free modes. It combines idea generation, experimentation, plotting, writing and automated assessment, and evaluates automated reviewer agreement with historical conference decisions. Those grading comparisons concern human judgment agreement, not an independent oracle for scientific validity.

For the real-venue demonstration, the article reports three manually selected AI-generated submissions to ICBINB. One received favorable scores before meta-review. The updated account says organizers considered acceptance likely had it not been withdrawn, which is more precise than treating it as a completed archival publication. It also gives specific venue acceptance rates: 70% workshop and 32% ICLR main (p. 917).

The record is useful because it is the later peer-reviewed developer account and makes human filtering explicit. However, its Nature publication is a separate event from the AI-generated manuscript's workshop review. The names on this article are human system developers, and the generated paper appears as evidence in the evaluation and supplements. Describing the demonstration as an AI-written Nature paper would conflate those works.

## Key numbers

- Three selected workshop submissions; one above-threshold score average of 6.33 (p. 916).
- Workshop acceptance rate 70%; ICLR main 32%, as reported with venue references (p. 917).

## Methods and limits

Reading focused on the peer-review demonstration; supplemental experiments and automated reviewer statistics were not fully audited here. No new independent rerun of the compositional paper. Tier 2 because the earlier technical report already supplies the detailed case and retained full text; this note adds the later publication's procedural qualification and keeps Nature authorship separate.
