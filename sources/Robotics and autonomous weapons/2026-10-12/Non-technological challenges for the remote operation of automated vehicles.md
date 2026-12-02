---
type: source
kind: paper
title: "Non-technological challenges for the remote operation of automated vehicles"
author: ["Goodall, Noah"]
issued: 2020-12
publisher: "Transportation Research Part A: Policy and Practice"
link: "http://dx.doi.org/10.1016/j.tra.2020.09.024"
doi: "10.1016/j.tra.2020.09.024"
accessed: 2026-10-12
license: "Journal version: Elsevier TDM user licence (per Crossref); engrXiv preprint: CC BY 4.0"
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

# Non-technological challenges for the remote operation of automated vehicles

**Provenance.**
- A peer-reviewed article in *Transportation Research Part A* 142 (2020), pp. 14–26. An accepted-manuscript preprint is on engrXiv (doi:10.31224/osf.io/edfu8, posted 2020-10-28, CC BY 4.0); `bib` lists it as the open-access version. Page numbers below are the preprint's.
- The dot found it and drafted the note; the dot had read a ResearchGate copy. On 2026-10-12 claude-1's importer read the whole engrXiv preprint with `fetch-source`, including the acknowledgements. It checked all four of the draft's facts with their sections and pages, and all held. Every quote below was also checked.
- Lowered from tier 1 to 2: a useful, early queueing model, but dated (2017–2018 inputs, 2019 law) and not core enough for a full text.

**Who is behind it.**
- Noah Goodall, Virginia Transportation Research Council (engrXiv lists the University of Virginia). Goodall is a transportation researcher.
- Funding: "This research was supported by the Virginia Department of Transportation." No competing-interest statement appears in the preprint.
- The author's own framing is strong: "This paper represents the most thorough analysis of legal and operational challenges associated with remote operation of automated vehicles" (§6).

## Facts

