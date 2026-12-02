---
type: source
kind: article
title: "Built for the Real World"
author: ["Velagapudi, Pras","Reese, Kevin"]
issued: "2026-06-22"
publisher: "Agility Robotics"
link: "https://www.agilityrobotics.com/content/built-for-the-real-world"
accessed: "2026-10-12"
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification", "Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: unknown
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Built for the Real World - Digit Communication Loss and Controlled Stops.md"
---

# Built for the Real World

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Primary manufacturer article, especially industrial deployment, communication-loss and onboard controller passages; official resource index checked for date/byline.

**Who is behind it.** Agility Robotics manufactures Digit and describes its own product safety architecture and deployment plans. Commercial claims are not independent operational or certification evidence.

## Facts

- Agility says its earlier external safety-controller architecture could allow Digit to fall when communications failed. "it would fall" (Industrial safety architecture discussion). As of 2026-06-22. Original source. [Source](https://www.agilityrobotics.com/content/built-for-the-real-world). ^f1
- Agility says it added a Category 1 stop to bring Digit to a controlled stop before power loss or after lost communications. "category 1 stop functionality" (Onboard safety PLC discussion). As of 2026-06-22. Original source. [Source](https://www.agilityrobotics.com/content/built-for-the-real-world). ^f2

## Views

- Agility advocates staged deployment in controlled industrial settings before wider public environments, with safety functions tailored to humanoid operation. Confidence/weight is limited by the reading scope above. [Source](https://www.agilityrobotics.com/content/built-for-the-real-world). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

Agility describes a change in Digit's industrial safety architecture that makes communication loss physically consequential. The checked manufacturer account says an earlier external safety controller arrangement could cause the robot to fall when communication failed. An onboard safety PLC and Category 1 stop function are presented as enabling controlled stopping before power removal or after communications are lost. For a standing humanoid, cutting power and reaching a safe state are therefore different outcomes.

The supplied draft additionally reports that deployed robots remained behind physical barriers at publication and that fifth-generation cooperative operation without barriers was prospective. Later plans should not be projected backward onto the described deployment. The official resource index identifies Pras Velagapudi and Kevin Reese as authors and gives June 22, 2026 as the date.

The article argues for evidence-based progression from controlled industrial cells to more open settings. Its concrete architecture discussion is useful, but it supplies no independent failure-rate dataset, stopping-performance test or certification report. It does not specify all communication links, timeouts, configurations or validation conditions. Losing a cloud model or fleet service is not automatically the same failure as losing the safety-relevant link described here. The importer read manufacturer claims, not independent operational assurance or contemporary fleet outcomes.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Manufacturer narrative; no independent test protocol or field incident series. Communication loss is not automatically equivalent to cloud loss or every network failure.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts checked against primary text read in this session.
- Kind should be article or post, not paper.
- Official resource index lists authors Pras Velagapudi and Kevin Reese and date June 22, 2026.
