---
type: "source"
kind: "paper"
title: "N-k Failure Analysis Algorithm for Identification of Extreme Events for Cascading Outage Pre-screening process"
author: ["Sundar, Kaarthik","Vallem, Mallikarjuna","Bent, Russell","Samaan, Nader","Vyakaranam, Bharat","Makarov, Yury"]
issued: "2019-08"
publisher: "2019 IEEE Power & Energy Society General Meeting (PESGM)"
link: "https://doi.org/10.1109/PESGM40551.2019.8973425"
doi: "10.1109/pesgm40551.2019.8973425"
report-number: "LA-UR-18-30649"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# N-k Failure Analysis Algorithm for Identification of Extreme Events for Cascading Outage Pre-screening process

**Provenance.** Read the complete [LANL/PNNL conference paper on OSTI](https://www.osti.gov/servlets/purl/1771091), found in laboratory searches for coordinated-loss modeling. DOI verified. The OSTI wrapper's March 16, 2021 revision date is distinct from the 2019 conference publication.

**Who is behind it.** Los Alamos and Pacific Northwest national-laboratory researchers, funded by DOE offices through the Grid Modernization Laboratory Consortium's Extreme Event Modeling project. Model developers assessing their own screening method; laboratory disclaimers do not guarantee correctness.

## Facts

- **System and count.** The "IEEE 300-bus transmission network" has 480 branches, including lines and two-winding transformers (§V, paper p.3). Tests concern one/two branch failures, not one/two substations or national outage thresholds. Original experiment, as of 2019. ^f1
- **Static and dynamic outcomes differ.** One two-branch initiating event produces a "total load loss of 1953 MW" in DCAT versus "600 MW" estimated by steady-state N-k (§V.B, paper p.4). Numbers are from the explanatory paragraph, not inferred from a graph. Original experiment, as of 2019. ^f2
- **Overstatement also occurs.** A single-branch case disconnects an island with 1,700 MW load; DCAT keeps it supplied while N-k treats the island as unsupplied (§V.A, p.4). The source says DCAT simulates a "sustainable island". Original experiment, as of 2019. ^f3
- **Not a restoration model.** The source defines impacts as "load shed" (§VI, p.4). The study compares steady-state optimization against dynamic cascade/protection simulation (§§II–V). Its reported outcome is curtailed MW; it provides no component-repair schedule or time to restore customer load. Original methodological scope, as of 2019. ^f4

## Views

- The authors support N-k as a prescreen for more expensive cascade simulations but do not guarantee detection of every severe case (§VI, p.5). The comparison motivates improving islanding and protective-response representations. ^v1

## Summary

An SOC relaxation of AC maximal-load-delivery optimization ranks candidate contingencies; DCAT then simulates detailed protection and dynamics. Static and dynamic results can diverge in either direction because island sustainability and secondary trips differ. The 1,953-versus-600 MW example shows why an initiating loss count does not uniquely determine consequence even before restoration is considered.

## Key numbers

- IEEE 300 buses/480 branches; N-1/N-2 tests: §V, p.3.
- 1,953 versus 600 MW: §V.B, p.4; 1,700 MW island: §V.A, p.4.

## Methods and limits

One benchmark, current operating conditions, limited candidate screening and no recovery horizon. A useful model critique, not proof of a lasting regional or national blackout. No site identifiers or detailed target combinations are retained here.
