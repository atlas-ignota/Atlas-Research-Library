---
type: source
kind: paper
title: "Beyond safety drivers: Applying air traffic control principles to support the deployment of driverless vehicles"
author: ["Hampshire, Robert C.", "Bao, Shan", "Lasecki, Walter S.", "Daw, Andrew", "Pender, Jamol"]
issued: 2020-05-21
publisher: "PLOS ONE"
link: "http://dx.doi.org/10.1371/journal.pone.0232837"
doi: "10.1371/journal.pone.0232837"
accessed: 2026-10-12
license: "CC BY 4.0"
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

# Beyond safety drivers: Applying air traffic control principles to support the deployment of driverless vehicles

**Provenance.**
- A peer-reviewed article in *PLOS ONE* 15(5): e0232837. Received 14 February 2020, accepted 22 April 2020, published 21 May 2020 (editor Yanyong Guo).
- The same three queueing authors had posted a related preprint, whose v1 was titled "Beyond Safety Drivers: Staffing a Teleoperations System for Autonomous Vehicles" and is now [[How to Staff When Customers Arrive in Batches]].
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full article HTML with `fetch-source`: all sections, plus the funding and competing-interests statements. Equations and Tables 1–2 are images and were not read.
- All four of the draft's quotes held.
- The dot also flagged an error in the paper's account of the 2018 Uber crash. The importer checked that correction against NTSB's investigation page HWY18MH010, read with `fetch-source`. The NTSB news release the paper cites (NR20180524) no longer returned the release text when fetched. The dot's reference to a preliminary-report docket document was not checked and is left out.

**Who is behind it.**
- The authors, all at the University of Michigan or Cornell:
  - Robert C. Hampshire: Ford School of Public Policy and Transportation Research Institute (UMTRI), University of Michigan.
  - Shan Bao: UMTRI and Industrial and Manufacturing Systems Engineering, University of Michigan–Dearborn.
  - Walter S. Lasecki: Computer Science and Engineering, University of Michigan.
  - Andrew Daw and Jamol Pender: Operations Research and Information Engineering, Cornell.
- Funding: "This work is sponsored by the U.S. Department of Transportation Center for Connected and Automated Vehicles (CCAT), based at the University of Michigan’s Transportation Research Institute." Competing interests: "The authors have declared that no competing interests exist."
- The article is advocacy for a nationwide teleoperations system. Its proposed fast crowd-input method builds on the team's own prior work (ref. 9, Lasecki's "Bolt" system), so it partly promotes the authors' research programme.
- Figure 1 shows a startup's teleoperations platform (Designated Driver).
- Its claim that such a system "has potential to be an order of magnitude safer" is not supported by data in the paper.

## Facts

- **Scenario assumptions.** "All of the numerical results are based on a scenario with 10 percent penetration rate of driverless vehicles, 1 disengagement per 11,000 miles, and a 10-minute average service time per disengagement" (Materials and methods).
  - Demand comes from the 2017 National Household Travel Survey for the 52 metropolitan areas with over 1 million people.
  - The disengagement rate is "The lowest reported disengagement rate", taken from 2018 California self-reports (Results).
  - The paper repeats these data; it does not measure remote-assistance requests. ^f1
- **Headline arithmetic.** "one agent is needed for approximately every 200 million miles driven annually". "The average American drives 13,476 miles each year. Thus one remote driver could replace approximately 14,840 drivers if each disengagement task is assigned to a remote driver" (Results). This is a ratio of miles, not a count of vehicles watched at once. Because deployments may assign several remote drivers per disengagement, "these estimates for the number of remote drivers are a lower bound" (Results). ^f2
- **Peak load.** At 10% penetration, "6.25 million disengagements might occur during peak hours each year, or roughly 17,000 disengagements during the busiest hour each day" (Results). ^f3
- **Arrival assumptions.** The baseline assumes requests are "driven by a stationary Poisson process with rate λ" (Blocking model perspective). The authors acknowledge clustering: "Imagine a fallen tree blocking the road ... arrivals might tend to cluster during events". They handle it with Gaussian approximations at peakedness values of 0.25–4, and conclude that "if the variance of disengagement interarrival times is high, then a larger number of remote drivers is needed" (Calculating staffing levels from data). ^f4
- **Service targets.** Table 2 compares four targets (Calculating staffing levels from data):
  - Erlang-B blocking probability of 0.001;
  - Erlang-C delay probability of 0.001;
  - conditional mean wait, with "a target wait of 20 s";
  - excessive wait, with 0.1% of waits over 60 s.

  The paper reports that "most of the queueing models suggest staffing a similar number of remote drivers". None of the targets measures collision risk or whether the request was resolved. ^f5
