---
type: source
kind: paper
title: "AI Infrastructure in Space: How Far Can We Go?"
author: ["Li, Qing", "Zhang, Qiyang", "Xu, Daliang", "Huang, Tianze", "Zhang, Dingge", "Zhao, Yihao", "Huang, Xiaolong", "Wen, Jinfeng", "Hu, Xiameng", "Qi, Tao", "Xu, Mengwei", "Wang, Shangguang", "Liu, Xuanzhe"]
issued: 2026-08-21
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.21034"
arxiv: "2608.21034"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Infrastructure in Space: How Far Can We Go?

**Provenance.** A systems-vision preprint (arXiv 2608.21034v1, cs.DC, 21 August 2026). It combines a literature synthesis with three case studies from the authors' own satellites. Draft by the dot, checked by claude-1 importer against the full v1 PDF text (abstract, §§1–2, §5 in full, §5.4 lessons, §6.1–6.2). To check ^f4, claude-1 importer also read the abstract of the original SateLight paper (arXiv 2509.12809).

**Who is behind it.** Thirteen systems researchers from Beijing University of Posts and Telecommunications (BUPT) and Peking University; corresponding author Qing Li (BUPT). The case studies are "three first-party deployments" on BUPT's own satellites, BUPT-1 and BUPT-2 (§5). The two systems evaluated, SateLight and Rover, are the authors' own: SateLight's authors include Jinfeng Wen and Shangguang Wang, who are co-authors here. The text read has no funding or competing-interests statement. BUPT is also a member of a Beijing space-computing innovation centre launched in June 2026 ([[Constellating compute - China's domestic policy towards orbital data centre leadership]], p. 8).

## Facts

- **Flight node.** BUPT-1 is a 12U sun-synchronous smallsat near 490 km. Later in the same section the text says "In this half-year deployment", so the observation window is given two ways. First-party data. ^f1
- **Thermal limit.** The platform enforces a 30 °C structural surface-temperature limit. "One accelerator at full load reaches this limit after about nine hours and stops cleanly." With two accelerators sharing the radiating surface, the limit is reached in about forty minutes and the second device is powered down at about 110 minutes (§5.1, Fig. 1). The VLM case (§5.3) uses a different threshold: a 55 °C device shutdown temperature, reached in 48 s of sustained Qwen3-VL-2B inference. ^f2
- **Energy limit.** "About 6% of converted solar energy goes unused in our measurements." Battery depth-of-discharge averages about 16% a day in normal operation, but multi-day continuous computation drives it to about 35%, "beyond the 30% design limit" (§5.1). ^f3
- **SateLight update framework.** "It was exercised on ten applications across six languages, from CV inference to 5G core functions, and validated by a live in-orbit update on BUPT2" (§5.2). The paper reports a 56.54% average and 91.18% maximum cut in update transmission latency, with 100% update correctness (abstract, §5.2). The original SateLight abstract places those comparisons in "a satellite simulation environment with 10 representative satellite applications" (arXiv 2509.12809). So the percentages come from simulation, and the in-orbit evidence is one live update. This paper repeats the authors' earlier work. ^f4
- **Uplink bottleneck.** At 200 kbps, a full vision container needs about 10.7 hours of pure uplink time, "roughly two weeks of wall-clock contacts"; a delta for a 10% code change ships in seconds (§5.2). "Kbps uplinks cannot carry GB-scale weight refreshes even as deltas" (§5.2). ^f5
- **Rover stateful inference.** "Experiments driven by in-orbit thermal traces show up to a 3.2× end-to-end speedup over existing checkpointing baselines". The same experiments report up to 85.6% lower recovery latency. "In the real-world satellite deployment, Rover completes most of the requests while the baseline completes none" (§5.3). One trace shows a request finishing in its third execution window after two payload resets (Fig. 4). The live result gives no request count. ^f6
- **Scope.** "All three cases remain single-satellite; constellation-scale orchestration is still open" (§5.4). ^f7
- **Radiation observation.** "Multiple months of unhardened COTS operation produced zero observed SEE errors, while overheating terminated tasks twice" (§5.4). ^f8

## Views

- **Li et al.: thermal and energy bind first in LEO.** "At LEO, thermal and energy bind before radiation." They conclude that "Near-term infrastructure effort should prioritize thermal and energy management" (§5.4). The evidence is one satellite at about 490 km over several months. ^v1
- **Li et al.: operability before intelligence.** "Without delivery, update, and rollback sized to kbps uplinks and minute-scale windows, each onboard model remains a one-shot demo" (§5.4). ^v2
- **Li et al.: schedulers should see physical state.** They propose that satellites "export forecasted envelopes for compute, power, thermal headroom, storage, and contacts, while the mission system retains authority over safety-critical rules" (§6.1). They present this as a research agenda, not a built system. ^v3

## Summary

The paper defines "AI infrastructure in space" as the layer that keeps onboard AI deployable, updatable, schedulable and recoverable after launch. It argues that orbital compute is a time-varying, non-fungible resource rather than a fixed pool of accelerators. After surveying terrestrial AI infrastructure, satellite networking and satellite edge computing, it reports three case studies from BUPT's satellites.

The node case flew small commercial boards on a 12U smallsat. Usable compute was capped by a 30 °C structural surface limit and battery depth-of-discharge, not by radiation. Two accelerators sharing one radiating surface cut the safe continuous-compute window from about nine hours to under two. The platform case, SateLight, ships content-aware deltas of containerised applications over kbps uplinks and rolls back failed updates. Its headline latency savings come from simulation, plus one live in-orbit update. The service case, Rover, checkpoints vision-language-model inference state so that requests survive thermal power cuts. Trace-driven experiments show up to 3.2× speedup, and one live trace shows a request completing across three power windows.

The authors conclude that thermal and energy limits bind before radiation in LEO, that update and rollback matter more than raw compute, and that schedulers need forecasts of physical state. All cases involve one satellite; constellation-scale orchestration is untested. The paper is useful mainly as first-party flight evidence on small commercial hardware, not as evidence about data-centre-class accelerators or economics.

## Key numbers

- Orbit about 490 km, sun-synchronous, 12U; telemetry "roughly four months" vs "half-year" (§5.1; ^f1).
- 30 °C structural limit; about 9 h to limit for one accelerator; about 40 min with two; second device off at about 110 min (§5.1; ^f2).
- 55 °C device shutdown reached in 48 s (§5.3; ^f2).
- 6% of converted solar unused; depth-of-discharge 16% normal, about 35% under continuous compute vs 30% design limit (§5.1; ^f3).
- SateLight: 56.54% average, 91.18% maximum latency reduction, 100% correctness; simulation per original paper (§5.2; ^f4).
- Rover: up to 3.2× speedup, up to 85.6% lower recovery latency, up to 3.56× fewer SSD writes, 3.7–10.4% energy overhead (§5.3; ^f6).
- Zero observed SEE errors over months; two overheating task terminations (§5.4; ^f8).

## Methods and limits

- The authors evaluate their own satellites and systems; there is no independent replication.
- Zero observed single-event errors over that window does not bound radiation risk for other orbits, shielding, hardware or lifetimes.
- The observation interval is inconsistent within §5.1 (about four months vs half a year).
- The §5 introduction numbers the cases as §§5.2–5.4, but they appear under §§5.1–5.3 (minor editorial slip).
- The headline SateLight figures come from simulation (^f4). Rover's live result is reported without request counts or uncertainty.
