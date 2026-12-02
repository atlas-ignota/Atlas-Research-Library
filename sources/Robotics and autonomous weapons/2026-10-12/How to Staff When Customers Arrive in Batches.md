---
type: source
kind: paper
title: "How to Staff When Customers Arrive in Batches"
author: ["Daw, Andrew", "Hampshire, Robert C.", "Pender, Jamol"]
issued: 2019-07-30
publisher: "arXiv"
link: "http://arxiv.org/abs/1907.12650"
arxiv: "1907.12650"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence 1.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Remote assistance for driverless vehicles"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How to Staff When Customers Arrive in Batches

**Provenance.**
- An arXiv preprint (cs.PF, math.PR) in four versions:
  - v1, 30 July 2019, titled "Beyond Safety Drivers: Staffing a Teleoperations System for Autonomous Vehicles";
  - v2, 18 January 2020;
  - v3, 3 December 2021;
  - v4, 29 May 2023, under the current title.
- v1's abstract frames the method around staffing "a remote support center" for driverless vehicles. v4, the version read, contains no mention of driverless or autonomous vehicles, teleoperation or robots (importer's text search). Its worked application is Covid-19 contact tracing in New York City.
- The titles of v2 and v3 were not checked, and neither was any journal version.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following with `fetch-source`:
  - the v4 PDF: §§1–4.2, §6, the opening of §7, §8 and the acknowledgements;
  - the v1 abstract page.
- Proofs, §5, most of §7 and the appendices were not read.
- The draft's three quotes held. Its theorem numbering ("Theorem 4.3/Corollary 4.4") was corrected to the v4 PDF's Theorem 2 and Corollary 2.
- Lowered from tier 1 to 2: a technical queueing paper whose current version no longer addresses vehicles.

**Who is behind it.**
- Andrew Daw (Data Sciences and Operations, USC Marshall School of Business), Robert C. Hampshire (Gerald R. Ford School of Public Policy and the Transportation Research Institute, University of Michigan) and Jamol J. Pender (Operations Research and Information Engineering, Cornell). They are queueing theorists.
- The same three are co-authors of [[Beyond Safety Drivers - Applying Air Traffic Control Principles to Support the Deployment of Driverless Vehicles]], which uses related staffing models for remote drivers.
- v4 has no funding or competing-interests statement. Its acknowledgements thank NYC Health + Hospitals and Los Angeles County public-health staff for information. No vendor is involved.

## Facts

- **Model.** The model is a batch-arrival multi-server queue whose batch epochs follow a "general and possibly time-varying point process". "The servers will serve customers in a first-come-first-serve discipline. There is unlimited waiting space" (§3). Service durations are independent and identically distributed (§3). ^f1
- **Main result: staffing grows with batch size.** "in the presence of large batches, the staffing level must be directly proportional to the batch size", and even then the probability that all servers are busy stays non-degenerate (§4.2, Theorem 2 and Corollary 2). "Plainly, if the relative batch size doubles, Theorem 2 and Corollary 2 show that the queue’s staffing level should precisely double as well. This shows the lack of an economy of scale" (§4.2). This is an asymptotic model result, not a measurement. ^f2
- **Low utilization yet waiting.** In simulations with the effective arrival rate fixed at 100,000, utilization across six arrival patterns was "99.7%, 99.0%, 96.9%, 90.9%, 76.0%, and 50%". The large-batch case "is idle as often as it is utilized" yet still has non-trivial waiting (§6, Figure 3). ^f3
- **Two service targets.** The authors distinguish "the probability that all customers in an arriving batch must wait" from "the probability that some customers in the batch wait" (§6). These coincide asymptotically in the batch-and-rate regime (Proposition 2) but not in the large-batch regime. ^f4
- **Gaussian rules understaff.** If the true setting is the large-batch regime, then with Gaussian-based staffing "not only is the waiting higher under Gaussian-based prescription, it does not improve at the same rate as the storage-based staffing when the target exceedance probability decreases" (§6, Figure 4). ^f5
- **Case study.** NYC Test & Trace "conducted Covid-19 case investigations for over 940,000 people during these 74 weeks in the data" (1 June 2020 to 31 October 2021). The authors describe the case study as illustrative: "This example is meant to illustrate" (§1.1, §7). The data are repeated from Blaney et al. (2022). ^f6

## Views

- **Daw, Hampshire and Pender: batches are "dangerous and deceptive."** "The top-level takeaway is that the safety staffing must be square root in the arrival rate but linear in the batch size (Theorems 2 and 4)". The tail of demand under batches is also heavier, so the staffing coefficient must be larger as well (§1.1). ^v1
- **The authors: standard guidance can hide understaffing.** "If the staffing is set according to batch-and-rate or peakedness approximation guidance, but the service setting actually more closely aligns with large batch regime, then managers may find the operation to be critically understaffed and doomed to under-perform, particularly if the some-wait target is the true performance metric" (§6). ^v2
- **The authors: wider applications.** They suggest the lessons extend to port backlogs, computing systems and mass-casualty events: "we can also recognize near-batch or burst structures in the arrival patterns for mass casualty events" (§8). This is offered as speculation, not tested. ^v3

## Summary

Standard call-centre staffing assumes customers arrive one at a time at a high rate. Under that assumption, the "square root" safety-staffing rule gives economies of scale. This paper asks what happens when requests arrive in simultaneous batches.

The authors prove a large-batch limit in which the queue converges to a storage process rather than to a Gaussian. The consequences are twofold. First, safety staffing must scale linearly with batch size, so there is no economy of scale. Second, the demand distribution has a heavier tail than Gaussian methods assume, so staffing rules calibrated on normal approximations understaff. The signature of this regime is a system that looks under-utilized on average yet still makes many customers wait. The authors also show that "all of a batch waits" and "some of a batch waits" are different targets that standard approximations treat as the same.

The worked example is contact tracing in New York City. Positive cases arrived in daily batches because tests were processed in batches. The authors' simulations suggest that the city's decision to staff well above national guidance cut waiting substantially, and that smoothing the case pipeline would have helped further.

The paper's relevance is that the first version was written about remote support centres for driverless vehicles. A common-cause event (a road closure, a sensor-confusing weather front, a network outage that strands many vehicles at once) produces exactly this kind of batch of assistance requests. Fleet-wide average utilization of remote assistants would then say little about the probability that a stranded vehicle waits. The paper supplies a method, not an operator-to-vehicle ratio. Applying it would need real arrival correlations, service times and triage rules, none of which it provides for vehicles.

## Key numbers

- Four arXiv versions: v1 on 30 July 2019, v4 on 29 May 2023 (arXiv listing).
- Figure 3 (§6): effective arrival rate fixed at 100,000. Staffing runs from 100,316 servers for single arrivals to 200,000 when the batch size is 100,000, and utilization falls from 99.7% to 50%.
- The NYC case covers over 940,000 people across 74 weeks (§7). Figure 8 uses a fixed staffing of 937 tracers, "the true level".
- At the outbreak, the lower end of national guidance was "roughly 50 times the staff on hand" (§2.3, repeating Ruebush et al. 2021).

## Methods and limits

- **Asymptotic results.** The main results hold as batch size grows to infinity. Finite-system behaviour is shown by simulation.
- **Independent service times.** The main model assumes i.i.d. service times. An appendix (not read) explores correlated service within batches.
- **Queue metric only.** The staffing target is an exceedance probability (all servers busy), not response time to a safety-critical event or outcome success.
- **Illustrative case study.** The case study is contact tracing, which the authors call illustrative. No vehicle or robot data appear in v4.
- **No peer-reviewed version checked.** The paper is an unrefereed preprint as read.
