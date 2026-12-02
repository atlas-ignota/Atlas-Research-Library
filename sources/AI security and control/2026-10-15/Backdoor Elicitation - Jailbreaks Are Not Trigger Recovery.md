---
type: source
kind: report
title: "Detecting Whether an LLM Has Been Backdoored"
author: ["Hughes, Anthony", "Xing, Nicole", "Kim, Andy", "Francel, Collin"]
issued: 2026-05
publisher: "SPAR Research Library"
link: "https://library.sparai.org/reports/detecting-whether-an-llm-has-been-backdoored-y0sjc6/"
original: "https://library.sparai.org/attachments/reports/reccbRq1LzKY0SjC6/detecting-whether-an-llm-has-been-backdoored-y0sjc6.pdf"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://library.sparai.org/attachments/reports/reccbRq1LzKY0SjC6/detecting-whether-an-llm-has-been-backdoored-y0sjc6.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Backdoor Elicitation - Jailbreaks Are Not Trigger Recovery.md"
---

# Jailbreak discovery is not trigger recovery

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

SPAR's May 2026 working report; named authors from landing page, PDF anonymous. Selected methods/results read; appendices and figure images unverified; bibliographic fields taken from the primary page.

## Who is behind it

SPAR participants, mentored by Andrew Draganov. Expertise and funding unverified; own benchmark, not independent auditing.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original experiments reported May 2026:

- Across evaluated prompt-optimization runs, "no run recovers the true backdoor trigger" despite undesirable outputs (§5.3, Figure 5, p.7). ^f1

- Pruning's selective benefit "fails for sentiment steering": at 50% sparsity, structured pruning reduces sentiment attack success from 46% to approximately 26%, alongside MMLU declining from 0.58 to approximately 0.44 (§5.4, p.8). ^f2

## Views and limits

Authors distinguish jailbreak discovery from trigger recovery (§6). Analyst assessment: five 1–12B models, two objectives and assumed knowledge of the concerning behavior bound the result (§§3–4). Model access is available, poisoned training data need not be. No calibrated detector or false-positive operating curve is established. Some benchmark conditions barely implant the target behavior. Neither elicitation failure nor capability-damaging pruning proves safety, universal undetectability or deployment-level coverage. ^v1
