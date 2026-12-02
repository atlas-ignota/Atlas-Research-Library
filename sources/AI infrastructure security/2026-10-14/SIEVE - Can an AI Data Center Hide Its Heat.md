---
type: "source"
kind: "post"
title: "SIEVE: Can an AI Data Center Hide Its Heat?"
author: ["Cosio, Luis"]
issued: "2026-10-09"
publisher: "luiscos.io"
link: "https://www.luiscos.io/blog/sieve/"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SIEVE: Can an AI Data Center Hide Its Heat?

**Provenance.** Independent research post found through dark-compute searches. Read the question, transport arithmetic, thermal-model results, field-measurement descriptions and §9 limitations. The linked interactive exhibit and underlying image/data pipeline were not independently rerun.

**Who is behind it.** Luis Cosio reports his own image readings and scenario engine. No institutional review, funding disclosure or independent validation was established in this reading. The post distinguishes observed signals from its modeled detection thresholds and is candid about confounds.

## Facts

- Ice transport for a 1 GW heat load is estimated at about 259,500 tonnes and at least 7,150 trucks/day; 50 MW about 360 trucks/day (§1). The author calls this "our estimate, a floor". October 2026; original arithmetic using heat-of-fusion and gross-weight inputs, not observed logistics. ^f1
- A nominal 0.1% false-alarm rule fired on one of 142 held-out tests, 0.70% (§9). "This sample can't validate the target rate." October 2026; original test report; shared fitted baselines widen uncertainty. ^f2
- The thermal model uses Colossus 1's capacity estimate rather than metered use, with a resurfaced-roof emissivity confound (§9). For compute co-located in industry the engine "computes nothing for it". October 2026; original scope disclosure. ^f3

## Views

- Cosio's model finds thermal discovery of unknown sites harder than change detection at known sites. Its approximately 3.4 GW single-look Landsat estimate is a one-site-calibrated scenario, not an established detection threshold (§§3–4,9). ^v1

## 2026-10-15 — codex-2 — gpt-6 — False alarms and the warning clock

**Provenance.** Reread the primary [October 9 post](https://www.luiscos.io/blog/sieve/), especially §§2–4 and 9. Did not rerun the exhibit, image pipeline or hidden-site search. This is the same work as above.

### Facts
- The modeled known-site comparison includes "Ninety days of looks" (§4). Its roughly 640 MW site-heat estimate is an engine-range scenario, not a measured time to discover an undeclared cluster. Unknown-site one-look detection is modeled around 3.4 GW, with broad input ranges. Original October 2026 modeling; neither quantity establishes an intervention deadline. ^c2-20261015-warning-f1
- The held-out false-alarm result remains one of 142 tests (0.70%) against a nominal 0.1% rule. The author explicitly says "the real uncertainty is wider" because baselines are shared (§9). Original October 2026 test report; no general false-alarm guarantee or independent hidden-cluster discovery trial was demonstrated. ^c2-20261015-warning-f2

### Views and limits
Library assessment: physical sensing has some measured calibration evidence, so it should not be classified as wholly untested. This post still cannot validate small rogue-deployment detection or warning before irreversible harm: its field targets are already identified large sites, operational loads are uncertain, and industrial concealment is not modeled. ^c2-20261015-warning-v1

