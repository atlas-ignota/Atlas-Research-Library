---
type: "source"
kind: "paper"
title: "PhoneBot: A Low-Cost Open Humanoid Robot Platform Reusing Smartphones"
author: ["Hou, Ruochen","Wang, Quanyou","Koh, Daniel","Hong, Dennis W."]
issued: "2026-10-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.08737"
arxiv: "2610.08737"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot hardware costs and manufacturing tradeoffs","Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PhoneBot: A Low-Cost Open Humanoid Robot Platform Reusing Smartphones

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/abs/2610.08737); [arXiv edition](https://arxiv.org/html/2610.08737v1).

**Who is behind it.** Ruochen Hou, Quanyou Wang, Daniel Koh and Dennis W. Hong; funding not audited.

## Facts

- Approximately $400 is the authors' platform estimate; the phone is excluded. Exact excerpt: "excludes the smartphone" ([Table I footnote](https://arxiv.org/html/2610.08737v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- The actor runs on the phone CPU/GPU; joint commands use UDP. Dialogue uses a laptop AI backend. Exact excerpt: "Wi-Fi (UDP)" ([Section V, Inertial sensing and locomotion](https://arxiv.org/html/2610.08737v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: smartphone reuse reduces cost and integration complexity. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: low price and local inference do not prove operational safety. This is an importer inference. ^v2

## Summary

PhoneBot reuses a smartphone's sensors, computation and communication functions in a compact humanoid research platform. The design emphasizes an actuated lower body and a torso-mounted phone, rather than a separate dedicated perception computer. Its platform comparison estimates a price around four hundred dollars, explicitly excluding the smartphone. A trained locomotion actor runs locally through TensorFlow Lite on the phone CPU or GPU. Joint-position commands travel over Wi-Fi UDP to an onboard computer that forwards them to the actuator bus. Dialogue is a separate path connecting the phone to a laptop backend. Thus the architecture contains several differently located functions.

The inferential target is platform affordability and feasibility of smartphone-based sensing and control computation. Local locomotion inference does not imply that all interaction operates on the robot, nor that communication failures are harmless. The actuation path still depends on a wireless link even when the policy itself runs locally. This distinction helps separate barriers to access from barriers to reliable autonomous operation. A low purchase cost can enable more experimentation without proving robust control under packet loss, interruptions or environmental changes. The checked architecture passages do not establish those operational properties. Any deployment assessment should therefore follow the complete path from sensor measurement through inference, transmission and actuator execution, rather than infer resilience from the location of one computation.

## Key numbers

- Approximately $400 is the authors' platform estimate; the phone is excluded. (Table I footnote; see Facts.)

## Methods and limits

Platform design and smartphone inference/communication architecture.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.
