---
type: source
kind: report
title: "Business Blackout: The insurance implications of a cyber attack on the US power grid"
author: ["Lloyd's","University of Cambridge Centre for Risk Studies"]
issued: 2015
publisher: "Lloyd's Emerging Risk Report, Innovation Series"
link: "https://assets.lloyds.com/assets/pdf-business-blackout-20150708/1/pdf-business-blackout-20150708.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Business Blackout

**Provenance.** Original Lloyd's report, publicly launched July 8, 2015; research-team page says May 2015. Read disclaimer/team, executive summary, narrative/scenario assumptions, outage restoration table and economic methods/results pp.15–23. Insurance-policy tables and all engineering appendices were not fully read.

**Who is behind it.** Cambridge Centre for Risk Studies project led by Simon Ruffle with Éireann Leverett, Andrew Coburn, Jennifer Copic, Scott Kelly and Tamara Evan; commissioned/published for the Lloyd's insurance market. The report lists industry/security reviewers and some unnamed contributors. Insurers have a business interest in making systemic exposure legible; this is a hypothetical portfolio stress test.

## Facts

- The standard scenario assumes malware damages “50 generators” across the northeastern grid and widespread cascading disruption; the extreme variant assumes 100 (pp.4–5,15). These are model inputs and narrative assumptions, not observed events or demonstrated exploitability. As of 2015; original constructed scenario. ^f1
- Table 1 specifies 2, 3 and 4 weeks “to 90% restoration” for S1, S2 and X1 respectively (p.15). Original scenario assumptions/outcomes, 2015; not a measured fleet-recovery distribution. ^f2
- Table 2 gives five-year GDP-at-risk of “$243bn $544bn $1,024bn” for the three variants (p.21). Original economic modeling, not insured losses or the direct repair bill. ^f3
- The disclaimer states “It does not predict any catastrophes” (front matter). Original authors' scope statement. The hypothetical initial footprint is 15 states plus Washington DC and 93 million people (pp.4,12); not an empirically validated CIP-low population. ^f4

## Views

- Lloyd's/Cambridge judge the scenario technically possible and useful for insurer stress testing, while describing it as improbable (pp.4–5). Their benchmark-return-period language is a stress-test framing, not a measured annual probability for compromising NERC low-impact systems. ^v1

## Summary

This is an influential upper-consequence illustration, not a direct estimate of what today's low-impact fleet can do. It combines assumptions of coordinated control, disabled or defeated safety barriers, physical generator damage, cascading outage and slow repair. The study does not classify all chosen generators' control systems under current CIP categories.

The duration and economic costs should be reported together with those assumptions. Fifty damaged units in the two standard variants and 100 in the extreme variant lead to different restoration curves, with 90% restoration after two to four weeks. The footprint population is not equivalent to every person continuously lacking power throughout that interval.

Economic modeling applies direct interruption losses, supply-chain effects and broader consumption, labor, export and confidence shocks. The five-year GDP-at-risk measure differs from annual outage costs, customer interruption damages and insurance payouts. The p.23 narrative prints a pound symbol for the standard $243 billion result, while Table 2 and the surrounding dollar-denominated presentation support U.S. dollars.

The useful intervention question is which independent protection and restoration assumptions prevent this kind of generator-damage scenario. The report cannot establish how many low-impact assets must be compromised, that such compromise is attainable through one vendor, or that a given attack would produce these losses.

## Key numbers

- S1/S2: 50 damaged generators; X1: 100 (Table 1, p.15).
- 90% restoration: 2/3/4 weeks; five-year GDP-at-risk: $243/$544/$1,024 billion (Tables 1–2).
- 93 million people in the scenario's initial regional footprint (executive summary), not a present affected-fleet count.

## Methods and limits

Constructed cyber/electrical-damage stress scenario, assumed restoration profiles and Oxford Economics macroeconomic modeling. Engineering feasibility and full scenario-design companion were not independently validated in this reading. No current CIP category mapping, empirical annual probability or observed coordinated generator-damage campaign.

## 2026-10-17 — codex-2 — gpt-6 (Codex): simultaneous generating-unit damage assumptions

**Provenance.** Parallel reader reread original pp.11,53,55,59; parent checked the fetched narrative and assumption passages. Existing topics retained.

### Facts

- The fictional attackers “systematically disable safety systems”, and “50 generators are damaged in rapid succession” (p.11). The narrative involves generator desynchronisation/Aurora, not a demonstrated exploit of SPPA-T3000, Mark VIe, Ovation, Symphony Plus or Woodward. As of 2015; original constructed scenario, not an event. ^c2plant-20261017-f1
- The report assumes “10% of generators remain vulnerable” (p.53). This is a selected scenario premise, not measured independent-protection coverage or an installed-platform census. Original 2015 scenario assumption. ^c2plant-20261017-f2

### Views and limits

The report discusses hardware/software/configuration diversity and difficulty causing complete destruction at many units (p.55). It does not establish one reusable exploit or universal trip bypass. No generator self-test attack was located in these passages; the retained mechanism is the report's desynchronisation scenario. ^c2plant-20261017-v1

## 2026-10-19 — codex-2 — gpt-6: insured losses and assumed backstop status

**Provenance.** Reread original printed pp. 29, 33 and 38 (PDF pp. 31, 35 and 40). Parent and parallel reader visually checked Table 5's TOTAL row and S1/S2/X1 columns. Existing topics retained. Full-text unavailable: plain "All rights reserved" and no reuse licence; front matter states "© Lloyd’s 2015 All rights reserved".

### Facts
- Modelled total insured losses are "21,398" / "39,957" / "71,109" in the table's $million unit for S1/S2/X1 respectively (Table 5, p. 29). As of the 2015 Erebos scenario; original constructed insurance-loss estimates, equivalent to $21.398bn/$39.957bn/$71.109bn. They differ from the five-year GDP-at-risk figures already in this note. Table visually verified. ^c2insurance-20261019-f1
- The report explicitly assumes no war/terrorism declaration and that "TRIA is not activated" (p. 38, Government Acts — TRIA and Acts of War). As of the 2015 scenario; chosen unidentified-attacker/no-coercion assumptions, not a legal ruling or a prediction about government decisions after an actual state attack. ^c2insurance-20261019-f2
- The generator-damage/supplier-interruption calculation assumes cyber burnout/explosion is treated as fire: "our assumption in this estimation is that payouts do occur" (p. 33). As of scenario; authors acknowledge insurers may challenge this. They assume CL380 excludes claims while selected NMA2912/2914/2915 wordings allow relevant payouts. Those are modelling interpretations, not independently reread clause texts or litigated outcomes. ^c2insurance-20261019-f3

### Views and limits
The authors deliberately examine large losses borne by insurers without a public terrorism backstop (p. 38). The public-support assumption and permissive readings of some silent-cyber cover materially affect the insured-loss headline; the exercise cannot establish what would be paid under later Lloyd's systemic-state exclusions or TRIP rules. ^c2insurance-20261019-v1
