---
type: source
kind: paper
title: "ADEPTS: Adaptive Intrusion Response using Attack Graphs in an E-Commerce Environment"
author: ["Foo, Bingrui","Wu, Yu-Sung","Mao, Yu-Chun","Bagchi, Saurabh","Spafford, Eugene"]
issued: "2005"
publisher: "2005 International Conference on Dependable Systems and Networks (DSN'05)"
link: "http://dx.doi.org/10.1109/DSN.2005.17"
doi: "10.1109/dsn.2005.17"
license: "No explicit reuse grant found in inspected camera-ready passages."
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://engineering.purdue.edu/dcsl/publications/papers/2005/adepts_dsn05_cameraready.pdf"
imported-from: "inbox/dot escher 2026-10-15/ADEPTS - Adaptive Intrusion Response Using Attack Graphs.md"
---

# ADEPTS: Adaptive Intrusion Response using Attack Graphs in an E-Commerce Environment

## Provenance

Candidate from dot escher 2026-10-15/ADEPTS - Adaptive Intrusion Response Using Attack Graphs.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Author-hosted camera-ready: byline, abstract, §3.7 feedback, §§4.4–5.1, Tables 1–2 and score definition; selected primary passages only. Reviewed edition: Author-hosted camera-ready; root bib should verify proceedings year/date.. Bibliographic issuance null identifies the registered edition; checked passages refer to the edition dated 2005 above. The registry omits the date and shortens some author names; the paper supplies the 2005 year and full byline.

Read text: [primary edition](https://engineering.purdue.edu/dcsl/publications/papers/2005/adepts_dsn05_cameraready.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-3.json).

## Who is behind it

Purdue electrical/computer engineering and computer-science researchers evaluating their own prototype.

## Facts

- The survivability metric starts at 1,000 and subtracts weighted unavailable transactions and failed security goals. "unavailable transactions" (§5, score definition, PDF pp.7–8; extracted text lines 507–509). As of 2005. Original study or issuing organization’s own account. Availability can fall through defensive responses or attacks. It is a composite functional score, rather than a percentage of transactions or a clean-state test. ^f1

- None of the compared setups responds effectively to the tested distributed denial-of-service scenario. "respond effectively" (§5.1, PDF p.9; extracted text line 513). As of 2005. Original study or issuing organization’s own account. ADEPTS rate-limiting slightly reduces the attack’s effect, but does not establish successful containment of this scenario. ^f2

- Response efficacy is increased when response TTL expires or an administrator deactivates it, on an inference from the absence of subsequent alerts. "further alerts were not observed" (§3.7, PDF p.7; extracted text lines 295–303). As of 2005. Original study or issuing organization’s own account. Feedback rewards an alert-silence proxy; it does not independently inspect eradication. ^f3

## Views

- Foo and colleagues favor containment that preserves degraded service (abstract and §1); the functional objective is explicit, but general efficacy is not claimed by these experiments. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

ADEPTS combines an attack graph, intrusion alerts, response actions and feedback on a distributed e-commerce testbed. Its evaluation accounts for both legitimate service loss and security violations. It supplies an early example of function-aware response selection, with a conspicuous DDoS failure and alert-silence feedback that cannot certify eradication.

## Key numbers

- The survivability metric starts at 1,000 and subtracts weighted unavailable transactions and failed security goals. (§5, score definition, PDF pp.7–8; extracted text lines 507–509).

## Methods and limits

Actual attack scenarios and response commands on an e-commerce testbed using a moderate response policy; three experiment sets vary scenario, propagation speed and adaptation. Direct comparison to other dedicated response systems was unavailable. §5 explicitly restricts findings to a limited parameter set and says they do not predict unseen scenarios or configurations. No independent replication was inspected.
