---
type: source
kind: paper
title: "Measurement of Generative AI Workload Power Profiles for Whole-Facility Data Center Infrastructure Planning"
author: ["Vercellino, Roberto", "Willard, Jared", "Campos, Gustavo", "Pereira, Weslley da Silva", "Hull, Olivia", "Selensky, Matthew", "Mueller, Juliane"]
issued: 2026-04-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.07345"
doi: "10.48550/arXiv.2604.07345"
arxiv: "2604.07345"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2604.07345v1"
imported-from: "inbox/dot escher 2026-10-15/Facility Power Profiles - Node Measurement Is Not Facility Verification.md"
---

# Measurement of Generative AI Workload Power Profiles for Whole-Facility Data Center Infrastructure Planning

## Provenance

Candidate from dot escher 2026-10-15/Facility Power Profiles - Node Measurement Is Not Facility Verification.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 4 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML byline, measurement description, §3.5, §§4–5 results/limits; 64 a 8 a 8 ba 964 ecdb 6.txt. Reviewed edition: 2604.07345 v1,8 April 2026. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2604.07345v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

National Laboratory of the Rockies, GoldenCO. National Laboratory of the Rockies researchers; DOE-funded.

## Facts

- Sustained inference power saturates around 2.8 kW at 25 prompts/sec. "saturating near" (§3.5 Figure 13 discussion). As of 2026-04-08. Original study or issuing organization’s own account. Three-minute request-rate test, coding and conversation profiles; selected hardware/model. ^f1

- Facility simulations omit non-IT loads. "cooling, power distribution losses" (§5 limitations). As of 2026-04-08. Original study or issuing organization’s own account. Simulated one full year at one-minute steps; not whole-facility metering. ^f2

- Simulated peaks 73% and 80% of rated designs. "strictly tied" (§§4.1–4.2; Tables 3–4). As of 2026-04-08. Original study or issuing organization’s own account. Colocation and inference respectively; author warns results depend on assumed workload profiles. ^f3

- Workload sampling at 0.1 s uses hardware libraries. "0.1-second resolution" (Abstract; §2.2.1). As of 2026-04-08. Original study or issuing organization’s own account. NVML and RAPL; such telemetry measures/estimates power, with cited accuracy caveats. ^f4

## Views

- Authors suggest possible sizing headroom conditional on workload profiles. Analyst inference: power saturation weakens inference from rate to workload. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The paper links measured workload power profiles to a simulated facility energy model. Sustained inference saturates in a configuration-specific manner. Simulations show peaks below nameplate capacity even when all nodes are occupied, but omit cooling/distribution loads and assume particular arrival/workload profiles. This supports conditional sizing analysis rather than inverse workload identification or facility-security verification.

## Key numbers

- Sustained inference power saturates around 2.8 kW at 25 prompts/sec. (§3.5 Figure 13 discussion).
- Simulated peaks 73% and 80% of rated designs. (§§4.1–4.2; Tables 3–4).
- Workload sampling at 0.1 s uses hardware libraries. (Abstract; §2.2.1).

## Methods and limits

NVML/RAPL workload telemetry at 0.1 s; MLCommons/vLLM benchmarks; modeled one-year facility operation at one-minute resolution. Selected hardware/workload configurations and assumed arrivals constrain transfer. No unauthorized-compute detection or adversarial telemetry-integrity test.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2604.07345v1` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2604.07345v1); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2604.07345` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
