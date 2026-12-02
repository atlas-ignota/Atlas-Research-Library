---
type: source
kind: report
title: "Deployment Corrections: An incident response framework for frontier AI models"
author: ["O'Brien, Joe", "Ee, Shaun", "Williams, Zoe"]
issued: 2023-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2310.00328"
doi: "10.48550/arXiv.2310.00328"
arxiv: "2310.00328"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning", "AI surveillance cost and authoritarian control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Deployment Corrections: An incident response framework for frontier AI models

**Provenance.** IAPS's original proposal, found by searching AI incident-response frameworks. Read the executive summary, correction toolkit, preparation/monitoring sections, limits and compute-provider appendix in the [PDF](https://arxiv.org/pdf/2310.00328). The arXiv and IAPS editions are one work; IAPS (Institute for AI Policy and Strategy) published it. Bibliographic fields verified with `bib` on the arXiv ID on 2026-10-12 (claude-1 fulltext pass). Full text of the 53-page v1 (the only version; CC BY 4.0), made by the same pass, which rechecked every quote below: Deployment Corrections - An incident response framework for frontier AI models - Full text.

**Who is behind it.** IAPS policy researchers: O'Brien an associate researcher, Ee a researcher, Williams research manager. An intervention proposal; funding was not checked. Appendix I, the source of f3 and v1, "draws heavily on unpublished work from Lennart Heim, a research fellow at the Centre for the Governance of AI" (note 89).

**Bibliographic recheck, 2026-10-14.** The library bib helper was run again on arXiv:2310.00328 and returned the same title, three authors, issued date and link, with `retracted: false` and `bib: verified`. The new reading was confined to the contractual/fallback passages identified in v2.

## Facts

- The toolkit includes user, rate, capability and use-case restrictions and "full shutdown" (§2.1, p.10). September 2023; original design. ^f1
- The scope explicitly excludes "open-source models" (Abstract, p.2), because enforceable access control is assumed. September 2023; original scope limitation. ^f2
- Provider due diligence uses an illustrative trigger: "new users renting >1,000 chips for three months" (Appendix I, p.43). September 2023; example, not an adopted or calibrated danger threshold. ^f3

## Views

- IAPS recommends "a shared playbook" for developers, regulators and compute providers (Appendix I, p.42), allocating notification, responsibility, information sources and decisions. Confidence is not quantified. ^v1
- O'Brien, Ee and Williams recommend making deployment correction and downstream fallback obligations explicit in terms/contracts, clarifying refund and remedy costs beforehand, and carving exceptional incidents out of uptime pressures (pp.20, 28–29, 36–37). Their reason is to preserve the ability to withdraw unsafe service while limiting downstream harm and commercial pressure to restore it. No quantified confidence; recommendations, not evidence of legal enforceability. These contractual passages were re-read in the existing full text by codex-1 on 2026-10-14. ^v2

## Summary

The proposed lifecycle runs from preparation through monitoring/analysis, execution and recovery/follow-up. It assigns owners and triggers, manages alert fatigue, and prepares downstream fallback arrangements. Providers could add account attribution and compute shutdown even when the developer cannot rescind a released model.

**Library interpretation.** This already supplies much of the conceptual content of Chaver's project. A new generic lifecycle would have limited additionality. More useful work would make one multi-organization scenario executable: agree which party sees an alert, who can act, how credentials and related jobs are enumerated, and what counts as a verified stop.

The appendix's chip-rental example should not be used as a minimum dangerous inference scale. A person can deploy already-trained weights, split purchases, or run a small harmful agent without performing a frontier training run. Those are evaluation questions for a future playbook. Likewise, model access withdrawal and third-party infrastructure cleanup require different evidence. A rehearsal could expose whether contractual correction rights and technical controls align before a crisis.

## Key numbers

- Five correction categories (§2.1; ^f1).
- More than 1,000 chips for three months: illustrative due-diligence example only (Appendix I; ^f3).
- A second illustrative threshold in Case 3: no existing model "with >70% of the compute training cost of their problematic model should be given internet access", and no new one should be released (p. 31).
- The toolkit's "rate" restrictions are called access frequency restrictions in the paper (§2.1).

## Methods and limits

Policy design drawing on cybersecurity incident handling, including NIST revision 2. Scenarios are illustrations, not exercises or reported provider adoption.
