---
type: "source"
kind: "report"
title: "ATevo Series Battery Charger: HindleHealth+ (Smart Battery Shunt) Operating Instructions"
author: ["HindlePower, Inc."]
issued: "2026-07-10"
publisher: "HindlePower, Inc."
link: "https://hindlepowerinc.com/media/tcaagnto/ja5011-55.pdf"
report-number: "JA5011-55, Rev. 07-2026"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ATevo Series Battery Charger: HindleHealth+ (Smart Battery Shunt) Operating Instructions

## Provenance
July 2026 manufacturer manual, obtained through the HindlePower product page; read construction/commissioning, §§7–11 and document controls. Printed-on timestamps are not treated as publication dates. No DOI/arXiv identifier.

## Who is behind it
HindlePower sells the ATevo charger and its smart-shunt accessory. Primary evidence for their coupled design, not independent proof of standards compliance or cyber resilience. The implementation of open-battery detection is described as proprietary.

## Facts
- The accessory sends battery sensing information to an ATevo charger over serial Modbus. "Modbus master running over Ethernet is not supported." (§11, p.15). Original July 2026 manual, read 2026-10-17. This describes the sensor's charger-facing link, not every optional northbound interface of the charger. ^f1
- Monitoring is coupled to regulation: "The ATevo Battery Temperature Compensation (TempCo) feature automatically adjusts the charger's dc output voltage, based upon battery temperature." (§7.4, p.11). With HH+ installed, the charger uses temperature received through HH+ serial communications instead of the separate legacy probe (§§7.4–7.5). Original design specification, same edition. ^f2
- The manual specifies a sensor-failure alarm: "This alarm activates if the HindleHealth+ sensor loses power, or HH+ loses communication with ATevo." (§8.3, p.12). It does not state that this alarm disconnects trip power. Original product behavior as specified, not a field observation. ^f3
- Open-battery monitoring includes a stated multi-source limitation (§7.6, p.11): "Detecting an open battery is difficult in applications where multiple sources (other than the charger and battery) can supply power to the dc bus." Original manufacturer's limitation. ^f4

## Views
- HindlePower presents continuous detection, event logging and temperature compensation as ways to improve DC availability (§§7–10). Its assurance depends on compatible arrangements and proper installation; no hostile-input evaluation is reported. ^v1
- Library inference: classify this as software-mediated monitoring with an input to voltage regulation. Sensor/communications failure is not automatically equivalent to lost trip capability; concealment of DC defects and a corrupted regulation input are separate hypotheses requiring tests. ^v2

## Summary
HindleHealth+ is a battery sensor and smart shunt coupled to a microprocessor-controlled charger. It senses battery current and voltage, monitors temperature, estimates remaining capacity and detects open-battery conditions. The charger performs digital monitoring and logging, with data stored on its main control board. Battery configuration and commissioning information also enter through the charger interface.

The coupling matters because the accessory does more than observe. With HH+ installed, temperature information transmitted over its serial link becomes the input for charger temperature compensation. At the same time, the manual explicitly distinguishes HH+'s voltage sense, used for monitoring and calculations, from the charger's separate remote-voltage-sense input. Those two functions should not be conflated.

The documented response to loss of sensor power or communication is an alarm. The text does not demonstrate an automatic disconnection of batteries, a relay shutdown or a false trip caused by that fault. It also warns that detecting an open battery becomes difficult when multiple independent sources energize the bus, limiting how much can be inferred from a healthy indication alone. Parallel chargers can maintain float supply when one is taken down, but the described arrangement may still have a single battery and common sensing/control dependencies.

The useful contribution is a specific architecture to inspect: sensor, serial link, charger firmware, temperature compensation, stored battery data and alarm path. No internet exposure, writable access to the sensor, successful exploitation or fleet prevalence is established.

## Key numbers
- July 2026 edition; serial Modbus master supported from charger firmware v3.1.0 (§11, p.15). This is compatibility information, not an installed base count.

## Methods and limits
Read the device manual, not underlying firmware or schematics. Separate network reachability of a charger with optional interfaces from the serial-only link specified here. No default credentials or operational configuration details are recorded.
