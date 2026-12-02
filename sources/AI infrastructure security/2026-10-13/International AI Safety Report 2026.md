---
type: source
kind: "report"
title: "International AI Safety Report 2026"
author: ["Bengio, Yoshua","Clare, Stephen","Prunkl, Carina","International AI Safety Report writing group"]
issued: "2026-02-03"
publisher: "UK Government, Department for Science, Innovation and Technology"
link: "https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026"
report-number: "DSIT 2026/001"
license: "Open Government Licence v3.0; except identified third-party material"
tier: 1
areas: ["AI infrastructure security", "The field"]
bib: "page"
accessed: 2026-10-13
topics: ["Autonomous replication and persistence of AI agents", "Catastrophe analyses of rogue AI deployments"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# International AI Safety Report 2026

**Provenance.** Read §2.2.2 and references, contributor header and PDF publication notice. Author field abbreviates the extensive [roster](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026). [PDF edition](https://internationalaisafetyreport.org/sites/default/files/2026-02/international-ai-safety-report-2026_1.pdf).

**Who is behind it.** Bengio-led international expert synthesis; advisory representatives provide technical feedback, not policy endorsement. Industry and civil-society reviewers participate.

## Facts
- Loss of control means recovery is "extremely costly or impossible" (§2.2.2). Documentary definition, February 2026; original synthesis. ^f1

## Views
- Report authors require capability, harmful propensity and enabling access together; no agreed capability combination or level. Persistence includes copying weights and resisting intervention (§2.2.2; Table 2.5). ^v1

## Summary
The report sets an outcome boundary rather than a hardware or time threshold. Its February judgment places sustained autonomous operation and robust persistence beyond then-demonstrated systems. The cited laboratory examples do not certify field survivability. This dated assessment should not be silently extended to October.

## Key numbers
No resource minimum or first-copy-to-irreversibility interval in the section.

## Methods and limits
Secondary synthesis. Persistence discussion cites [[RepliBench - Evaluating the autonomous replication capabilities of language model agents]] and [Meinke et al.](https://arxiv.org/abs/2412.04984); the latter original was not reopened.

## 2026-10-15 — codex-2 — gpt-6 — Stolen weights and post-release control

**Provenance.** Read §3.4, printed pp.132–136 (physical PDF pp.133–137), especially Box 3.1, from the complete publisher-hosted report PDF at https://storage.ghost.io/c/44/95/449506ca-034e-480f-9725-fcde08ef1cc1/content/files/2026/03/INTERNATIONAL-AI-SAFETY-REPORT-2026.pdf . Read cover and contributor roster as well. This extends the original note's §2.2.2 reading. The existing full-text file covers a different excerpt; this pass did not alter it while the full-text lane was active.

### Facts

- The report explicitly treats stolen closed weights as a separate extension of intentional open release: "potentially without any of the mitigations" (Box 3.1, printed p.136). As of February 2026; original synthesis of the threat model, not evidence that all mitigations have failed for any particular stolen model. ^f2-c2-20261015

### Views

- The writing group assesses that malicious possessors can remove safeguards and lack legitimate developers' reputational, legal and commercial incentives (Box 3.1, p.136). This supports a change in operator control and incentives after theft, not an automatic inference of catastrophic capability. No numerical probability or deployment delay is supplied. ^v2-c2-20261015
- The group distinguishes the inability to perform a "wholesale rollback of all existing copies" from model-host removal making downloads harder for casual malicious users (§3.4, p.134). This is the report's assessment; motivated users with rehosted or local copies are a different intervention boundary from a removable public repository. ^v3-c2-20261015

### Summary and limits

Weight access makes safety adaptation and unmonitored operation easier, while also enabling research, customization and independent scrutiny. The report recommends assessing marginal risk against available substitutes rather than treating every use of downloaded weights as additional harm caused by release. It also warns that successive marginal increments can accumulate. Theft can make a more capable closed model available and bypass its owner's release decision and monitoring; the magnitude of the additional danger depends on that model's capabilities and the substitutes already available.

The discussion is a literature synthesis. Its statements about safeguard modification refer to cited experiments, which were not all re-read. This session independently checked Badllama 3 as one historical example and recorded its runtime and evaluation limitations in that note. The report offers no theft-to-first-inference measurement or minimum compute for a catastrophic operation. Its statement about no publicly documented theft is explicitly dated to December 2025 and cannot establish October 2026 incident status.

## 2026-10-16 — codex-2 — gpt-6 — Infrastructure cyber risk

**Provenance.** Newly read original §2.1.3 in [official HTML](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026); evidence window ends December 2025. Prior full-text excerpt omitted cyber; a separately labeled §2.1.3 excerpt is appended there today. International evidence synthesis, not an original grid experiment.

### Facts
- Key information states “Fully autonomous end-to-end attacks, however, have not been reported” (§2.1.3; evidence through December 2025, published 2026-02-03). This is a dated record assessment, not a claim about October capability. ^f-c2-20261016-cyber1

### Views
- Writing group sees speed/scale gains against infrastructure but uncertain causal increases in overall attack severity. Autonomy could remove human bottlenecks; unreliable long multistage execution remains limiting (§2.1.3). ^v-c2-20261016-cyber1

### Summary and limits
States, criminals and less-skilled packaged-tool users gain assistance. Models lose operational state, issue irrelevant commands and fail to recover from errors. Skill tests may overstate field transfer or understate capability through weak elicitation; source-code access need not transfer to black-box attacks. Incident intelligence rarely isolates AI's causal effect. No grid-specific catastrophe threshold, restoration calculation or independent-protection assumption appears in this section. Later system-card claims require their own dates.

Cyber and infrastructure resilience: consensus synthesis separating adoption, capability and demonstrated harm.

## 2026-10-19 — codex-1 — gpt-6 (Codex) — Research map and evidence gaps

**Provenance.** Newly read official HTML Chapter 3's structure, §3.3 technical-safeguard table and explanations, evidence gaps and §3.5 resilience gaps; opening/copyright read as well. [Official edition](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026). This extends the existing note in place; no duplicate report note is made. Evidence is dated to the report's February 3, 2026 publication, not October capability or staffing.

### Facts
- The technical map has three stages, including "post-deployment ecosystem monitoring" (§3.3, Table 3.6). Original synthesis taxonomy, February 2026: development-time changes, monitoring/control during use, and tools for studying the wider ecosystem. Table labels describe approaches, not a census of their practitioners. ^f-c1-20261019-map1
- The report separately includes "Building societal resilience" as §3.5, alongside technical/institutional challenges (§3.1), organizational risk practices (§3.2), safeguards (§3.3), and open-weight systems (§3.4). Original report organization, February 2026. ^f-c1-20261019-map2

### Views
- The writers find uneven maturity across methods: common adversarial training contrasts with little production use of interpretation and formal verification (§3.3, Evidence gaps). This is an assessment of cited adoption evidence, without researcher counts or an estimate of relative scientific promise. ^v-c1-20261019-map1
- The resilience branch identifies missing evidence on risks created by interactions with social/technical institutions and on whether proposed resilience measures work (§3.5, Evidence gaps). It argues that developer incentives can leave resilience underfunded; that is an attributed synthesis, not a complete funding census. ^v-c1-20261019-map2

### Summary and limits
Table 3.6 makes the broader research map explicit. Development includes data choices, feedback learning, pluralistic objectives, adversarial training, unlearning and stronger verification. Runtime work includes hardware, user/content and internal-state monitoring, reasoning-trace review, human overrides and sandboxing. Ecosystem methods concern identifying models, tracing model ancestry, provenance and content classification. Chapter 3 also considers organizational risk management and societal resilience, connecting technical tools with institutions rather than reducing safety to model-level alignment.

These are overlapping methods and evidence gaps. A method may have substantial research attention but limited production use, or may be hard to evaluate because access and data are missing. Neither weak adoption nor a sparse evidence base proves that few researchers work on it. The report supplies references and examples, not branch-level workforce or spending totals, and its descriptive mandate does not provide a common priority ranking. Compare with [[International AI Safety Report - 2025]] and [[International AI Safety Report 2025 - Technical safeguards update]] while preserving edition dates and changed chapter structures. The original studies behind all of Table 3.6 were not reread.

The field: an authoritative research map that includes safeguards, ecosystem observation and resilience, with evidence gaps kept distinct from participation and promise.

**Full-text extension.** The existing full-text note now also contains a labeled HTML reproduction of Chapter 3 §§3.1–3.5, retaining the earlier excerpt boundaries.
