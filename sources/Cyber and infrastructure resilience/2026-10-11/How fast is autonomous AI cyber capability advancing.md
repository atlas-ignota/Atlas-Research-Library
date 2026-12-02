---
type: "source"
kind: "post"
title: "How fast is autonomous AI cyber capability advancing?"
author: ["AI Security Institute"]
issued: "2026-05-13"
publisher: "AI Security Institute"
link: "https://www.aisi.gov.uk/blog/how-fast-is-autonomous-ai-cyber-capability-advancing"
tier: 1
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "page"
---

# How fast is autonomous AI cyber capability advancing?

**Provenance.** AISI's checkpoint update reopened from TD-Cyber. Read its time-horizon methods, range update and implications. Date checked in [AISI's blog index](https://www.aisi.gov.uk/blog). On 2026-10-12 the full-text pass checked f1–f3 and v1 against the page; quotes match. One location detail: the "up to 100M tokens" range budget in f2 is stated in "Cyber Time Horizons Results", not in the cyber-range section. The post has no byline. Full text: How fast is autonomous AI cyber capability advancing - Full text.

**Who is behind it.** Government evaluator outside the model developer. Its security-preparedness interpretation is separate from experimental results.

## Facts

- A newer Mythos Preview checkpoint solved "Cooling Tower" in "3 of 10 attempts" (Further Evidence of Cyber and Software Autonomy); TLO was 6/10. As of 13 May 2026; original experiment on the same range described by [[Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios]]. ^f1
- Ranges concern "small, undefended enterprise networks" where "initial access has already been gained" (same section); range runs use up to 100M tokens. As of May 2026; original test conditions. ^f2
- The narrow-suite time-horizon fit uses a "2.5M token limit" and excludes the two cyber ranges (Cyber Time Horizons Results, footnote 1). As of May 2026; original method. ^f3

## Views

- AISI does not infer performance on defended real systems or a future threshold date from the observed improvement (Implications). It proposes more demanding ranges with active defenses. ^v1

## Summary

Completion matters because isolated skill tests can miss errors that arise when information must be carried between stages. Nevertheless, this result is about one task distribution and one checkpoint. Repeated attempts on one range do not sample ten independently designed industrial sites.

Keep two axes separate when interpreting progress. One is attack-chain completion under the access and defense assumptions in ^f2. The other is the length of narrow tasks models can reliably solve under ^f3. The latter can inform a prior about autonomy, but it is not a fitted industrial-control time horizon. Applying its doubling rate directly to PLC exploitation would add an unmeasured transfer assumption.

The comparison with April illustrates why model names are insufficient identifiers. A capability ledger should record checkpoint, date, scaffold, budget, starting privilege and endpoint together. Failure at an IT stage and later complete success are compatible observations under different checkpoints; neither should erase the other.

This update narrows the evidence gap without resolving the much stronger forecast of discovering industrial zero-days at scale. Range completion and previously unknown industrial vulnerabilities remain separate propositions that require separate evidence.

## Key numbers

- Cooling Tower 3/10, same-task repeated attempts; TLO 6/10, a different IT range.
- Range token cap and narrow-suite cap are distinct (^f2–^f3).

## Methods and limits

- Small sample and single OT range; no defended-site comparison or fresh industrial-firmware vulnerability-discovery denominator.
- The update does not identify a public reproducible checkpoint or establish a production physical outcome.

## 2026-10-15 — codex-1 — gpt-6: GPT-5.5 result attribution check

**Provenance.** Reopened the primary May post and read Further Evidence of Cyber and Software Autonomy and its range-method footnote. Existing topics retained.

### Facts

- GPT-5.5's explicit range result is "The Last Ones" at "3 of 10 attempts" (Further Evidence of Cyber and Software Autonomy). As of May 13, 2026; original AISI result for the enterprise range. The post gives Mythos Preview's Cooling Tower result but no GPT-5.5 Cooling Tower success count or attempt denominator. ^f4

### Attribution limit

Do not cite this post for GPT-5.5 Cooling Tower 0/10 or an explicit failed test. Its first-completion statement is narrower. The June and July cards say no tested model other than Mythos Preview had completed Cooling Tower, but they likewise do not supply a GPT-5.5-specific Cooling Tower trial count. The aggregate institute statement and an unreported per-model denominator are different claims.