- **Error in the Uber account.** The Introduction states: "Only 1.3 seconds before impact, the vehicle engaged emergency braking." NTSB's investigation page for HWY18MH010 says otherwise: "The system design precluded activation of emergency braking for collision mitigation, relying instead on the operator’s intervention". It also says "The ADS detected the pedestrian 5.6 seconds before impact", where the paper has 6 seconds. NTSB dates the crash 3/18/2018. ^f6
- **Latency evidence is laboratory-only.** The paper cites "Responses in < 0.3 s ... by combining reinforcement learning with crowd feedback" (ref. 9). It also says "With video-based remote control latencies as low as 100 ms, total latency for control can be under 0.5 s". The authors add that "The remaining challenge is to scale up from laboratory settings (simple, fully controlled problems) to real-world settings with massive state spaces" (Discussion: Human-assisted AI). ^f7

## Views

- **Hampshire et al.: build a nationwide remote monitoring system.** Such a system "could increase safety dramatically, speed these vehicles’ deployment, and provide employment", and "has potential to be an order of magnitude safer than today’s ground transportation system" (Abstract). No quantified support is given for the safety claim. ^v1
- **The authors: standardize and interoperate.** "A comprehensive nationwide interoperability standard and procedure should be established for the remote monitoring and operation of driverless vehicles" (Abstract). Company-run centres "would likely lead to balkanized teleoperations systems that do not talk to each other" and would need more staff because of smaller scale (System operations and industrial organization). An air-traffic-control-like public model with regional handoffs is their alternative. ^v2
- **The authors: remote driving cannot handle sudden events.** In critical settings, "asking a remote human driver to step in is not viable due to the latency period required for a driver to perceive/understand the context of a scenario and react, as well as the network latency". Hence their proposal for predicted, pre-cached human responses (Introduction; Discussion). ^v3
- **The authors: license remote drivers.** They expect the job to be as demanding as air traffic control. "The findings of the human factors research should inform a licensing standard for remote drivers" (The human element). ^v4

## Summary

The article argues that driverless vehicles will need human backup for "edge cases" and that this backup should be organized like air traffic control: pooled, regionally coordinated and standardized nationally. It has two parts.

The first is a staffing estimate. Using 2017 US travel data, the best 2018 California disengagement rate, a 10% driverless share and 10-minute service times, the authors size a remote-driver pool with standard Erlang queueing models. They conclude that one remote agent is needed per roughly 200 million annual vehicle-miles, equivalent to replacing about 14,840 ordinary drivers. The staffing barely changes across blocking and delay criteria. It rises if requests arrive in bursts, which the authors model only through a peakedness approximation.

The second part is a vision. It combines predictive, crowd-sourced human input that is cached on the vehicle, human-factors research and licensing for remote drivers, and a choice between company-run centres and a public air-traffic-control-style system.

The paper is the origin of a widely repeated pooling ratio. That ratio's denominator is miles, not concurrently supervised vehicles, and its inputs (self-reported disengagements, an assumed 10-minute service time, Poisson arrivals) are not measurements of real remote-assistance demand. Correlated failures, such as a network outage or a region-wide hazard, are discussed only as clustering. The authors' own later preprint ([[How to Staff When Customers Arrive in Batches]]) shows that such batches can need far more staff than Gaussian rules suggest. The predictive crowd-input idea had been shown only in laboratory tasks. The paper's account of the Uber crash, its motivating example, misstates NTSB's findings.

## Key numbers

- 2.1 trillion passenger miles driven in the US in 2017 (Results, repeating the NHTS).
- 1 disengagement per 11,000 miles, the lowest reported in 2018 California reports (Results).
- 6.25 million peak-hour disengagements per year, about 17,000 in the busiest hour (Results).
- 1 remote agent per about 200 million annual miles, so 1 remote driver per about 14,840 drivers at 13,476 miles each (Results).
- Scenario: 10% penetration and a 10-minute mean service time (Materials and methods).
- Targets: blocking or delay probability of 0.001, a 20-second conditional mean wait, and 0.1% of waits over 60 seconds (Calculating staffing levels from data).
- Latency: crowd responses under 0.3 s; group help in about 350 ms; video control latency as low as 100 ms; total under 0.5 s (Discussion; laboratory figures).

## Methods and limits

- **Inputs are not demand measurements.** Self-reported disengagement rates from one year of testing stand in for remote-assistance requests, and the service time is assumed, not measured.
- **The ratio counts miles.** The 14,840 figure divides annual miles; it is not a concurrent operator-to-vehicle ratio.
- **Simplified arrival model.** The baseline is a stationary Poisson process. Bursts enter only through a peakedness parameter, and correlated outages of the network or the support centre are not modelled.
- **Queue access is not safety.** The criteria are queue access and waiting; the end-to-end success of an assistance session is not modelled.
- **No field data.** There is no field trial. The predictive crowd method is extrapolated from laboratory work, as the authors acknowledge.
- **Factual error.** The motivating crash account contradicts NTSB (f6).
- **Unread tables.** Tables 1–2 are images and their values were not checked.
