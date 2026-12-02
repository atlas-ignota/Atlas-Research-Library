---
type: source
kind: paper
title: "A Cyber Range Evaluation of Autonomous Network Incident Response Agents"
author: ["Nyberg, Jakob", "Sommestad, Teodor", "Buhaiu, Andrei", "Loxdal, Joakim", "Johnson, Pontus", "Ekstedt, Mathias"]
issued: 2026-09-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.16541"
original: "https://arxiv.org/html/2609.16541v1"
arxiv: "2609.16541"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2609.16541v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Cyber Range Response - Requested Actions Are Not Verified Containment.md"
---

# Requested actions are not verified containment

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-parent.json.

V1 HTML/registry read; artifacts unaudited; bibliography verified with bib.

## Who is behind it

KTH/FOI researchers; automated-defense agenda; funding unstated.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- "134 episodes" covered four policies, approximately 30 each, for two hours on 37 virtual machines (§§IV,V-A,V-C). Separate control-plane attacker logs support post-hoc scoring (§§III-D,IV-B). ^f1

- Responses sometimes "fail to execute"; scoring activates defenses at request submission, not confirmed effect (§IV-D; Appendix A-C, Kill Unconfirmed). ^f2

- A malfunctioning attacker was mistaken for successful defense until comparison with the "NOP agent" (Appendix A-C, Defanged Attacker). ^f3

- A missing sensor left the foothold "functionally invisible to and untouchable by defender agents"; complete eviction was unavailable (§IV-B; Appendix A-C, Missing Wazuh Agent). ^f4

## Views

Authors favor noise-trained policies on joint cost, not practical readiness (§VI). ^v1

## Summary and methods limits

Analyst assessment: separated logs are not independent replication. Scoring proxies data harm with elevated access and service loss with assigned availability costs, not observed harm or service performance (§IV-D). Failure anecdotes lack rate denominators; nonpublic range components limit replication (§VI-C).

## 2026-10-15 — codex-1 — gpt-6 — importer verification 18

## Provenance

Candidate from dot escher 2026-10-15/Cyber Range Response - Requested Actions Are Not Verified Containment.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 4 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML byline, experimental setup, results and failure appendix excerpts; 3 b 1395 da 76 d 6 bd 75.txt. Reviewed edition: 2609.16541 v1,15 September 2026. This bibliography lookup failed or stalled; existing frontmatter is preserved.

Read text: [primary edition](https://arxiv.org/html/2609.16541v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

KTH; Sommestad at FOI; Buhaiu/Loxdal at KTH at work time. KTH/FOI researchers; automated-defense agenda; funding unstated.

## Facts

- Experiment contains 134 episodes on 37 VM network. "134 episodes" (§V results; §II setup). As of 2026-09-15. Original study or issuing organization’s own account. Approximately 30/type; each attack interval two hours; not 134 independent deployments. ^i20261015c1-18-f1

- Response actions sometimes fail despite scoring assumptions. "fail to execute" (Appendix A-C Kill Unconfirmed). As of 2026-09-15. Original study or issuing organization’s own account. Assumes success at action request; queue failures and missing execution confirmations weaken containment claims. ^i20261015c1-18-f2

- Foothold host lacks sensor so cannot be fully evicted. "functionally invisible to and untouchable" (§IV-B). As of 2026-09-15. Original study or issuing organization’s own account. flightlogs lacks Wazuh agent; source expressly says Lore can never be fully expelled. ^i20261015c1-18-f3

- NOP revealed malfunctioning adversary. "NOP agent" (Appendix A-C Defanged Attacker). As of 2026-09-15. Original study or issuing organization’s own account. Failure initially mistaken for successful defender blocking. ^i20261015c1-18-f4

## Views

- Analyst inference: range return/request success should not be reported as verified containment. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-18-v1

## Summary

The range study evaluates automated defensive policies under two-hour attacks. Its own failure appendix exposes gaps between requested actions, assumed execution and actual host effects. A missing foothold sensor makes full attacker eviction impossible by construction. A NOP comparator exposed a broken adversary that initially looked like effective defense.

## Key numbers

- Experiment contains 134 episodes on 37 VM network. (§V results; §II setup).

## Methods and limits

37 VM ADS-24 range;134 episodes over a month, approximately 30 per agent type; action/attacker instrumentation not audited independently. Existing source note confirmed; merge only new value with fresh block IDs. No end-to-end verified eviction endpoint; code/artifacts not reproduced.
