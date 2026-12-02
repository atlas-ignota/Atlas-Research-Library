---
type: source
kind: paper
title: "\"That's another doom I haven't thought about\": A User Study on AI Labels as a Safeguard Against Image-Based Misinformation"
author: ["Höltervennhoff, Sandra", "Ricker, Jonas", "Raphael, Maike M.", "Schwedes, Charlotte", "Weil, Rebecca", "Fischer, Asja", "Holz, Thorsten", "Schönherr, Lea", "Fahl, Sascha"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "https://doi.org/10.1145/3772318.3791006"
doi: "10.1145/3772318.3791006"
arxiv: "2505.22845"
accessed: 2026-10-18
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI identity disclosure and persuasive intent"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI image labels: truth discernment and mislabelling

**Provenance.** Found as *Security Benefits and Side Effects of Labeling AI-Generated Images*, the earlier title of arXiv 2505.22845. Read current [arXiv v2 HTML](https://arxiv.org/html/2505.22845v2), especially §§4–5 and Appendix B.5, and checked the [v2 PDF](https://arxiv.org/pdf/2505.22845v2). Both arXiv and journal bib lookups identify the retitled CHI 2026 work; one note covers these editions. No full reproduction: the PDF p. 1 says "Not for redistribution." This edition-specific restriction takes precedence over the HTML’s generated `cc-license: by` line; no separately reusable version was verified.

**Who is behind it.** CISPA, Leibniz Hannover, Ruhr Bochum and Max Planck security/HCI researchers. Funding includes VolkswagenStiftung, DFG CASA, Daimler and Benz Foundation, and Germany’s education/research ministry (Acknowledgements). Combines focus groups with an original preregistered experiment.

## Facts

- The survey retained "1 354 participants" (PDF abstract; HTML §4.1), after 1,405 completions and 51 attention exclusions. As of April 2025; original EU/US Prolific sample, separate from five focus groups with 18 people. ^f1
- Each person saw 24 posts crossing human/AI image origin and true/false caption claims. Control had no labels; correct labelling marked all AI images; the mislabelling arm had "two out of the six posts in each condition" mislabelled (§4.1). Original assignment; false negatives and false positives coexist in that arm. As of the 2026 arXiv v2 report. ^f2
- False claims with human images were judged less accurately in the treatment arms than control, z=−3.15, p=.002: "accuracy was also lower" (§4.2, Participants Tend to Rely on Labels). Original immediate truth judgments; the principal contrast pools correct- and incorrect-labelling arms, so this is not an isolated estimate for wholly unlabelled items within the mislabelling arm. As of the 2026 arXiv v2 report. ^f3
- Signal-detection sensitivity was "higher in the control group": mean .47 versus .41 in pooled treatment, t(1351)=−2.00, p=.046, reported d=.05 (§4.2). Original truth-discernment measure; no significant difference between the correct- and incorrect-labelling groups, ps>.63. As of the 2026 arXiv v2 report. ^f4
- Stimuli were static, with "no options to like, share, or comment" (§4.1, Stimuli). Original design; no sharing-intention or observed sharing outcome. As of the 2026 arXiv v2 report. ^f5
- The questionnaire states that the platform labels an image if it "might be generated using AI" (Appendix B.5). Original participant briefing; it does not quantify missed-label coverage. Control participants are separately told AI images occur on the platform. As of the 2026 arXiv v2 report. ^f6

## Views

- Höltervennhoff and colleagues interpret the pattern as relying on labels to infer truth rather than attending more carefully to content. They recommend education about origin versus accuracy and further tests quantifying labelling errors (§§5.1, 5.4). These interpretations and design proposals go beyond the randomized outcome comparisons. ^v1

## Summary

The experiment deliberately separates an image’s production method from whether its caption states something true. That design detects a cost obscured by studies containing only false synthetic posts: an AI warning can reduce acceptance of a true claim, while the presence of warnings can increase acceptance of false claims illustrated with human-made images. True captions accompanying AI pictures were partly constructed by rewriting originally false posts, a material-design limitation.

Participants first judge each core claim yes/no and then state confidence. Analyses combine a mixed logistic model of response accuracy with signal-detection measures separating sensitivity from response bias. The authors report a small reduction in sensitivity when labels are present. They do not find the hoped-for general attentional improvement or a confidence benefit. The correct-versus-mislabelled comparison changes judgment patterns on AI-image posts but does not significantly change sensitivity.

Some human images in the latter carry false-positive labels. The reported human-image result should therefore not be presented as a clean all-unlabelled spillover coefficient. This is strong evidence on truth discernment under imperfect AI labelling, but no sharing endpoint, no delayed measurement and no randomized explanation of how incomplete the system is.

## Key numbers

- 1,354 valid survey participants; 24 substantive posts, six per origin-by-truth cell (§4.1; f1–f2).
- Sensitivity .47 control versus .41 pooled treatment, p=.046, reported d=.05 (§4.2; f4). Prose values used; no flattened table cells inferred.

## Methods and limits

English-language Prolific sample; anonymized account identities, balanced true/false and human/AI prevalence, and an explicit misinformation-identification task. These differ from ordinary feeds. Authors’ ecological and generalizability qualifications are in §5.5. No signed manifests or C2PA absence manipulation.
