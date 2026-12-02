---
type: source
kind: paper
title: "Your Vulnerability Disclosure Is Important To Us: An Analysis of Coordinated Vulnerability Disclosure Responses Using a Real Security Issue"
author: ["van Hove, Koen","van der Ham-de Vos, Jeroen","van Rijswijk-Deij, Roland"]
issued: 2023-12-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.07284"
doi: "10.48550/arXiv.2312.07284"
arxiv: "2312.07284"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2312.07284v1"
imported-from: "inbox/dot escher 2026-10-15/CVD Follow-Through - Policy Presence Is Not Durable Mitigation.md"
---

# Your Vulnerability Disclosure Is Important To Us: An Analysis of Coordinated Vulnerability Disclosure Responses Using a Real Security Issue

## Provenance

Candidate from dot escher 2026-10-15/CVD Follow-Through - Policy Presence Is Not Durable Mitigation.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 byline, §§V-C, VI, VIII, Figures 9 and 14 captions; registry metadata. Reviewed edition: 2312.07284 v1 (2023-12-12). Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2312.07284v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

NLnet Labs and University of Twente researchers reporting their own disclosure experience.

## Facts

- The authors notified 89 affected Dutch municipalities on February 22, 2023, and followed configuration indicators for at least 90 days. "at least 90 days" (§V-C, Figure 9; text lines 420,442). As of 2023-12-12. Original study or issuing organization’s own account. Firsthand disclosure experiment; supplier blocklisting and SPF changes serve as status indicators. ^f1

- The policy comparison excludes one dissolved municipality, leaving 88; half had policies, whose solve rate was under 40%. "solve rate of just under 40%" (§VI, Figure 14; text lines 480–483). As of 2023-12-12. Original study or issuing organization’s own account. The comparison is observational: over 70% without policies remained unsolved, so policies are associated with modestly better outcomes, not proven causal protection. ^f2

- Some municipalities removed supplier authorization and subsequently reinstated it. "later added it again" (§V-C; text line 440). As of 2023-12-12. Original study or issuing organization’s own account. The authors explicitly say they are unsure why; their migration/reversion explanation is a conjecture. ^f3

## Views

- Van Hove and colleagues recommend broader disclosure procedures, awareness and enforcement (§VIII), while warning that template policies may become a box-ticking exercise. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Real vulnerability reports reveal weak disclosure handling and reversals after initial mitigation. Policy presence correlated with somewhat better resolution but did not assure resolution or durability. The authors favored mandatory disclosure processes and improved communication; the study’s nonrandom policy comparison cannot establish policy efficacy.

## Key numbers

- The authors notified 89 affected Dutch municipalities on February 22, 2023, and followed configuration indicators for at least 90 days. (§V-C, Figure 9; text lines 420,442).
- The policy comparison excludes one dissolved municipality, leaving 88; half had policies, whose solve rate was under 40%. (§VI, Figure 14; text lines 480–483).

## Methods and limits

Field disclosures and follow-up configuration observations, alongside Dutch WOO information requests about policy/processes. Positive selection toward organizations already attempting SPF/DMARC configuration; one supplier-related email weakness; status indicators and policy presence do not amount to randomized long-term mitigation evidence.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2312.07284` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2312.07284v1); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. The displayed byline was checked; retain the compound family name van der Ham-de Vos rather than splitting it as Vos in the citation metadata. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2312.07284` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. The compound surname van der Ham-de Vos is retained from the official arXiv byline; the helper inverts it incorrectly. ^c2ft20261016-bib
