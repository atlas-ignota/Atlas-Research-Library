---
type: "source"
kind: "paper"
title: "AI data centres as grid-interactive assets"
author: ["Colangelo, Philip","Coskun, Ayse K.","Megrue, Jack","Roberts, Ciaran","Sengupta, Shayan","Sivaram, Varun","Tiao, Ethan","Vijaykar, Aroon","Williams, Chris","Wilson, Daniel C.","Records, Brandon","MacFarland, Zack","Dreiling, Daniel","Morey, Nathan","Ratnayake, Anuja","Vairamohan, Baskar"]
issued: "2025-12-05"
publisher: "Nature Energy"
link: "http://dx.doi.org/10.1038/s41560-025-01927-1"
doi: "10.1038/s41560-025-01927-1"
arxiv: "2507.00909"
accessed: "2026-10-14"
license: "Publisher metadata links text-and-data-mining terms; no general reproduction licence verified for read preprint"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI data centres as grid-interactive assets

**Provenance.** DOI helper verified the journal bibliography. Research claims here were checked in [arXiv v1](https://arxiv.org/html/2507.00909v1), titled *Turning AI Data Centers into Grid-Interactive Assets: Results from a Field Demonstration in Phoenix, Arizona*, July 1, 2025. Journal and preprint are one work; the journal adds Brandon Records. Direct Nature download returned an access/intermediary page, not article text.

**Who is behind it.** Emerald AI and collaborators including NVIDIA, Oracle, utility SRP and EPRI; the orchestrator is a commercial product being evaluated by its developer and partners. Journal disclosures include employee stock/options and pending Emerald AI patents; claims about the journal's new body findings are not inferred from the preprint.

## Facts
- A production Phoenix trial used a 256-A100-GPU cluster and sustained 25% reduction for three hours during two planned demonstrations. Quote: "reduce power by 25%" (preprint §2.2). As of May 2025; original field results. ^f1
- The broader trial ran "33 experiments" and "212" jobs (§2.2). As of the trial; original counts. ^f2
- Planned ramps lasted 15 minutes. Quote: "15 minutes" (§2.2). As of the trial; original operating choice, not a minimum actuation time. ^f3
- GPU energy telemetry used "NVDIA-SMI" [sic] (§4.4). As of the trial; original measurement description, not whole-facility interconnection metering. ^f4

## Views
- Authors propose orchestration as a grid flexibility resource, while calling for larger multi-zone trials with complete facility telemetry (§3.5). ^v1

## Summary
Software scheduling, pausing, resource assignment and power caps changed real AI-cluster demand while preserving stated workload service constraints. This establishes useful actuation capacity and a defensive option. It was planned demand response with deliberately gentle ramps, not a malicious or abrupt grid-load-loss experiment. Strict-latency Flex 0 tasks were not modified.

## Key numbers
- 256 GPUs; 25% for three hours; 15-minute ramps; 33 experiments and 212 jobs (§2.2; Facts above).

## Methods and limits
- Representative jobs in one cluster, GPU-level power telemetry, developer-led trial. Historical CAISO emergency replay is not participation in the original 2020 event. No demonstrated multi-site synchronization or grid instability.
