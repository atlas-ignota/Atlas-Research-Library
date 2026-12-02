---
type: "source"
kind: "paper"
title: "A risk assessment tool for advanced metering infrastructures"
author: ["Shawly, Tawfeeq","Liu, Jun","Burow, Nathan","Bagchi, Saurabh","Berthier, Robin","Bobba, Rakesh B."]
issued: "2014-11"
publisher: "2014 IEEE International Conference on Smart Grid Communications (SmartGridComm)"
link: "https://doi.org/10.1109/SmartGridComm.2014.7007777"
doi: "10.1109/smartgridcomm.2014.7007777"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A risk assessment tool for advanced metering infrastructures

**Provenance.** Read the six-page [TCIPG-hosted author manuscript](https://tcipg.org/sites/default/files/papers/2014_q4_idsforami2.pdf), pp.989–994, found following Temple et al. DOI helper confirms the work. No full-text reproduction: the document states “Author copy - do not redistrubte.” (p.989; spelling as printed).

**Who is behind it.** Purdue computer/electrical engineering and CERIAS researchers with Illinois Information Trust Institute researchers. The project develops SecAMI and uses the Illinois TCIPG testbed and Amilyzer IDS. Its claims concern an assumed threat model and selected timing measurements; the authors explicitly disclaim any suggestion of OpenWay product vulnerabilities (§V footnote).

## Facts

- The laboratory timing setup used “about 20 OpenWay” Itron meters over an RF mesh (§IV, p.991). As of 2014; original testbed description, not a commercial head-end fleet size. ^f1
- The measured remote-disconnect timing was “approximately 10 seconds” (§VI.C, p.994). As of 2014; original lab measurement for this setup. It does not establish serialized nationwide switching throughput or a universally applicable meter actuation delay. ^f2
- The model's reported survivor metric is the fraction of network nodes “reachable from the DCU” (§V.B.2 and VII, pp.992,994). As of 2014; original metric definition. Communication reachability must not be equated automatically with households still receiving electricity. ^f3

## Views

- The authors argue that sufficiently fast detection and response can contain propagation, and distributed sensors may help when centralized detection is too slow (§VI–VII). Their case study assumes detectable traffic is sent immediately after compromise, which they acknowledge may make detection unrealistically fast (§VI.C). Findings are conditional, not a validated guarantee against mass disconnection. ^v1

## Summary

SecAMI represents a neighborhood mesh network, possible lateral attack spread, detection delays and defensive responses. Its focus is the relation between compromise speed and the speed needed to preserve communications to the data concentrator. A data-concentrator compromise is treated as terminal because it could enable mass disconnect commands.

The authors measure network and command timings on roughly 20 real meters, then use selected measurements as simulator inputs. They cannot program the meters or inject actual attack code, and the testbed does not include encrypted-traffic overhead. Remote-disconnect time is used as a proxy for compromise time, which they acknowledge is imperfect. The reported approximately ten-second measurement is consequently useful evidence of one implementation's timing, rather than proof that hostile commands can be synchronized at grid-resonance frequencies.

## Key numbers

- Roughly 20 meters in the timing testbed (§IV).
- Approximately 10-second remote-disconnect measurement (§VI.C).
- The reported 90–98% surviving-network range (§VI.C) is a conditional simulation result using those timing assumptions; the image-based Table II was not independently transcribed, so no per-network-size values are adopted.

## Methods and limits

- Synthetic neighborhood topologies and propagation assumptions, informed by limited testbed timing. The model is not a power-flow or grid-frequency study.
- No demonstrated exploit, commercial fleet incident, current product assessment, or national enabled-switch count.
