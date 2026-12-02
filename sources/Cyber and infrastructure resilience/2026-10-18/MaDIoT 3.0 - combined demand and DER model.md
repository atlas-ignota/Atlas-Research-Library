---
type: "source"
kind: "paper"
title: "MaDIoT 3.0: Assessment of Attacks to Distributed Energy Resources and Demand in a Power System"
author: ["Rodríguez-Pérez, Néstor","Matanza, Javier","Sigrist, Lukas","Rueda Torres, José","López, Gregorio"]
issued: "2025"
publisher: "IEEE Open Access Journal of Power and Energy"
doi: "10.1109/oajpe.2025.3595631"
link: "https://doi.org/10.1109/OAJPE.2025.3595631"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability", "Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MaDIoT 3.0: Assessment of Attacks to Distributed Energy Resources and Demand in a Power System

**Provenance.** Found through forward searches on MaDIoT; read the published [RESPONSE project PDF](https://h2020response.eu/wp-content/uploads/2025/08/MaDIoT_3.0_Assessment_of_Attacks_to_Distributed_Energy_Resources_and_Demand_in_a_Power_System.pdf), pp.552-560, especially scenario definitions, success definition and narrative results. DOI helper matched. Numerical results below come from prose, not flattened tables.

**Who is behind it.** Comillas power-system/cybersecurity researchers with a Delft coauthor. EU eFORT (101075665) and RESPONSE (957751) funding. Original simulation; the authors propose the combined attack and evaluate it themselves. Device compromise and command-and-control malware are assumed, not demonstrated.

## Facts

- The PST-16 benchmark is "66 buses with a total base load of 15565 MW"; its import-dependent area C carries 7,465 MW (§II-A, p.553). Original model specification, 2025: this is a simplified European analogue, not the actual European interconnected grid. ^f1
- An attack succeeds if "any loads have been disconnected" by specified protections, or generators disconnect on overfrequency (§II-C, pp.554-555). This definition includes a minor protective trip; success ratio is not blackout probability. Original metric, 2025. ^f2
- Each assumed bot adds 3 kW; the demand-only 3C1500_0 scenario therefore activates 500,000 bots for a nominal 1,500 MW increase, about 9.64% of the 15,565 MW system base (calculation), concentrated at three nodes (§§II-D/E, pp.555-556; §III-A, p.557). The authors warn that "the effective one in the simulation will depend on the behaviour of voltages" (p.556), because loads have constant impedance. Original model, 2025; nominal MW is not realized power at depressed voltage. ^f3
- For the demand-only scenario with DER present, the most impactful run sheds 600 MW at about 16 seconds and ends with net demand 188 MW below its starting level (§III-A, p.558): "the systems ends up with 188 MW less demand than before the attack". These are protective disconnection and final net change, respectively, not the same metric. Original simulation, 2025. ^f4
- Holding nominal demand attack at 1,500 MW but spreading it over six nodes changes protection-trigger success from 12.5% to 0% (§III-B, p.560): "attacking demand in six nodes dilutes the success ratio to 0%". The combined six-node case adds disconnection of all 546.5 MW DER: nominal adverse shift 2,046.5 MW, about 13.15% of base (calculation). Its highest-impact run disconnects 2.85 GW generation and 2.29 GW load (§III-B, p.560). Original simulations, 2025; fractions are across selected simulated cases. ^f5

## Views

- Rodríguez-Pérez and colleagues conclude that concentrated compromised demand mattered more than DER disconnection in this particular model; the DER additions initially improved bus voltages and reduced demand-attack impact. The mechanism and comparisons support a conditional model result, not a general claim that PV makes grids safer against attacks (abstract; §§III-A/B). ^v1

## Summary

This study tests simultaneous consumer-load increases and distributed-PV disconnections, keeping their contributions separate. It is useful for consumer-load research because nominally similar aggregate imbalances produce different voltage effects depending on how concentrated the attacked load is. The detailed system includes voltage protections, underfrequency load shedding and overfrequency generator rejection.

In the studied operating point, adding distributed PV raises initial voltages. Demand-only attacks therefore perform less well than in the authors' earlier no-DER comparison, despite the reduction in synchronous generation. More dispersed demand switching also has less effect. A larger combined attack can nevertheless produce considerable protective disconnections. These results qualify any assumption that MW, bot count or inertia alone predicts attack consequences.

The reported success metric is deliberately broad: any qualifying protective operation counts. Read it together with actual disconnected load and generator amounts, time traces, and the nominal-versus-realized power caveat. The study does not show how to obtain a device fleet, that a real European operator would have these settings, or that the disconnected equipment is damaged.

## Key numbers

- Base 15,565 MW; area C 7,465 MW: f1.
- Demand-only attack nominal 1,500 MW / 500,000 assumed 3 kW bots; six-node combined nominal 2,046.5 MW: f3/f5. Percentages calculated against total base, not area C.
- Worst combined-case protective losses 2,850 MW generation and 2,290 MW load: f5; these are not the net initial attack magnitude.

## Methods and limits

PowerFactory simulations with randomized bus selection, roughly 600 cases per scenario (fewer combinations in A/B); constant-impedance loads and simplified static DER with constant reactive power. No real-time dispatch/parameter knowledge is assumed, but prior fleet compromise is. Secondary control is absent in the analysed post-attack trace (p.558). Tables were not used for unsupported cell-level claims. No field experiment or restoration-duration estimate.