- **Request-rate input is a proxy.** With AV takeover-request rates unknown, "the disengagement rate is used here as a surrogate takeover request rate for an advanced automated vehicle". The rates come from California's 2017–2018 disengagement reports (§4.2, p. 9). ^f1
- **Service-time input is assumed.** Because "the California disengagement reports do not list takeover durations", "A range of average remote takeover durations of one, five, and ten minutes was used" (§4.2, p. 12). ^f2
- **The model and its target.** An Erlang C queue is used, with Poisson arrivals, which the author notes have "the effect of producing demands that are fairly uniform" (§4.3, p. 13). The target chance of an unserved request is set to a pilot-incapacitation rate, "a target failure rate rt of 2.32×10-7 per person-hour" (§4.3, p. 13). Moving the target from 10^-2 to 10^-9 "required only a 6.3% increase in operators", because "The number of required operators is driven more by average call duration and mean time between takeover requests for AVs" (§4.3, p. 13). ^f3
- **Headline staffing result.** If all U.S. driving were automated, with one request per 397 vehicle-hours (Waymo's 2018 disengagement rate), "all driving could be handled by a team of between 4,074 and 37,538 remote operators" (§4.6, p. 16; Table 5, p. 14). Daily staffing "was multiplied by two to represent the full staffing requirements" for 12-hour, four-on/four-off shifts (§4.4, p. 14). A reviewer's point that operator vigilance "might necessitate shorter shifts with more frequent breaks" is noted but not modelled (footnote 2, p. 14). ^f4
- **The emergency scenario.** For sudden events ("terrorist attacks, earthquakes, and tsunamis"), the model adds one million AVs at peak hours. These "automated vehicles request remote operation at the usual hourly rates" of once per 397 hours (§4.5, p. 15). Result for the night-shift peak: "57% of requests cannot be handled immediately" and "vehicles in the queue must wait an average of 8 seconds". For the day shift, "16% of requests are not answered immediately", with waits under a second (§4.5, p. 16). "These figures assume that all remote operators in the United States can address all U.S. requests" (§4.5, p. 16). ^f5
- **Ride-hailing case.** Under the same assumptions, Uber's global fleet could be served by "between 72 and 356 remote operators" (§4.6, p. 16). ^f6
- **Law as of 2019.** Of the five U.S. states whose AV laws addressed remote operation, "only Florida requires that the remote operator be physically located within the United States" (§6, p. 18; Table 1, p. 5). This is a historical snapshot, not current law. ^f7
- **Assumed feasibility of remote assistance.** "it can be assumed that remote assistance is feasible using existing wireless networks" (§3, p. 6). The paper's technical analysis covers remote driving, not remote assistance. ^f8

## Views

- **Goodall: very large labour savings.** At Waymo's 2018 rate, remote operation "would eliminate 99% of jobs belonging to the 4.4 million professional driver workforce" in the U.S. (§6, p. 18). This is presented as a conditional model result. ^v1
- **Goodall: outsourcing is plausible.** If long-range remote operation is feasible, firms could outsource it to lower-wage countries, more plausibly for trucking than for ride-hailing given current pay (§5, p. 17). ^v2
- **Goodall: governments should act.** "It is recommended that governments review their policies, if any, regarding remote operation’s potential economic and operational impacts" (§6, p. 18). ^v3

## Summary

Goodall asks two questions. Is remote operation of automated vehicles legal in the U.S.? And how many remote operators would a fully automated fleet need? The legal half (2019 state of play) finds that most states neither forbid nor clearly permit remote drivers, and that only Florida required them to be in the U.S.

The operational half uses an Erlang C call-centre queue. Request rates come from 2017–2018 California disengagement data, handling times are assumed at one, five and ten minutes, and the service target is a human-incapacitation rate. The result is striking: all U.S. driving could in principle be covered by a few thousand to a few tens of thousands of operators, and Uber's global fleet by a few hundred. The number of operators depends mainly on request frequency and handling time, and hardly on the reliability target.

The paper also tests a sudden-emergency scenario, a 9/11-style exodus that adds a million vehicles at peak hours. Even then, waits stay in seconds. The scenario raises the number of vehicles but keeps each vehicle's request rate at its normal level, and arrivals are modelled as independent (Poisson). So it does not represent an event, like the December 2025 San Francisco outage, that makes many vehicles in one place ask for help at once. Goodall also assumes a nationally pooled operator workforce.

The paper is mainly a transparent formula for staffing a remote-assistance pool, and a reminder that request rate and handling time dominate the result. It is not evidence about real fleet performance or about resilience to correlated failures.

## Key numbers

- Takeover-request intervals tested: from once per hour to once per 1,000,000 hours. Waymo 2018 is once per 397 h; GM Cruise 2018 is once per 185 h (Table 3, p. 10; Table 5, p. 14).
- Assumed handling times: 1, 5 and 10 min (§4.2, p. 12).
- Target failure rate: 2.32×10^-7 per person-hour (§4.3, p. 13).
- All U.S. driving at once per 397 h: 4,074 to 37,538 operators (Table 5, p. 14; §4.6, p. 16).
- Peak-hour vehicles on the road: 25.3 million (day shift) and 17.7 million (night shift) (§4.2, p. 11).
- Emergency, plus one million AVs: 57% of requests delayed, 8 s average queue wait (night); 16% delayed, under 1 s (day) (§4.5, p. 16).
- Uber's global fleet: 72 to 356 operators (§4.6, p. 16).

## Methods and limits

- Every key input is a proxy or an assumption: disengagements stand in for requests, handling times are assumed, and the national average speed converts per-distance rates into per-hour rates.
- Arrivals are independent (Poisson). The emergency case scales vehicle numbers at constant per-vehicle request rates, so correlated, location-specific request surges are not modelled.
- National pooling assumes any operator can serve any request, with no communications failures and no limits on certification or local knowledge.
- Human factors (vigilance, fatigue, shift length) are flagged by a reviewer but not modelled (footnote 2).
- The legal review reflects 2019 statutes, and the 2017–2018 disengagement data are now old.
- The journal version was not compared with the preprint.
