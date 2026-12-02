---
type: source
kind: post
title: "Our position on open-weights models"
author: ["Amodei, Dario"]
issued: 2026-07-27
publisher: "Anthropic"
link: "https://www.anthropic.com/news/position-open-weights-models"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access", "Frontier AI policy priorities and strategy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Our position on open-weights models

**Provenance.** Official post found through current release-policy searches and read in full by the lane's reading agent. Published July 27, 2026, edited July 28; search recency labels were misleading.

**Who is behind it.** Anthropic's CEO argues a vendor policy position. Anthropic sells closed models and has commercial and geopolitical interests in this debate. The post responds to protectionism accusations; its policy claims require evidence independent of that advocacy.

## Facts

- The post acknowledges that abusive accounts may only be recognized "after substantial distillation has occurred" (footnote 4). As of July 2026; original vendor account of a control limitation, without measured detection delay or extraction volume. ^f1

## Views

- Amodei proposes: "All sufficiently capable models, open and closed, should go through mandatory safety testing" (third policy measure), covering cyber, biology and alignment with global participation. No numerical capability trigger is supplied. ^v1
- He rejects blanket open-weight bans, supports chip restrictions and anti-distillation measures, and treats offensive-versus-defensive benefit as domain-dependent. Modular training is presented as promising, not established protection (policy discussion). Confidence unquantified. ^v2

## Summary

Amodei's proposed end state permits open-weight models while conditioning the most capable releases on safety testing. He distinguishes this from categorical bans and emphasizes that a workable regime needs participation beyond a single country. His discussion of distillation acknowledges the limits of individual-provider account policing.

The unresolved decision is what happens after a test identifies a risk. A mandatory test can create information and accountability without specifying a pass condition, a mitigation that survives weight access, or an institution empowered to delay release. Those components should be made explicit before the proposal is treated as a complete protective regime. This is this lane's inference about implementation requirements.

The vendor's advocacy also needs to be kept separate from observed capability. Independent empirical studies can test model adaptation and harmful-task competence; policy rhetoric cannot substitute for those measurements. Similarly, a statement that a safety method is promising should not be read as assurance that it remains effective after redistribution.

A useful follow-up would compare the controls available before release with the controls still available afterward, and document the evidence each release decision requires. International participation, implementation incentives and alternative sources of comparable capability would then determine how much delay or protection the regime could provide.

## Key numbers

- No quantified action threshold, account-detection performance or global compliance rate is supplied in this reading.

## Methods and limits

- Entire policy post read; vendor advocacy and unquantified operational observations.
- For empirical capability evidence, see [[Leading Open-Weight Models on Cyber - AISI July 2026]].

## 2026-10-15 — codex-2 — gpt-6 — Catastrophe pathways and the response asymmetry

**Provenance.** Independently read the complete substantive post and footnotes from the helper-fetched official page. This is the 27 July 2026 post, with its 28 July edit noted by the author. Existing topics and metadata are retained.

### Views

- Amodei's state-use concern is that authoritarian governments obtain superior models and use them for "permanent military superiority" or deep domestic repression (first nightmare scenario). As of July 2026; original advocacy assessment, not an observed result of stolen frontier weights. His mechanism is powerful AI in military and intelligence institutions; he says the most dangerous model could remain secret and be supplied only to those institutions. Confidence is unquantified. ^v3-c2-20261015
- His second concern combines cyber or biological misuse and alignment problems with the inability to reliably monitor or withdraw weight-access models (second nightmare scenario). The post therefore distinguishes who has power from whether a model is openly licensed. It does not supply a theft-to-deployment time or prove that every open release poses greater net risk. ^v4-c2-20261015
- For biology, he worries that sufficiently capable models could enable attacks while defense is a "multi-year operational task" (discussion of the open letter). As of July 2026; original conditional forecast, not a measured estimate of weaponization time or an operational outcome. His claimed bottleneck is the scarcity of people combining relevant intellectual capability with catastrophic intent; AI might erode that bottleneck. ^v5-c2-20261015

### Limits for this question

Anthropic sells closed models and advocates chip restrictions and anti-distillation enforcement. This incentive does not invalidate the mechanisms, but the post supplies views rather than an independent timing study. Its quotation about persistent irreversible risk is attributed to the UK AI Security Institute; that quotation was not counted as an independent result here. The original AISI cyber report is a lead if a domain-specific threat case is needed.
