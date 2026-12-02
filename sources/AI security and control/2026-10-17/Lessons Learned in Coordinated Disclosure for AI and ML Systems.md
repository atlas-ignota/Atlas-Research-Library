---
type: "source"
kind: "report"
title: "Lessons Learned in Coordinated Disclosure for Artificial Intelligence and Machine Learning Systems"
author: ["Householder, Allen D.", "Sarvepalli, Vijay S.", "Havrilla, Jeff", "Churilla, Matt", "Pons, Lena", "Lau, Shing-hon", "VanHoudnos, Nathan M.", "Kompanek, Andrew", "McIlvenny, Lauren"]
publisher: "Carnegie Mellon University"
link: "https://kilthub.cmu.edu/articles/report/Lessons_Learned_in_Coordinated_Disclosure_for_Artificial_Intelligence_and_Machine_Learning_Systems/26867038/1"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
issued: 2024
doi: "10.1184/R1/26867038.V1"
license: "CC BY-NC 4.0"
status: "unreviewed"
standing: "noncanonical"
---

# Lessons Learned in Coordinated Disclosure for Artificial Intelligence and Machine Learning Systems

**Provenance.** CERT/CC white paper found through AISIRT's March 2025 account. Read methodology, lifecycle and relevant coordination/deployment/monitoring failure modes and conclusion; inspected the complete helper text for content and license. DOI helper matched the work. The byline supplies fuller names/initials than the metadata service.

**Who is behind it.** SEI CERT vulnerability analysts synthesizing their own coordination experience and public discussions. Legal markings identify DHS funding under CMU's SEI contract, with DoD sponsoring the FFRDC; the views are the authors', not official government policy.

## Facts

- The collection was “opportunistic based on reports we received at the CERT/CC through April 2024” plus contemporary public reporting (Table 1, printed p.4). Original qualitative-method account, published August 2024. ^f1
- The team “focused on problem coverage more than their frequency” and omitted FMEA's confirmation/evaluation and repeat steps (Table 1, p.4). Original method; this does not yield case prevalence or response success rates. ^f2
- Their experience includes organizations where “the PSIRT is often not well connected to the AI developer community” (The Vendor Is Unprepared to Receive Reports, p.18). Original practitioner observation, same edition; frequency and sample size unreported. ^f3

## Views

- The authors define deployment success as fixes existing and being deployed; available but unapplied fixes constitute failure (§8, p.32). They recommend coordinated follow-through rather than equating publication with resolution. Confidence unquantified. ^v1
- They caution that many AI patches reduce risk without removing the underlying problem, making ordinary patch-applied metrics misleading (§9, p.35). Reasoning comes from qualitative experience, not a measured failure rate. ^v2
- Coordination and disclosure should proceed when a known harmful behavior needs fixing even if participants dispute whether it qualifies as a vulnerability (Conclusion, pp.41–42). ^v3

## Summary

The report examines the coordination process rather than an adversarial-ML taxonomy or incident census. Its lightweight failure-mode analysis uses the CERT/CC team's own reports through April 2024 and public accounts. It extends a CVD lifecycle across discovery, reporting, validation, prioritization, coordination, fix development, publication, deployment, monitoring, process improvement and creation of subsequent flaws. The authors explicitly describe iteration and optional steps rather than a strictly linear workflow.

Practical friction includes vendors unprepared to receive reports, established PSIRTs disconnected from AI developers, hidden component dependencies, unstable model/data version identities, coordination across organizations with different release tempos, nondisclosure restrictions and poor follow-up monitoring. A conventional CVE number is neither guaranteed nor sufficient for every AI flaw. The report distinguishes mitigation availability from deployment and root-cause repair, and warns that reported closure can conceal incomplete fixes.

Its strongest evidence is an experienced coordination team's account of encountered mechanisms. It does not enumerate an incident cohort, benchmark response duration or establish how widespread the problems are. Several examples predate AISIRT, including the 2020 gradient-descent advisory, so the paper cannot be treated as a count of cases handled by the team founded in November 2023.

## Key numbers

- April 2024 collection cutoff; first five FMEA steps used, evaluation/repetition omitted (Table 1, p.4).
- No handled-case total or measured effectiveness denominator.

## Methods and limits

Qualitative, opportunistic practitioner synthesis. Framework construction and observations are distinct from independently audited operational outcomes. Tables are used only for their prose method descriptions; no flattened numerical row/column values retained.
