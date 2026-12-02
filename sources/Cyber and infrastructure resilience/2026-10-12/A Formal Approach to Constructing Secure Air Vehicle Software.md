---
type: "source"
kind: "paper"
title: "A Formal Approach to Constructing Secure Air Vehicle Software"
author: ["Cofer, Darren", "Gacek, Andrew", "Backes, John", "Whalen, Michael W.", "Pike, Lee", "Foltzer, Adam", "Podhradsky, Michal", "Klein, Gerwin", "Kuz, Ihor", "Andronick, June", "Heiser, Gernot", "Stuart, Douglas"]
issued: 2018-11
publisher: "Computer"
link: "http://dx.doi.org/10.1109/MC.2018.2876051"
doi: "10.1109/mc.2018.2876051"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 1
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["HACMS demonstrations and transition to deployed systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Formal Approach to Constructing Secure Air Vehicle Software

**Provenance.** Read [14-page author manuscript](https://loonwerks.com/publications/pdf/cofer2018computermag.pdf), architecture, operating-system, build and demonstration sections. [University of Minnesota record](https://experts.umn.edu/en/publications/a-formal-approach-to-constructing-secure-air-vehicle-software/) verifies publication fields. Page numbers below refer to the manuscript, not journal pagination. `bib` was run on 2026-10-12 and verified the record: it changed issued from 2018 to 2018-11, publisher to "Computer" (the earlier field carried IEEE Computer 51(11), pp.14–23), the link to the dx.doi.org form and the DOI to lower case, and added IEEE's standard licence URL; title, authors and retracted (false) were unchanged. The IEEE version is paywalled and `bib` found no open copy. The full text therefore reproduces the authors' manuscript, which has no copyright or permission notice. On 2026-10-12 the full-text pass checked f1–f4 and v1 against that manuscript (14 PDF pages); all quotes and page locations hold, and no corrections were needed. Key numbers were extended from the text. Full text: A Formal Approach to Constructing Secure Air Vehicle Software - Full text.

**Who is behind it.** HACMS air-team developers from industry and research institutions, including Boeing participants; DARPA contract FA8750-12-9-0179. Direct engineering experience, with a program-success perspective.

## Facts

- The baseline Little Bird was compromised “within an hour” (Conclusion, PDF p.11). Original team's account, 2018. ^f1
- Upgraded flights contained USB-maintenance and malicious-camera attacks: “both of these attacks were contained” (Demonstration, PDF p.10). Boeing engineers implemented the retrofit. Original team account, 2018. ^f2
- ULB retained “VxWorks RTOS”; most Trusted Build was “not formally verified” (OS and Trusted Build, PDF p.7). Original implementation scope, 2018. ^f3
- Authors quote the Red Team calling final vehicles “research prototypes” (Conclusion, PDF p.11). Repeats its final assessment; standalone Red Team report not read. [Team project page](https://loonwerks.com/projects/hacms.html) links the separate SMACCM final report. ^f4

## Views

- Cofer and colleagues see the Boeing work and flight tests as evidence that ordinary system developers can apply the tools while retaining real-time performance (PDF pp.10–11). They provide no fleet-adoption estimate. ^v1

## Summary

The air team connected architectural reasoning, generated components, operating-system isolation and build tools on a quadcopter and Boeing's Unmanned Little Bird. Attacks that threatened the original vehicles were contained in upgraded flight demonstrations. The final software still included important unverified elements.

Library reading: this is meaningful integration evidence. A tool that produces a proof but cannot run with the vehicle's hardware, timing and existing software would be much less useful. Boeing engineers' participation also reduces uncertainty about whether transfer requires replacing the entire development team with verification researchers.

The partial verification is equally informative. Assurance should be organized around the property needed, the components that can violate it and the mechanisms enforcing their interfaces. A protection boundary may make a legacy component acceptable without proving all of its internals, but the boundary and every permitted interaction must be justified.

For an infrastructure pilot, a concrete acceptance test would compromise the designated untrusted component and attempt to influence the protected function through maintenance, communication and shared-resource paths. Normal functionality and worst-case response time should be checked on the same configuration.

The demonstrated retrofit does not settle long-term adoption. Operational deployment additionally requires an accepted platform configuration, support and update practices, and evidence that the deployed artifact retains the assessed guarantees. The reviewed manuscript supplies prototype results, not that operational record.

## Key numbers

- Two described ULB flight attack scenarios; baseline compromise within one hour (PDF pp.10–11).
- Original ULB software: mission computer (VSM) 87K lines of C++, about 80 MB executable, on Gentoo Linux; flight computer (FCC) 20K lines of C, 2 MB, 50 Hz cyclic executive, grown to about 40K lines when Boeing ported it to VxWorks (ULB Demonstration, PDF p.9).
- H-6 airframe: 32 feet long, 4700 pounds (PDF p.9).
- The authors report that the Red Team assessments did not find "any exploitable vulnerabilities in the re-engineered portions of either aircraft" (Conclusion, PDF p.11).

## Methods and limits

AADL/AGREE contracts, Ivory components, seL4 isolation and generated configuration. Leaf contracts, build tools, retained RTOS and hardware assumptions limit the overall proof. Authorized-user impersonation and radio jamming remain separate concerns.
