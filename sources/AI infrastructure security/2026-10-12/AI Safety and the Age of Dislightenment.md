---
type: source
kind: post
title: "AI Safety and the Age of Dislightenment"
author: ["Howard, Jeremy"]
issued: 2023-07-10
publisher: "fast.ai"
link: "https://www.fast.ai/posts/2023-11-07-dislightenment.html"
tier: 2
bib: page
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Safety and the Age of Dislightenment

**Provenance.** Read by the lane's reading agent as a direct critique of development licensing and surveillance. The page explicitly displays 10 July 2023, despite a URL containing 2023-11-07; the page date is retained and the disagreement flagged. Found through concentration-risk searches.

**Who is behind it.** Jeremy Howard, an ML practitioner and open-source advocate, writes an openly argumentative critique. The essay began as a red-team response to *Frontier AI Regulation*. It argues against restrictive development governance, rather than independently evaluating an implemented compute-licensing regime.

## Facts

- Howard reports consulting "over 70 experts" (Appendix: Background). As of the page's stated 2023 publication date; original self-report. No sampling protocol or quantitative causal evaluation of licensing outcomes is provided. ^f1

## Views

- Howard argues that incumbents, wealthy entrants and thieves would retain unrestricted model access while compliant members of the public get constrained interfaces. Feedback loops would amplify incumbents' lead, creating "an immensely dangerous and brittle path for society to go down" (The big problem; The path to centralization). This is an attributed forecast, not observed long-run licensing effects. ^v1
- His preferred response includes regulation of harmful uses, deployment disclosure, sensitive-infrastructure hardening and widely available defensive AI. His reasoning depends on openness helping society defend itself and on doubting that development restrictions can stop adversaries; no calibrated confidence is supplied. ^v2

## Summary

Howard challenges a development-governance strategy in which licensing restricts who can build or access powerful models. He sees an asymmetric outcome: regulated public users lose capabilities while privileged actors and lawbreakers retain them. He argues that further development within incumbent ecosystems would compound the imbalance rather than reliably reducing harm.

This supplies a substantive opposing position to compute-governance proponents. It does not demonstrate that a particular KYC threshold, attestation protocol or multiparty hardware license creates that outcome. His critique addresses a broader package of model licensing and surveillance, so transferring it to narrow infrastructure controls requires care.

The useful questions are distributional and adversarial: who retains full access, who is excluded, whether constrained actors can contest a decision, and whether restrictions handicap defensive work more than attackers. These are evaluation questions derived from the critique, not measured findings.

The essay's preferred alternative also needs scrutiny. The argument that broadly available AI improves defense does not establish that its marginal defensive advantage exceeds its contribution to attack. Likewise, the assumption that model development itself is harmless conflicts with upstream catastrophic-risk concerns motivating other sources. A fair comparison would hold the threat model fixed and compare narrowly targeted controls with defensive access and infrastructure hardening, rather than treating either openness or central restriction as automatically stable.

## Key numbers

- More than 70 experts consulted, according to the author (Appendix; f1); not a representative survey or experimental sample.

## Methods and limits

- Advocacy essay and red-team policy argument. Several claims are forecasts or normative judgments.
- Not specific to rogue-deployment detection; no performance data for hardware governance or cloud KYC. The page/URL publication-date discrepancy remains unresolved.
