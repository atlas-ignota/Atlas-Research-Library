---
type: source
kind: paper
title: "Safe-ROS: An Architecture for Autonomous Robots in Safety-Critical Domains"
author: ["Benjumea, Diana C.","Farrell, Marie","Dennis, Louise A."]
issued: 2025-11-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.14433"
doi: "10.4204/EPTCS.436.6"
arxiv: "2511.14433"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Guaranteed-safe AI proposals","Humanoid robot functional safety and certification","Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Safe-ROS: An Architecture for Autonomous Robots in Safety-Critical Domains

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main paper and displayed code; verification tools not rerun.

## Who is behind it

University of Manchester authors; Manchester, EPSRC CRADLE and Royal Academy of Engineering support; no competing interests declared.

Draft’s assessment: Prototype supported by Manchester, EPSRC and Royal Academy of Engineering. Authors declare no competing interests and explicitly acknowledge limits.

## Facts

- The prototype implements a “single Safety Instrumented Function” for obstacle proximity. §3.2; simulation and laboratory tests do not constitute operational nuclear-site deployment. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Although the requirement says stop immediately, verification uses “eventually” because explicit timing is unsupported. §3.4. AJPF verifies agent beliefs, not physical braking. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Supervisory and autonomous controllers “share the mobile platform, LiDAR percepts, and computing resources”. §3.3; full independence is future work. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors advocate independently verifiable supervision but acknowledge missing compositional guarantees, fault tolerance and regulator acceptance. Moderate weight for implementability, low for comprehensive safety assurance. ^v1

Analyst: a logically correct stop decision can still arrive too late or rest on faulty sensing. The Dafny proof abstracts communication details, while the laboratory report supplies no statistical failure-rate estimate. A stopped robot may remain in danger. This is a useful safety-engineering pattern, not evidence that arbitrary autonomous systems can be safely wrapped. ^v2

## Summary

Safe-ROS separates unverified autonomous navigation from a supervisory safety function that can override motion. Its prototype monitors obstacle proximity on an AgileX platform, with logical properties checked in AJPF and integration modeled in Dafny. Simulation and laboratory tests show the pattern can be implemented. The original immediate-stop requirement is weakened to eventual stopping because explicit timing is not supported by the checker. The verified proposition concerns agent beliefs, with sensor processing abstracted. The prototype also shares sensing and computing resources with its controller. The authors acknowledge incomplete independence and absent compositional guarantees. This gives useful engineering evidence for supervision, while leaving timely braking, middleware faults and overall physical safety unresolved.

## Key numbers

- OneSIF; trigger obstacle within5cm (§3.2).

## Methods and limits

- No verified braking deadline, statistical field failure rate, or global system-safety proof.

## Source check — 2026-10-14

- f1: verified (§3.2 Safety System). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2511.14433v1).
- f2: verified (§3.4 Verification and Validation). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2511.14433v1).
- f3: verified (§3.3 SRAS and SS Integration). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2511.14433v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2511.14433v1).
- [Source edition / access route](https://arxiv.org/abs/2511.14433).
