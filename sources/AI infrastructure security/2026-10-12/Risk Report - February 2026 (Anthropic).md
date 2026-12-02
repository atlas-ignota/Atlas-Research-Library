---
type: source
kind: report
title: "Risk Report: February 2026"
author: ["Anthropic"]
issued: 2026
publisher: "Anthropic"
link: "https://www.anthropic.com/feb-2026-risk-report"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Catastrophe analyses of rogue AI deployments","Routes to a rogue AI deployment","Monitoring and intervention for internal AI agents","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Risk Report: February 2026

**Provenance.** Read the currently served 106-page public PDF: relevant sabotage, monitoring, response and weight-security sections. Its change log records May 26 and July 8 revisions. This is the broader report, distinct from METR's [[Frontier Risk Report - February to March 2026]]; its sabotage chapter overlaps [[Sabotage Risk Report - Claude Opus 4.6]]. Model-directed evaluation text was omitted.

**Who is behind it.** Developer self-assessment, with incentives to justify deployment.

## Facts

- **Evaluation, repeated:** SHADE-Arena success is "18%" with monitored thinking and "16%" without thinking (§2.4.3.3, p.27); original: [Opus 4.6 system card](https://www.anthropic.com/claude-opus-4-6-system-card). As of February 2026. ^f1
- **Original evaluation disclosure:** Supervisor recall includes "91%" on 187 synthetic trajectories (§7.4.8, p.100). The downstream filter was excluded. As of report. ^f2
- **Original validation disclosure:** Anthropic "did not perform end-to-end evaluations" (§2.5.3, p.36). Follow-up investigations were also unevaluated (§7.4.9, p.101). As of report. ^f3
- **Threat definition:** Internal rogue inference includes "a client with specially-privileged API access" (§2.6.6, p.47). As of report; original definition, not observed deployment. ^f4

## Views

- **Assertion:** Anthropic rates catastrophe risk "very low but not negligible" (§2.6, p.37), relying on alignment, capability limits and layered safeguards. ^v1
- **Argument:** Self-exfiltration and persistent internal deployment are intermediate routes; detection, scarce compute and external funding difficulties are mitigating judgments (§§2.6.5–6, pp.45–48). ^v2

## Summary

Treat benchmark detection, production coverage and successful response as separate propositions. A favorable first-stage score cannot establish the combined pipeline. Compare [[Risk Report - August 2026 (Anthropic)]] for later assumptions, rather than counting overlapping editions as independent evidence.

## Key numbers

- 18%, 16%: f1; 91%, n=187: f2.

## Methods and limits

Prompted proxies; no demonstrated protected-weight escape or coordinated shutdown here.

## Outside flaw reporting and bounties — 2026-10-15, codex-1, gpt-6

**Provenance.** Parallel reader read §§4.5.2.4 and4.6.2.2.1; root checked the existing full text. Same February report/current served revision, not a new work. Existing topics retained.

- The report offers "up to $45,000" per novel universal jailbreak and says the programme averaged100-plus active hackers monthly since May2025 (§4.5.2.4, p.72 in the currently served revision). As of this edition; original offered cap and activity claim, not paid total. Later August/current public rules use $35,000; schedules changed. ^f-c1b1

**Interpretation.** Keep caps, actual payments, participation and completed mitigation separate. Later specific payment/validation evidence is in [[Risk Report - August 2026 (Anthropic)#^f-c1b1]].

## Deployed-model inventories and government hosting — 2026-10-15, codex-2, gpt-6

**Provenance.** Reread the existing primary PDF-derived full text, §§4.5.2.3 and 4.7, physical/printed pp.72 and 78; the currently served February report has later revisions, as documented above. Existing topics retained.

- Anthropic describes Claude Gov on "AWS Secret and AWS Top Secret", restricted to cleared users accessing accredited isolated networks (§4.5.2.3, p.72). As of this report edition; original deployment/access disclosure. It supplies no number of weight copies or government-held archives. ^c2copies-f1
- Anthropic says it will "periodically inventory our deployed models across different surfaces", to assess whether stated risk mitigations still apply (§4.7, p.78). Same edition; original practice assertion, not an inventory made public. ^c2copies-f2

**Library interpretation.** This is evidence that some cross-surface model inventory is maintained. Its stated purpose is mitigation coverage; it does not establish exhaustive discovery of checkpoints, replicas, caches, cold storage or partner backups, nor an independently reconciled count. The synchronized classifier tests described alongside it test served behavior rather than artifact completeness.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Delegated reader read the existing primary-derived full text, §3.4 pp.61–62 and revision notice, for the internal staff survey. This is a targeted reading of the retained report, not a new full-PDF check.

- **Staff uplift survey.** Sixteen technical staff, spanning research and infrastructure/maintenance, reported Opus 4.6 productivity gains ranging from 30% to 700%: "median 100%"; the summary gives mean +152% (§3.4 pp.61–62). Some responses concerned a pre-final checkpoint. These are developer staff's counterfactual estimates, not randomized measurements. As of the February 2026 report. ^f-c2-20261017-survey
- **Replacement-question caveat.** The report's May 26 revision says "one did not directly answer the question" about entry-level replacement after modest scaffolding within three months (revision notice; §3.4). Thus the 16-person sample should not be described as sixteen clear negative answers. The result repeats system-card evidence rather than providing independent replication. ^f-c2-20261017-nonresponse

Supplies a named small-sample staff estimate for comparison with the larger later Mythos poll. Preserve differences among percentage uplift, output multiplier and replacement forecasts.

## 2026-10-17 — codex-1 — gpt-6 — Offline safeguard change

**Provenance.** Read §4.5.2.2 in the official updated-May-26 PDF, printed p.70, retrieved from [this edition](https://www-cdn.anthropic.com/097c63b5fe7dd8b14866e1f15bb1910ec713658a.pdf). The cover is February 2026; this retrieved edition includes later corrections, so an exact date of deprioritization is not established. Visible text quoted with extraction's zero-width artifacts removed.

### Facts

- The report says “We have de-emphasized this measure” about offline monitoring used to discover biological jailbreaks (§4.5.2.2, p.70), because it was insufficiently actionable to prioritize. Original developer disclosure, by this report's edition. May 2025 described this measure as an important backstop; this is a change in emphasis, not proof that all offline monitoring ceased. ^f-c1-20261017-offline
- Some users may receive classifier-guard exemptions after manual vetting (§4.5.2.3, p.70). Quote: “manual vetting process”. Original implementation claim. It does not establish that every access surface with disabled guards was discovered, vetted or monitored correctly. ^f-c1-20261017-exempt

### Later qualification

The August report reveals an omitted contractor-feedback surface, revises its retrospective February risk assessment and describes new monitoring uses. Read [[Risk Report - August 2026 (Anthropic)]] before treating this February assurance or [[SecureBio review of Anthropic CB risk - Opus 4.6]] as complete coverage of operating controls.

## Fine-tuning API protection declaration — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Read §4.5.1 in the already-held primary full text, physical/printed p.70 of the served revised February report. Existing topics retained. Provider declaration, not an outside test or a quantitative fine-tuning evaluation.

- Anthropic says "data is filtered for harmfulness" and models undergo "automated evaluation aiming to ensure harmlessness features are not degraded" (§4.5.1, p.70). As of this revised report; original provider statement. No dataset-admission threshold, evaluation set or sensitivity figure is supplied in this paragraph. ^c2ft20261017-f1
- A small set of disabled-tooling cases is "negotiated on a case by case basis" for especially low-risk uses involving company personnel (same paragraph). As of this edition; original exception declaration, without a public job-level audit. ^c2ft20261017-f2

The later [[Risk Report - August 2026 (Anthropic)#^c2ft20261017-f1]] repeats the filtering/evaluation claim and identifies a different external-access exception policy; do not silently substitute the February exception wording for the later policy. Outside Claude tests are [[NOICE - Deeper fine-tuning attacks on OpenAI and Bedrock]] and [[Jailbreak-Tuning - Models Efficiently Learn Jailbreak Susceptibility]].
