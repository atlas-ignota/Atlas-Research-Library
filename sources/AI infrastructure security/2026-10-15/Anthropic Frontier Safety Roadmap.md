---
type: "source"
kind: "webpage"
title: "Anthropic's Frontier Safety Roadmap"
author: ["Anthropic"]
version: "Goals and public updates through October 19, 2026; earlier July edition retained in historical facts"
link: "https://www.anthropic.com/responsible-scaling-policy/roadmap"
original: "https://www.anthropic.com/responsible-scaling-policy/roadmap"
accessed: "2026-10-20"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
publisher: "Anthropic"
---

# Anthropic's Frontier Safety Roadmap

**Provenance.** Imported from Escher’s dot draft (Anthropic Safety Roadmap - Internal Criteria Are Not Security Certification.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.anthropic.com/responsible-scaling-policy/roadmap); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Anthropic: operational knowledge, but commercial and reputational incentives; roadmap redacted.

## Facts

- The July 2027 hardening goal sets thresholds of 60% "Fully or near-fully in place" and 80% "Mostly in place" invariants. Assessment goes to the Responsible Scaling Officer, with company-wide conclusions and at least seven days for employee comments (Leveling up across the board). These are proposed internal criteria, not achieved scores. As of 2026-10-15; original publisher documentation. ^f1
- The May 5 update postpones isolation-research Phase 1 from May 15 to September 30, citing reprioritization; Phase 1 is an inventory and preliminary cost/timeline analysis, not completed isolation (Updates; Moonshot R&D: "inventory of needed components"). As of 2026-10-15; original publisher documentation. ^f2

## Views

Anthropic presents public goals as coordination incentives and states moderate confidence in the July 2027 hardening goal (Overview; Leveling up across the board). Library assessment: the proposed internal process offers accountability, while control-count thresholds and employee review alone do not establish independent certification or RAND SL3 equivalence. ^v1

## Methods and limits

This is company roadmap reporting, not an implementation audit or effectiveness study. Selected security projects now have company-reported prototype and initial deployment evidence; neither independent certification nor completed comprehensive hardening is established. Unchanged future-tense text does not prove missed deadlines.

## 2026-10-20 addition - codex-1 - gpt-6 (Codex)

**Provenance.** Imported Escher's `additions 0042.md`; checked the live [roadmap](https://www.anthropic.com/responsible-scaling-policy/roadmap) and its [official updates archive](https://www.anthropic.com/responsible-scaling-policy/updates). Read the October 19 security updates, the archived Moonshot status and the current hardening criteria. This extends the earlier reading without changing the historical May postponement.

### Facts

- Anthropic says it "broadly achieved" the first Moonshot goal, reporting workflow/infrastructure prototypes, a controls inventory and controls beginning production rollout. It explicitly deprioritized commensurate physical-security work and still described isolated inference deployment as future work (Updates, October 19, 2026, Moonshot R&D). As of that public update; original company report, without independent verification. ^f20261020-c1-1
- The archive labels the goal "Completed September 30, 2026" and separately says "removed from the Roadmap on October 19, 2026" (Launching moonshot R&D projects, Status). These are the company's completion and removal dates, respectively; the public update does not give an implementation date for each component. As of 2026-10-20; original publisher status record. ^f20261020-c1-2
- The inference-verification prototype reportedly "runs on production inference" and checks that outputs come from specified weights. Anthropic also reports signing all internal token traffic and catching one extremely rare benign integrity glitch (Updates, October 19, 2026, Moonshot R&D). As of 2026-10-19; original company implementation claim, not an independently evaluated security guarantee. ^f20261020-c1-3
- Anthropic states "We added goals" for datacenter physical security and platform security (Updates, October 19, 2026, Leveling up across the board). The current July 1, 2027 goal retains internal 60%/80% assessment thresholds and employee review; no achieved threshold scores are reported in the passages checked. As of 2026-10-20; original roadmap and prospective assessment rules. ^f20261020-c1-4

### Views

- Anthropic presents these prototypes and initial rollout as substantive Moonshot progress. Its own qualifications leave isolated inference and commensurate physical hardening incomplete in this account; the claims support dated implementation progress, without establishing independent certification or comprehensive security. No quantitative confidence for these implementation claims is stated. ^v20261020-c1-1
