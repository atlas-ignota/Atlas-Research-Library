---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Reply to Van der Stigchel et al.: Empirical evidence that AI survey contamination is real and substantial"
author: ["Westwood, Sean J.","Frederick, Samuel"]
issued: "2026-02-18"
publisher: "Proceedings of the National Academy of Sciences"
link: "https://doi.org/10.1073/pnas.2537420123"
doi: "10.1073/pnas.2537420123"
license: "CC BY-NC-ND 4.0"
tier: 2
---

# Reply to Van der Stigchel et al.: Empirical evidence that AI survey contamination is real and substantial

## Provenance
Read the complete publisher JATS text via [Europe PMC](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12933150/fullTextXML), following NORC's review and a delegated reader's lead. DOI helper verified bibliography. This empirical reply is a separate work from the original 2025 demonstration; a later Rothschild et al. counterreply is also separately noted.

## Who is behind it
Westwood, Dartmouth government, and Samuel Frederick, Penn Annenberg; authors declare no competing interests. They defend and strengthen the concern raised in the original work and criticize vendor accuracy claims. This short letter does not supply a fully reproducible panel-audit protocol.

## Facts
- The Prolific audit hasn=2,898; the authors' rule flags "copy-paste events or typing speeds exceeding 800 characters per minute" (paragraph 2). Their method flags 3.1%, Prolific's tool 3.0%, and only 41% of the combined flags overlap. Original audit; collection date and detailed question wording are not reported in the letter. ^f1
- "Combined, 4.4% (128 respondents, 95% CI: 3.7 to 5.2%) were flagged by at least one method" (paragraph 3; Fig.1). This is an observed union of detection flags, without respondent-level ground truth or measured false positives/sensitivity. It is not an authenticated 4.4% autonomous-agent share. Original audit, reported February 18, 2026. ^f2
- "Simulations show" possible power loss of up to 3.5 percentage points for random 4.4% contamination, while nonrandom synthetic answers could inflate average treatment effects by 2.3 points (paragraph 3). These are hypothetical simulation effects, not an observed change in a published poll when its AI respondents were removed. Original simulations, 2026. ^f3

## Views
- Westwood and Frederick call 4.4% a lower bound because sophisticated tools could evade typing detection (paragraphs 1, 4). That is their inference; missing stealth cases does not establish that every flag is a true positive. They recommend reporting detection efforts and flags and considering verified presence, while acknowledging privacy/accessibility tradeoffs. ^v1
- They dispute CloudResearch's100% claim and describe a PyAutoGUI mimicry system (paragraphs 4–5), but report no direct test of that system against the vendor detector here. ^v2

## Summary
This letter adds an actual Prolific sample to the earlier capability demonstration. A behavioral rule and Prolific's own tool each flag about 3% of 2,898 respondents; because overlap is partial, 128 people, 4.4%, are flagged by either. Some flagged answers look stylistically artificial, but no direct AI-use labels or detector false-positive evaluation accompany the percentage.

The authors interpret the union as a lower bound on contamination and argue that behavioral defenses are vulnerable to mimicry. The letter does not establish that bound statistically: unobserved cases can coexist with false-positive flags. It also does not provide collection dates, full instrument, sampling protocol or analysis files. Simulations of reduced power and increased treatment effects illustrate stakes rather than showing changed real-world estimates. The methodological counterreply, including its panel-provider conflicts, should be read alongside this letter.

## Key numbers
- Paragraphs 2–3: 2,898 respondents; 128 union flags; 4.4% (95% CI 3.7–5.2%); 41% overlap.
- Paragraph 3:simulated power loss up to 3.5 points or ATE inflation 2.3 points under different contamination assumptions.

## Methods and limits
Typing/pasting and a proprietary tool are imperfect proxy labels. No field date, known-ground-truth validation or observed published-poll distortion. Claimed lower-bound interpretation depends on assumptions not established by the union flag count.
