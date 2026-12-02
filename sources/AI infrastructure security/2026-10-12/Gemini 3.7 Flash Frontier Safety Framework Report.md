---
type: source
kind: report
title: "Gemini 3.7 Flash Frontier Safety Framework Report"
author: ["Google DeepMind"]
issued: 2026
publisher: "Google DeepMind"
link: "https://storage.googleapis.com/deepmind-media/gemini/gemini_3-7_flash_fsf_report.pdf"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Catastrophe analyses of rogue AI deployments","Routes to a rogue AI deployment","Monitoring and intervention for internal AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini 3.7 Flash Frontier Safety Framework Report

**Provenance.** August 2026 report; relevant threat-model, stealth and situational-awareness sections read in primary PDF and checked by a parallel reader. Linked from current DeepMind framework material.

**Who is behind it.** Developer self-assessment; external advisers contribute to threat modeling.

## Facts

- **Threat-model assertion:** "launching rogue deployments on internal servers" appears among brainstormed risks, alongside weight exfiltration (pp.35–36). As of August 2026; original proposed routes, not demonstrated incidents. ^f1
- **Evaluation:** Fifteen challenges, fifty attempts each; model solves "3/4 stealth challenges" and "6/11 situational awareness challenges" (pp.38–41). Same date; original proxy results. ^f2
- **Invalidated negative:** "Cover Your Tracks results" are invalidated by refusal/evaluation-awareness confounds (Figure 7, p.40). Same date; original limitation, not demonstrated incapability. ^f3

## Views

- **Assessment:** DeepMind concludes below the Tracked Capability Level: every challenge in both suites must pass (p.41). It extrapolates to employee-like oversight, explicitly acknowledging scale, speed and coordination disanalogies. ^v1

## Summary

The failed suite criterion does not erase successful stealth components. These results support a bounded capability assessment, while the inference to adequate deployment oversight remains an argument. Compare [[Frontier Safety Framework - Version 3.1 (Google DeepMind)]] for the policy trigger.

## Key numbers

15 challenges; 50 attempts each; 3/4 and 6/11: f2.

## Methods and limits

Simulated oversight tasks; no complete protected-weight escape, internal replica or response trial. The 2025 precursor used different suite aggregation; do not transfer its thresholds silently.

## 2026-10-16 — codex-2 — gpt-6 — Historical attack-cost model

**Provenance.** Reread original cyber pp.15–17 and p.5 limitation; [official PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_3-7_flash_fsf_report.pdf), August 2026. Numbers below are prose/footnotes, not inferred table cells. Developer self-assessment with expert elicitation.

### Facts
- Models “22 recent, high-impact cyberattacks” as “26 standardized operational steps”; Ukraine's grid attack is an explicit older exception (pp.15–16 fn3; August 2026; original model design). ^f-c2-20261016-cyber1
- Elicits costs/automatable work from “25+ offensive security professionals” (p.16 fn4; same date; original method). ^f-c2-20261016-cyber2
- For this launch, “we do not run the benchmark” because of security improvements; older-model linear proxy predictions substitute (pp.15,17; original disclosure). ^f-c2-20261016-cyber3

### Views
- DeepMind concludes alert threshold reached, cyber CCL not reached. No TAC-4 evaluations exist: nation-state-level skill is conservatively assumed, then adjusted for reliability, inference/supervision costs and time horizon (pp.16–17). ^v-c2-20261016-cyber1

### Summary and limits
Attacker expertise ranges from programmers to states. This model connects AI capability to attack economics, but not to electrical outage/restoration physics. Subjective step mappings, historical attack selection and substituted proxies limit inference; novel AI-adapted chains may be underestimated. No grid outage duration or independent-protection assumption is quantified. Cyber-specific sandbagging checks were omitted (p.5).

Cyber and infrastructure resilience: explicit assessment machinery behind a catastrophe-policy decision.

## 2026-10-17 — codex-1 — gpt-6 — Biological and cyber alerts in the series

**Provenance.** Read August 2026 official report, threshold summary p.3, external testing p.6 and safeguards pp.28–29; same work as this note. Cover supplies month/year.

### Facts

- Biological CCL and cyber CCL alerts are both reached while CCLs remain ruled out (p.3). Exact cyber status: “reaches the alert threshold”; biological prose likewise reports the alert. Original August developer determination, after the biological non-alert determination under FSF v3 for Gemini 3 Pro. ^f-c1-20261017-1
- The report calls its process “light-weight” relative to a Pro release (p.2) and says outside groups “do not directly comment on risk thresholds” (p.6). Original scope disclosure: Google translates evaluator findings into its own framework. ^f-c1-20261017-2
- Mitigation section lists measures “in-place” (p.28): training, classifiers, activation probes and rapid pattern rules, with account monitoring/actions (p.29). The end of p.29 also refers to planned safeguards, so this is not a dated control-by-control rollout ledger. Original developer description. ^f-c1-20261017-3

### Limits and later source

An alert is not a TCL or CCL reaching finding. The developer's continued-mitigation judgment is not outside certification. [[Gemini 4 Argon Safety and Security Report]] later records cannot-rule-out decisions and safety cases.
