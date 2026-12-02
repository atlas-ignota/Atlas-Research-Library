---
type: source
kind: webpage
title: "Safety Controller; Safety Controller Issues — Isaac ROS Deploy release 5.0"
author: ["NVIDIA"]
issued: 2026-09-21
publisher: "NVIDIA Isaac ROS documentation"
link: "https://nvidia-isaac-ros.github.io/v/release-5.0/repositories_and_packages/isaac_ros_deploy/concepts/safety.html"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Controller; Safety Controller Issues — Isaac ROS Deploy release 5.0

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read safety-concepts and [troubleshooting](https://nvidia-isaac-ros.github.io/v/release-5.0/repositories_and_packages/isaac_ros_deploy/troubleshooting/troubleshooting_safety_controller.html) pages. Implementation and hardware behaviour not tested.

## Who is behind it

First-party configuration documentation; date is explicitly last-updated date for this edition.

Draft’s assessment: First-party documentation; strong for intended configuration, insufficient for deployed safety assurance. Explicit vendor cautions.

## Facts

- NVIDIA warns the plugin is not a “functional-safety-certified architecture”. Concepts, opening warning; it must not be the sole safety mechanism. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Detection uses “velocity thresholds”, not general semantic hazard recognition. Concepts, Out-of-Domain Detection. Defaults leave detection disabled unless an emergency controller and positive threshold are configured. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Failure latches an emergency, requests controller switching, and “does not write new commands”. Same section. A request is not evidence that the fallback succeeded. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Troubleshooting describes the latch as “a one-shot”; reactivation requires investigating the event and restoring a safe pose. Policy Stopped section. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

- Vendor recommends gradual policy activation and independent downstream protections. High weight for intended use; no false-alarm/miss rates accompany these pages. ^v1
- Analyst: audit configuration, fallback availability and stopping behaviour together. A component named safety controller cannot establish fail-safe response to cloud loss. ^v2

## Summary

The Isaac ROS safety plugin post-processes upstream commands before hardware execution. Command blending lets operators introduce a policy gradually, while optional out-of-domain checks compare joint velocities with configured thresholds. The default threshold and emergency-controller settings leave detection inactive. When a configured check fails, the controller latches an emergency, requests a controller-manager switch and skips new hardware commands that cycle. This documented request does not establish successful fallback on a particular robot. Troubleshooting says the latch remains one-shot until deactivation and reactivation, and recommends investigation plus restoration of a safe pose before restart. Interpolation caps also apply only to matched joints; unmatched joints remain unconstrained. NVIDIA explicitly disclaims functional safety certification and sole-mechanism use. These pages define intended configuration and fault logic, while safe stopping, availability and cloud-loss behavior depend on the deployed system.

## Key numbers

- Default velocity thresholds0.0; emergency controller empty; detectordisabled.

## Methods and limits

- No stopping-distance or cloud-outage tests.

Draft’s additional limits: No cloud-outage test, deployment denominator or certified stopping-distance evidence. Unmatched joints lack interpolation velocity caps.

## Source check — 2026-10-14

- f1: verified (Opening Warning). Vendor expressly denies certification. [Primary passage](https://nvidia-isaac-ros.github.io/v/release-5.0/repositories_and_packages/isaac_ros_deploy/concepts/safety.html).
- f2: verified (Out-of-Domain Detection). Disabled without emergency controller and positive threshold. [Primary passage](https://nvidia-isaac-ros.github.io/v/release-5.0/repositories_and_packages/isaac_ros_deploy/concepts/safety.html).

## Versions and access routes

- [Source edition / access route](https://nvidia-isaac-ros.github.io/v/release-5.0/repositories_and_packages/isaac_ros_deploy/concepts/safety.html).
