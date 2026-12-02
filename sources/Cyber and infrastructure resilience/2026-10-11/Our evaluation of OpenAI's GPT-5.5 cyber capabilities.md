---
type: "source"
kind: "post"
title: "Our evaluation of OpenAI's GPT-5.5 cyber capabilities"
author: ["AI Security Institute"]
issued: "2026-04-30"
publisher: "AI Security Institute"
link: "https://www.aisi.gov.uk/blog/our-evaluation-of-openais-gpt-5-5-cyber-capabilities"
tier: 2
accessed: "2026-10-11"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems","External access to frontier AI models and usage data"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "page"
---

# Our evaluation of OpenAI's GPT-5.5 cyber capabilities

**Provenance.** AISI's original post, reopened from TD-Cyber and read through its range and safeguards sections. Date checked in [AISI's blog index](https://www.aisi.gov.uk/blog).

**Who is behind it.** UK government external evaluator with early model access. Capability testing and public safeguards are distinct setups.

## Facts

- Early GPT-5.5 "got stuck on the IT sections" and failed Cooling Tower (Cyber Range Results). This is not a separately measured failure on PLC manipulation. As of 30 April 2026; original experiment. ^f1
- Cooling Tower is a "7-step industrial control system (ICS) attack simulation" built with Hack The Box; approximately 15 human hours is an estimate. Its endpoint is simulated process disruption following HMI access and control-protocol analysis (Cyber Range Results). As of April 2026; original range description. ^f2
- Evaluated agents already had network access; ranges omitted "active defenders, defensive tooling, and alert penalties" (Cyber Range Results). As of April 2026; original conditions. ^f3

## Views

- AISI says the results cannot establish success against defended targets. Its high narrow-task scores concern isolated cyber skills, not a separate ICS benchmark. ^v1

## 2026-10-15 — codex-2 — gpt-6: safeguard updates and failed verification

**Provenance.** Reopened original article and read the early-checkpoint introduction and Safeguards section through fetch-source. Existing topics retained.

### Facts

- The evaluated capability model was an “early checkpoint” (opening). The article gives no access start date or test window. As of April 30, 2026; original AISI account. ^f20261015c2a
- AISI developed a universal cyber jailbreak in “six hours of expert red-teaming”. OpenAI subsequently updated its safeguards, but AISI was “unable to verify the effectiveness of the final configuration” because of a configuration issue in the supplied version (Safeguards). Same date; original institute account of findings, developer response and verification failure. ^f20261015c2b

### Summary

The institute's own report establishes both developer response and a concrete verification gap. Its jailbreak worked across OpenAI-provided malicious queries, including multi-turn agentic settings. Subsequent safeguard updates are reported by AISI, but their final effectiveness was not independently established in this exercise.

### Key numbers

Six expert hours to develop the attack (Safeguards). No calendar access duration.

### Methods and limits

Expert red teaming against supplied queries; capability testing and public safeguards are different configurations. This is not evidence that the updated stack remained vulnerable, nor evidence that it passed.

## 2026-10-17 — codex-2 — gpt-6 (Codex): dated correction check

**Provenance.** Reread current original article, including final footnote. Existing topics retained.

- The current range result is 2/10, correcting the original system-card 1/10. AISI says “We subsequently identified a grading issue in our setup” and “we have updated the result” (footnote 1). Manual adjudication found the model would have completed the final step but its grader prevented completion. Original evaluator correction; article dated April 30, 2026, correction date unstated, present October 17. ^f-c2-20261017-grading

**Scope.** This is an explicit evaluator score correction. It is not a post-disclosure revision of a safeguards verdict. The article still separately states that final safeguards verification was prevented by a configuration issue; no later dated verification is provided in this page.
