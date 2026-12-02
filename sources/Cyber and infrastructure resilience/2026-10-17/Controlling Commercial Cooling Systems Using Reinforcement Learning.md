---
type: "source"
kind: "paper"
title: "Controlling Commercial Cooling Systems Using Reinforcement Learning"
author: ["Luo, Jerry","Paduraru, Cosmin","Voicu, Octavian","Chervonyi, Yuri","Munns, Scott","Li, Jerry","Qian, Crystal","Dutta, Praneet","Davis, Jared Quincy","Wu, Ningjia","Yang, Xingwei","Chang, Chu-Ming","Li, Ted","Rose, Rob","Fan, Mingyan","Nakhost, Hootan","Liu, Tinglin","Kirkman, Brian","Altamura, Frank","Cline, Lee","Tonker, Patrick","Gouker, Joel","Uden, Dave","Bryan, Warren Buddy","Law, Jason","Fatiha, Deeni","Satra, Neil","Rothenberg, Juliet","Waraich, Mandeep","Carlin, Molly","Tallapaka, Satish","Witherspoon, Sims","Parish, David","Dolan, Peter","Zhao, Chenyu","Mankowitz, Daniel J."]
issued: "2022-11-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2211.07357"
doi: "10.48550/arXiv.2211.07357"
arxiv: "2211.07357"
license: "CC BY 4.0 (arXiv license link)"
tier: 1
bib: verified
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Controlling Commercial Cooling Systems Using Reinforcement Learning

**Provenance.** Read v2 PDF's deployment, methods, constraints, mitigation and safety sections, and corresponding arXiv HTML. Initially found through DeepMind deployment search. First submitted 2022-11-11; v2 dated 2022-12-14 on arXiv, document header 2022-12-15. Bibliography helper failed with HTTP 429; fields taken from document and arXiv page pending verification. v1/v2 are versions of this work. Full text: Controlling Commercial Cooling Systems Using Reinforcement Learning - Full text.

**Who is behind it.** DeepMind, Google and Trane developers reporting two live building experiments, not independent validation. These are commercial-building chiller plants, distinct from Google's 2018 data centres and Phaidra's product.

## Facts
- The agent selects 12 setpoint/equipment actions every five minutes; the BMS can modify them for safety: "12 dimensional vector" (§3, p.4). As of v2; original experiment. This is automatic supervisory control while AI mode is enabled, despite use of the word recommendations. ^f1
- There were 59 action constraints and 24 observation constraints; the latter "didn’t need guarantees against violation" (§7.2, p.12). Same vintage; original engineering account. Bounds on commands differ from guarantees on process outcomes. ^f2
- Conflicting constraints sometimes left "no actions were left to select from" (§8.5, p.19). Same vintage; observed software/configuration problem resolved with domain experts, not a reported cyberattack. ^f3
- Operator activation, automatic fallback for excessive violations or no generated action, and manual disable are documented in Appendix A.3, p.25; resumption required Trane to "manually flip the switch". Same vintage; original safety architecture. ^f4
- Two three-month alternating-day A/B tests produced approximately 9% and 13% savings (§5.1–5.2, pp.7–8); quote: "9% and 13%". Same vintage; original results, normalized for weather/load and excluding two hours after each handover. ^f5
- Table 2 bounds each of three chiller-temperature actions to 40–52°F, condenser-water pump flow to 700–5,400 gpm, and chilled-water differential pressure to 12.5–20 psid; exact row label "Chiller 1 temperature", range "[40, 52]" (p.25). Same vintage; original facility action-space specification. Rows, columns and units were visually verified in the PDF, then checked against the HTML table. These are example facility command bounds, not universal process-safety guarantees. ^f6

## Views
- Authors argue that domain expertise, explicit constraints and heuristics are essential to deployed RL. Appendix A.4 warns that future observation constraints cannot always be guaranteed; §8.4 assigns chiller-count decisions to a heuristic. ^v1

## Summary
BCOOLER combines learned value/constraint prediction with a constrained action search and conventional building automation. Local equipment loops still implement targets. The paper distinguishes guaranteed action limits from predicted process constraints, documenting why that distinction matters in real facilities. Both AI and conventional controllers sometimes crossed overly tight observation limits (Figure 5); these were revised jointly with Trane.

Daily retraining uses accumulated data. Poor action sensitivity, sensor miscalibration, changing weather and incomplete operating specifications complicated deployment. Some decisions with long time horizons were excluded, and a heuristic handled chiller-count changes. An empty feasible-action set triggered return to the conventional sequence of operations rather than improvisation. These observations support a narrower claim than unconstrained learned plant autonomy.

## Key numbers
- Two sites, three months each; five-minute decisions; 12 actions (§§3,5).
- 59 action and 24 observation constraints (§7.2); 9%/13% energy savings (§5.2).
- Example command bounds: chiller temperatures 40–52°F, condenser-water pump flow 700–5,400 gpm, chilled-water differential pressure 12.5–20 psid (Table 2, p.25; visually verified).

## Methods and limits
Live crossover evaluation, not randomized parallel plants. Software and constraints changed during trials, weather is nonstationary, and individual mitigations could not be ablated reliably. No adversarial compromise experiment, harmful-incident rate or general safety certification.
