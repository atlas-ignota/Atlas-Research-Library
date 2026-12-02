---
type: "source"
kind: "dataset"
title: "Codebook for the Dyadic Cyber Incident and Campaign Dataset (DCID) Version 2.0"
author: ["Maness, Ryan C.","Valeriano, Brandon","Hedgecock, Kathryn","Jensen, Benjamin M.","Macias, Jose M."]
issued: 2022
publisher: "Cyber Conflict Data Project"
link: "https://www.ryanmaness.com/cyber-conflict-dataset"
tier: 2
bib: "page"
accessed: "2026-10-14"
retracted: false
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Dyadic Cyber Incident and Campaign Dataset 2.0 — Codebook

**Provenance.** July 2022 author-hosted codebook, found by following the Valeriano–Maness lead. Read the overview, inclusion/attribution, incident aggregation, success/concession and severity sections (pp. 1–10); campaign documentation was skimmed. [Exact PDF](https://www.ryanmaness.com/_files/ugd/4b99a4_ca35bdb6bd55443e890d2dab86910b4c.pdf). Earlier dataset versions and associated codebooks are versions of this data work; the 2014 article is a separate analysis.

**Who is behind it.** Cyber-conflict scholars and defense-affiliated researchers led by Maness and Valeriano created the dataset. The codebook uses government and security-firm attribution and a team of intern coders; lack of staffing caused some variables to be dropped (pp. 2–4). Its scope privileges publicly attributable interstate activity. No funding or reuse license is stated in this document.

## Facts

- DCID v2.0 records 429 incidents in 2000–2020, concentrating on "observable incidents and campaigns" between states (pp. 1–2). As of July 2022; original dataset documentation. Rivals derive from Klein–Diehl–Goertz and Thompson, with extra cyber-active pairs. ^f1
- "Incidents may include thousands of events" (p. 1); stable perpetrator/goals are coded as one incident per dyad (p. 5). As of July 2022; original aggregation rule, not a count of intrusions or attempts. ^f2
- Severity score 6 requires that "widespread destruction must be successful" (p. 9). Score 5 still requires a successful breach and some damage. As of July 2022; original coding rules. ^f3
- Attribution must be supported; incidents are omitted if responsibility is "in serious doubt" (p. 5). As of July 2022; original selection rule. ^f4

## Views

- The creators regard exhaustive individual-intrusion counting as impractical and leave disaggregation to researchers (p. 1). This is a pragmatic dataset-design choice, not a claim that incidents equal attempted operations. ^v1

## Summary

DCID is useful for studying publicly observed state cyber behavior within established antagonistic relations. Its incident unit collects a stable operation or series rather than every intrusion. It includes government or government-sanctioned initiators and important state/private targets. Coders first locate reports, then supplement them with technical and official evidence. Attribution uncertainty can exclude an event.

The data distinguish whether an operation achieved its technical objective from whether it produced a political concession. This helps avoid treating a breached network as strategic coercion. Its severity measure, however, substantially depends on realized effects. Even a level named attempted physical destruction requires breach and damage, and the next level requires successful widespread destruction. A decline in high-severity incidents can therefore reflect damage prevention or recovery without an adversary attempting fewer operations.

Rival dyad selection is relevant to the user's proposed comparison, but it is not an adjustment for rivalry intensity. A proper event-rate analysis must supply the eligible directed dyad-years, including zero-observation years, rather than compare incident rows alone. Extra nonstandard cyber dyads and temporal changes in definition also require documentation.

The codebook does not provide an exhaustive list of unsuccessful strategic attempts. A success flag of zero applies only to incidents that passed observation and inclusion filters; it does not identify the unseen attempt population.

## Key numbers

- 429 incidents, 2000–2020 (p. 2).
- Severity 0–10; technical success and political concession are separate fields (pp. 4–5, 8–9).
- v1.0: 110 incidents, 45 disputes, 20 cyber-active dyads among 126 rival dyads, repeated from Valeriano–Maness 2014 (p. 2); that historical count is not a new observation.

## Methods and limits

- Search-engine, media, government and security-firm collection favors detected, disclosed and attributable events.
- No operational restoration/resilience covariate exists in the documented incident fields.
- Packet sniffers/beacons are excluded on p. 6 but appear in severity level 1 on p. 9; clarify this ambiguity before coding low-level attempts.
- Incident/campaign/target counts are not interchangeable. A multilateral operation may produce multiple dyad records.
- Do not apply the original 2014 article's 1–5 severity scale to this 0–10 version.
