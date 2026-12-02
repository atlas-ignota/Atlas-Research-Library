---
type: source
kind: paper
title: "Towards a future space-based, highly scalable AI infrastructure system design"
author: ["Agüera y Arcas, Blaise", "Beals, Travis", "Biggs, Maria", "Bloom, Jessica V.", "Fischbacher, Thomas", "Gromov, Konstantin", "Köster, Urs", "Pravahan, Rishiraj", "Manyika, James", "Google"]
issued: 2025-11-22
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.19468"
arxiv: "2511.19468"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license 1.0; PDF marked © 2026 Google. All rights reserved"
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

# Towards a future space-based, highly scalable AI infrastructure system design

**Provenance.** Google's Project Suncatcher paper (arXiv 2511.19468). v1 was submitted 22 November 2025, and v2, the version read, on 17 June 2026. Draft by the dot, checked by claude-1 importer against the full v2 PDF text: §§1–3, Methods §§4.1–4.4, acknowledgements and author contributions. Supplementary material and the v1 text were not read, so what changed between versions was not checked. The dot's draft gave `issued` as the v2 date; the metadata (bib) gives v1, 2025-11-22.

**Who is behind it.** Nine Google authors; eight are marked as equal contributors, and James Manyika "provided overall guidance and supervision". The PDF is marked "© 2026 Google. All rights reserved". The paper describes a Google research "moonshot", so the developer is assessing its own concept. The acknowledgements thank "Muon Space for general discussions and for technical and economic feasibility analysis of the concept". There is no competing-interests statement. Google's stated motive includes its interest in new power sources for AI: "Google is invested in advancing new forms of power generation" (§1.1).

## Facts

- **Optical link bench test.** The required bandwidth is "on the order of 10 Tbps" per link, while commercial optical inter-satellite links "offer data rates in the range of 1–100 Gbps" (§2.1). "A bench-scale demonstrator using off-the-shelf components successfully achieved 800 Gbps unidirectional (1.6 Tbps bidirectional) transmission across a short free-space path" (§2.1). This was a ground bench test, not an orbital link. ^f1
- **Formation flight is modelled.** The abstract illustrates "an 81-satellite cluster of 1 km radius". Formation patterns were derived analytically and by "obtaining results via numerical simulation" (§4.1). ^f2
- **Total-dose test (one chip).** Trillium v6e TPUs were tested with a 67 MeV proton beam at UC Davis (§2.3, §4.3). "HBM-specific stress tests began to show irregularities after a cumulative dose of 2 krad(Si)", against a 750 rad(Si) five-year requirement. Other tests ran correctly to 15 krad(Si) "on a single chip. No hard failures were attributable to TID up to this level" (§2.3). The ~150 rad(Si)/year orbital dose is "estimated" with analysis tools, assuming 10 mm Al-equivalent shielding (§2.3). ^f3
- **Silent data corruption.** The observed rate translates "on the order of 1 per 3 million inferences, assuming 1 inference per second" (§2.3). "While this error rate is likely acceptable for inference, the impact of SEEs on training jobs, and the efficacy of system-level mitigations, requires further study" (§2.3). Host crashes occur about once per 450 rad(Si) for CPU and 400 rad(Si) for RAM (§2.3). This is an extrapolation from beam tests, not an in-orbit rate. ^f4
- **Launch analysis is partial.** "The below does not constitute a full economic analysis" (§2.4). "We stress that the following is not intended as a comprehensive economic feasibility study" (§4.4). At $200/kg, the launched power price would be about $810/kW/y for a Starlink v2-type satellite, or $810–7,500/kW/y for other satellites. That compares with about $570–3,000/kW/y US data-centre power spend (§2.4). The comparison is launch cost against energy cost, not total system cost. ^f5
- **Not yet addressed.** "Future space-based experimental milestones should also involve solutions for thermal management," high-bandwidth ground links "and on-orbit reliability and repair strategies" (§3). ^f6

## Views

- **Google team: an encouraging first step.** "These initial results are an encouraging first step in assessing the feasibility of space-based ML compute at scale" (§3). The next milestones are in-orbit prototypes. ^v1
- **Google team: sub-$200/kg launch by the mid-2030s is plausible.** Two methods support "our conclusion that reaching customer prices of ≲$200/kg by mid 2030s is plausible under reasonable assumptions for reuse and cumulative mass launched" (§4.4). The learning-curve route needs about 180 Starship launches a year (§2.4). ^v2
- **Google team: the long run is in space.** "At some point in the future, the best way to power AI will likely thus be to more directly tap into that enormous source of energy" (§1.1). ^v3

## Summary

The paper proposes fleets of solar-powered satellites carrying Google TPUs, flown in tight formation in dawn-dusk sun-synchronous low Earth orbit. They would be linked by short-range free-space optical links that reuse terrestrial dense-wavelength-division-multiplexing (DWDM) transceivers. Working back from a future in which most AI computation happens in space, the authors tackle four questions: link bandwidth, formation control, radiation tolerance and launch economics.

Close formation raises received optical power enough for multi-terabit links. A bench demonstrator reached 800 Gbps each way over a short free-space path. An illustrative 81-satellite, 1 km-radius cluster appears feasible in numerical simulation with modest station-keeping. Proton-beam tests on one Trillium chip found no hard failures from total dose up to 15 krad(Si); high-bandwidth memory showed irregularities from 2 krad(Si), still above the five-year requirement. Silent data corruption would occur about once per three million inferences, which the authors find likely acceptable for inference but unresolved for training.

A SpaceX learning curve and Starship specifications suggest launch below $200/kg by the mid-2030s. At that price, amortised launch cost per kilowatt would be comparable to terrestrial energy spend. The authors call this a high-level look at launch costs, not a full economic study. Thermal management, high-bandwidth ground links, on-orbit reliability and repair are left for future milestones. Nothing in the paper has flown.

## Key numbers

- Link need about 10 Tbps; commercial ISLs 1–100 Gbps; bench test 800 Gbps one way, 1.6 Tbps both ways (§2.1; ^f1).
- 81 satellites, 1 km cluster radius (Abstract; ^f2).
- Dose: about 150 rad(Si)/yr estimated, 750 rad(Si) over five years; HBM irregularities from 2 krad(Si); no hard failures to 15 krad(Si) on one chip (§2.3; ^f3).
- About 1 silent corruption per 3 million inferences at 1 inference/s (§2.3; ^f4).
- About $810/kW/y launched-power price at $200/kg vs about $570–3,000/kW/y terrestrial power (§2.4; ^f5).
- About 20% launch learning rate; about 180 Starship launches a year for sub-$200/kg by about 2035 (§2.4; ^v2).

## Methods and limits

- Developer-authored assessment of its own moonshot; no orbital hardware has flown.
- The radiation result comes from one chip, irradiated through a heatsink and circuit board with a degraded, spread beam spectrum (§4.3). The orbital dose is modelled, not measured.
- The error-rate extrapolation assumes the modelled dose and one inference per second. It is not a training-run or fleet-observed rate.
- The launch analysis compares amortised launch cost with energy cost only; chips, thermal hardware, ground links and replacement are outside it.
- Changes between v1 and v2 were not checked.
