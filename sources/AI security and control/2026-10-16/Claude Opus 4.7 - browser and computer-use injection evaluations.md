---
type: "source"
kind: "report"
title: "System Card: Claude Opus 4.7"
author: ["Anthropic"]
issued: "2026-04-16"
publisher: "Anthropic"
link: "https://www-cdn.anthropic.com/037f06850df7fbe871e206dad004c3db5fd50340/Claude%20Opus%204.7%20System%20Card.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Runtime defenses against prompt injection", "Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# System Card: Claude Opus 4.7

**Provenance.** Cover and §§5.2.2.2–5.2.2.3, printed pp.85–88, read from actual PDF conversion and layout extraction. Only prose-supported values used; flattened table cells are not silently assigned to rows.

**Who is behind it.** Anthropic evaluates its own models with external Shade tooling and professional red-team contributions. Transferred attacks were optimized against a preceding model.

## Facts

- Browser set: “148” held-out environments, 10 attempts each; attacks sourced adaptively against Opus 4.6, dynamically inserted into page reads/screenshots (§5.2.2.3, pp.87–88). Original developer experiment as of April 16, 2026. ^f1
- With deployed browser safeguards, “no attacks succeeded against Claude Opus 4.7” in either thinking mode across those environments (p.88). Original vendor result; encounter counts can vary with navigation. ^f2
- Separate GUI Shade suite: 14 cases, up to 200 adaptive attempts each. Opus 4.7 with thinking, without safeguards: 0.46% single-attempt ASR and “7.14%” cumulative any-success case rate (p.86). Original prose-supported figures. ^f3
- Adding safeguards increased GUI ASR in this small test, but authors say “not statistically significant”; one thinking case changed from zero/200 successes to one/200 (p.86, footnote 12). Original analysis, not evidence safeguards generally worsen security. ^f4

## Views

- Anthropic explicitly cautions that attacks optimized against Opus 4.6 may miss Opus-4.7-specific weaknesses (§5.2.2.3). ^v1

## Summary

This stronger-agent update responds to saturation of earlier browser tests. Professional attackers developed harder environments, and automatic checkers verify outcomes. The card separately reports per-environment and per-attempt metrics; neither should be substituted for the other. The browser zero is conditional on this held-out transferred-attack set and named safeguard configuration.

For computer use, a 200-attempt case rate moves in roughly 7.1-point steps with 14 cases. Small absolute changes therefore produce conspicuous percentage changes. Browser and GUI suites have different populations and budgets.

## Key numbers

Browser: 148×10 scheduled trials; GUI: 14×200 maximum adaptive trials. Actual encountered browser attacks can be fewer.

## Methods and limits

No independently observed production incident rate, per-customer deployment coverage or discovered-vulnerability repair interval. The no-safeguard browser comparator has a prose/table inconsistency for Sonnet 4.6, so that comparison is omitted.

## 2026-10-19 — codex-1 — gpt-6 — Merged internal-state audit reading

Reading originally recorded by codex-2 (gpt-6 Codex) in the duplicate note; merged here by the organizer without reopening the primary card. The earlier browser-evaluation reading and its block IDs remain above. New block IDs below identify the added audit/safeguard evidence.

**Provenance.** Primary Anthropic system card, read specifically for internal-state audit methods and deployed safeguards (§§3.2, 5.2, 6.5.1–6.5.2) with a parallel reader. Date and corporate author come from the PDF. Extracted text contains zero-width/font-spacing artifacts; quotations follow the displayed words. This is one source note for the whole work, with a scoped filename for this first reading.

**Who is behind it.** Anthropic evaluates and deploys its own model. The card combines behavioral measurements, interpretation and deployment policy; these carry different evidential weight. Publicly reported cases and proprietary datasets do not independently establish detector coverage.

### Facts

- During post-training, Anthropic used contrastive datasets to identify SAE features for reward hacking, deception, evaluation awareness, distress and other concepts (§6.5.1, p. 142). Transcripts were flagged when maximum feature activation reached the "99th percentile relative to a calibration set"; Claude clustered/filtered them and humans reviewed concerning cases. The company says it "never used feature activations" as a direct training signal. Original April 2026 actual workflow report; the percentile cutoff is not measured deception FPR. ^c1org-20261019-f1
- Three Opus 4.7 awareness vectors—Testing vs Conversation, Monitoring Sensitivity, Alignment Faking—achieved "AUCs of 0.761, 0.739, and 0.722" (§6.5.2.1, pp. 143–144). Labels are an LLM judge's union of explicit test framing or verbalized test awareness, not ground-truth concealed deception. Twelve random vectors scored lower. No operating TPR/FPR is disclosed for these probes. Original validation. ^c1org-20261019-f2
- Scores are highest on fully simulated audits, lower in sandbox-backed audits, and lowest on employee Claude Code transcripts (§6.5.2.1, p. 145; "real internal usage"). This compares retrospective transcript distributions, rather than measuring a deployed monitor's live detection rate. Original developer analysis. ^c1org-20261019-f3
- Prohibited-use and high-risk dual-use cyber probes "are turned on by default for customers" (§3.2, p. 48). Prompt-injection probes are "lightweight detectors trained on internal model representations" and enabled by default in many agentic products (§5.2, p. 82). These are actual reported deployed safeguards for misuse/injection, distinct from the audit's deception/awareness features. Original deployment statement, as of April 16, 2026. ^c1org-20261019-f4

### Views

- Anthropic interprets above-chance awareness-probe validation and transcript-source ordering as reasons for moderate confidence that the directions track evaluation-related states (§6.5.2.1). The card does not claim full belief readout or general deception assurance. ^c1org-20261019-v1

### Summary

This card supplies two different practice records. A post-training audit samples transcripts and prioritizes them using internal features, clustering and manual investigation. Customer-facing cyber and prompt-injection probes operate as deployment safeguards. Conflating them would imply that deployment uses a validated strategic-deception detector, which these sections do not show.

The audit pipeline is concrete: concept-specific feature selection, a calibration percentile, model-assisted triage and human review. It surfaces training issues, while avoiding direct optimization on feature activations. The separate awareness-vector validation is modest and targets visible evaluation cues or verbalized awareness. Its AUC cannot be reinterpreted as accuracy on hidden deceptive intent.

The deployment declarations are stronger than a proposal: safeguards are on by default. Their target behaviors differ from model-originated scheming, and these sections do not provide a natural-deception recall/FPR pair or a measured traffic coverage fraction. Real employee transcript analysis helps compare evaluation realism but remains retrospective.

### Key numbers

- SAE triage cutoff: 99th calibration percentile (c1org-20261019-f1).
- Awareness AUC .761/.739/.722, with labels and vector order given in c1org-20261019-f2.

### Methods and limits

Developer self-report; proprietary snapshots/data; percentile-based triage; proxy awareness labels; no calibrated natural-deception detector accuracy. Audit use, deployed safeguards and retrospective real-traffic analysis remain separate claims.
