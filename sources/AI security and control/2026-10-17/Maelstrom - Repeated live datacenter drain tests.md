---
type: "source"
kind: "paper"
title: "Maelstrom: Mitigating Datacenter-level Disasters by Draining Interdependent Traffic Safely and Efficiently"
author: ["Veeraraghavan, Kaushik","Meza, Justin","Michelson, Scott","Panneerselvam, Sankaralingam","Gyori, Alex","Chou, David","Margulis, Sonia","Obenshain, Daniel","Padmanabha, Shruti","Shah, Ashish","Song, Yee Jiun","Xu, Tianyin"]
issued: "2018"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi18/presentation/veeraraghavan"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
license: "USENIX OSDI 2018: noncommercial educational or research reproduction permitted"
---

# Maelstrom: Mitigating Datacenter-level Disasters by Draining Interdependent Traffic Safely and Efficiently

**Provenance.** OSDI 2018 operator paper, pp. 373–389, found through the Facebook drain-exercise search and read in its [open proceedings PDF](https://www.usenix.org/system/files/osdi18-veeraraghavan.pdf). The complete PDF conversion is linked in the dated full-text addition below.

**Who is behind it.** Facebook engineers describing their own platform; Tianyin Xu also affiliated with UIUC. Selected operational cases, without an independent evaluation.

## Facts

- Tests used "live production trafﬁc" (§1.2, p. 374). Weekly drains differ from quarterly Storm isolation tests (§3, pp. 376–377); drains redirect real requests without fully shutting down a datacenter (§8). As of 2018; original operator record. ^f1
- Early web-server drains took "more than 10 hours" and exposed dependencies and service-level failures; later capability was "less than 40 minutes" for all user-facing traffic (§1.2, pp. 374–375). Original, as of 2018. Scope and tooling changed between these endpoints. ^f2
- Evaluation reports hundreds of drain tests and "100+ datacenter-level failures and service-level incidents" (§5, p. 381). No count of tests discovering defects. Original, as of 2018. ^f3
- A drain-test restoration-order error exposed a "previously unknown dependency"; engineers added it to the runbook and improved monitoring (§4.5, p. 380, Fig. 6). The caption locates web restoration at minute 55 and backend restoration at minute 375. Original, as of 2018. ^f4
- One real search-aggregator incident: detection 2 minutes, draining 7 minutes, diagnosis 20 minutes; authors report "about 60%" shorter service impact (§5.1, p. 382). Original selected incident, as of 2018; this is a mitigation-tool comparison, not an isolated rehearsal effect. ^f5

## Views

- Authors attribute earlier mitigation delays to tools atrophying as systems changed; repeated drains exercise those tools (§6, p. 385). Qualitative experience, without a quantified before/after series. ^v1

## Summary

### 2026-10-17 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Maelstrom is Facebook's framework for moving traffic away from a failing datacenter and restoring it after repair. Service teams express recovery policy as modular runbooks whose tasks have dependencies, conditions and health checks. The execution engine schedules independent tasks concurrently and paces changes against monitored capacity. It supports different traffic types, including stateful services, while exposing runtime state and overrides to human operators.

The paper's distinctive contribution to rehearsal evidence is the frequent use of these same runbooks against live production traffic. The authors report hundreds of tests and use in more than a hundred actual incidents over more than four years (§5; f3). Rehearsal is a way to discover dependencies, check remaining capacity and keep operational tools current as services change. The restoration-order failure in Figure 6 is a concrete example: it revealed a missing dependency that was subsequently encoded in the runbook (f4).

Selected incident timings demonstrate mitigation with the tool, not a measured causal effect of rehearsal. In the search-aggregator incident, the reported detection, drain and diagnosis clocks support the authors' estimated reduction in service impact (§5.1; f5). Table 5 is a real disaster, and its comparison with sequential execution is calculated by summing task durations. The earlier and later drain-time endpoints also differ in service scope and tooling (§1.2; f2).

The evidence is an operator account with selected examples, not an independently audited trial or a denominator of faults found per exercise. Spare capacity, working monitoring, staged deployment and human judgement remain important assumptions. The authors explicitly warn that moving malicious requests can propagate an outage (§7), and distinguish frequent traffic drains from exercises that fully isolate a datacenter (§8).

Maelstrom connects frequent production rehearsal to maintained recovery runbooks and concrete dependency discoveries. It also documents mitigation during actual incidents. These are different evidence classes: the incident's estimated benefit cannot establish how much rehearsal caused it.

## Key numbers

- More than four years of operation; hundreds of tests (§5); early >10-hour versus later <40-minute user-traffic drains (§1.2); selected incident clocks in f5.

## Methods and limits

- No randomized comparison, per-exercise defect rate, or later-outage effect estimate. Table 5 explicitly uses a real disaster; its sequential comparison sums task times. Fig. 9's network-saturation example is an incident, not clearly a rehearsal discovery.
- §7 warns that draining malicious requests can spread failure and requires spare capacity. These limits constrain analogy to stopping a compromised AI deployment.
