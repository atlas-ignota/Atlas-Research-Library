---
type: source
kind: report
title: "Cybersecurity for Electric Vehicle Charging Infrastructure"
author: ["Johnson, Jay", "Anderson, Benjamin", "Wright, Brian", "Quiroz, Jimmy", "Berg, Timothy", "Graves, Russell", "Daley, Josh", "Phan, Kandy", "Kunz, Michael", "Pratt, Rick", "Carroll, Tom", "ONeil, Lori", "Dindlebeck, Brian", "Maloney, Patrick", "O'Brien, James", "Gotthold, David", "Varriale, Roland", "Bohn, Ted", "Hardy, Keith"]
issued: 2022-07-01
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1877784"
doi: "10.2172/1877784"
report-number: "SAND2022-9315"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: report
oa-url: "https://www.osti.gov/servlets/purl/1877784"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
---

# Cybersecurity for Electric Vehicle Charging Infrastructure

**Provenance.** July 2022 report. Official [OSTI PDF](https://www.osti.gov/servlets/purl/1877784) was inaccessible; read the [complete original uploaded by lead author Jay Johnson](https://www.researchgate.net/publication/362238430_Cybersecurity_for_Electric_Vehicle_Charging_Infrastructure), especially §§6.1–6.2, pp.33–48. [Sandia catalogue](https://www.sandia.gov/research/publications/details/cybersecurity-for-electric-vehicle-charging-infrastructure-2022-07-01/) supplies DOI/report metadata; the original pending bibliography status is superseded by the later Bibliographic verification section.

**Who is behind it.** Sandia, PNNL and Argonne researchers; DOE Vehicle Technologies Office funding DE-EE0034819. Technical assessment includes equipment-security work and original consequence simulations. It supports secure EV adoption; it is not a vendor certification.

## Facts

- A greater-than-20,000-bus WECC model with about 163 GW demand loses 8,600 MW of EV load. Protective losses are about 30 MW generation and 466 MW additional load; "the impact to customers is minimal" (§6.1.1, p.37). Original simulation, 2022; ten-second observation of initial dynamics. ^f1
- Selected 500 MW oscillation cases produce zero generation trips and about 20 MW load trips in distributed cases; "No significant adverse effects were observed in either set of simulations" (§6.1.2, Table 2 and discussion, p.43). Original simulation, 2022; fifty-second window. ^f2

## Views

- The lab team concludes these selected transmission scenarios have limited system consequences, while stressing security gaps and distribution-system exposure. It recommends continued defensive work and broader scenario assessment rather than treating these cases as proof of safety. ^v1

## Summary

This report provides an important large-system comparison for smaller academic attack models. It couples practical charging-infrastructure assessments with a detailed Western Interconnection planning model. The generation/load base, protections and scenario definitions matter: even an assumed abrupt loss of several gigawatts of charging demand does not produce a large cascade in the selected case.

That finding prevents a simple conversion from a reachable charger count to a nationwide blackout forecast. It does not negate [[MaDIoT 2.0 - Modern High-Wattage IoT Botnet Attacks and Defenses]]: the systems, geographic targeting and disturbance types differ. Nor does it imply uninterrupted electricity for all customers; f1 includes protective load trips.

The oscillation study finds amplification of intertie flows but limited outages in the cases chosen. Distribution impacts are examined separately. Local voltage violations, forced loss of customer charging and bulk-system collapse should remain separate endpoints in a survivability requirement.

These are assumed manipulations, not performed attacks on an operating interconnection. The useful next assessment would combine a current utility model with credible fleet-level control authority and independent safety constraints. Permanent equipment destruction and months-long restoration are not demonstrated here.

## Key numbers

- 8,600 MW removed; ~30 MW generation / ~466 MW load trips: f1, pp.35–37.
- 500 MW modulation; 22.2 or 19.9 MW load trips; zero generation trips: f2, Table 2.
- >20,000 buses; ~163 GW load / ~169 GW generation: §6.1.1.

## Methods and limits

PowerWorld planning model with controls and remedial protection. Selected open-loop attacks, limited monitoring/protection scope and short windows; changing modes, communications latency and charger ramps excluded. No present hostile fleet prevalence measured.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 10.2172/1877784 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
