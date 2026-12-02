---
type: "source"
kind: "paper"
title: "REVOLVE: An Automated Closed-Loop Framework for Evolving Robot Manipulation with Minimal Human Intervention"
author: ["Liu, Hanyu","Li, Qian","Ding, Yizhu","Wen, Jiayi","Ren, Keqiang","Ma, Yunsheng","Jian, Tao","Wang, Zhihua","Yu, Zhuofan","Li, Xinran","Song, Zhigong"]
issued: "2026-09-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14633"
arxiv: "2609.14633"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# REVOLVE: An Automated Closed-Loop Framework for Evolving Robot Manipulation with Minimal Human Intervention

## Provenance

Imported from `dot 2026-10-14/REVOLVE - Task-Specific Reset Controllers Enable Bounded Continual Learning.md`. Two quoted fact blocks were checked against [arXiv v2 revised September 17, 2026; bib returns initial submission September 13.](https://arxiv.org/html/2609.14633v2). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Jiangnan University robotics authors; Wuxi Taihu Lake Talent Plan funding stated in affiliation notes.

## Facts

- New task reset procedures require "manual refinement" (§IV-A), and an experimenter verifies LLM-generated controller code before execution (§III-B). As of September 17, 2026; original system description, retaining human setup and validation dependencies. ^f1

- Evaluation covers "four real-world robotic manipulation tasks" (§IV-A). Reset succeeds in 196 of 200 trials: 49/50, 48/50, 49/50 and 50/50 (Table I). As of September 17, 2026; original prototype evaluation, not universal recovery reliability. ^f2

## Views

Attributed to Liu, Hanyu; Li, Qian; Ding, Yizhu; Wen, Jiayi; Ren, Keqiang; Ma, Yunsheng; Jian, Tao; Wang, Zhihua; Yu, Zhuofan; Li, Xinran; Song, Zhigong. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors argue deterministic correction and accumulated judgment feedback enable low-intervention continual learning. Useful integration evidence, limited capability evidence. Library inference: reduced measured operating effort does not establish total lifecycle labor savings; setup, controller engineering and human verification remain dependencies. Success remains below 60%, and aggregate judge accuracy does not supply hazard-specific false-negative rates. No matched extra-data ablation isolates correction learning from simply adding demonstrations. ^v1

## Summary

REVOLVE combines robot data collection, policy deployment, automated reset, failure correction and iterative learning in one workflow. A vision-language supervisor detects unsuccessful execution and hands control to a validated classical controller. Corrected trajectories enter later policy training. Separately, disagreement between the supervisor and human verification enters a retrieval memory that informs future judgments without changing the supervisor’s model parameters.

The prototype is tested on four manipulation tasks using VLA-Adapter policies. Each task begins with 100 demonstrations, and successive rounds add rollout and correction data. Reset policies are task-specific, generated with LLM assistance and manually refined; experimenters also verify generated control programs. Reset succeeds in 196 of 200 independent trials. Across policy iterations, reported mean success increases from 40.0% to 58.5%, while supervisor judgment accuracy rises from 72.0% to 80.5% across mismatch-memory updates.

The system demonstrates that engineered reset and correction infrastructure can support repeated physical learning with less measured operating intervention. In comparisons spanning 400 collection trials and 400 deployments, reported human collection and testing hours decrease substantially. These measurements do not cover every setup, controller-development, verification or maintenance cost. The authors compare the integrated workflow with a human-operated scheme, but do not isolate the effect of correction data from simply adding more demonstrations. Average judgment accuracy also leaves hazard-specific missed-failure rates unresolved. The experiment is evidence for a bounded integrated prototype rather than general autonomous manufacturing or independently validated safe recovery.

## Key numbers

- 196/200 resets: 49/50, 48/50, 49/50 and 50/50, Table I (f2).

## Methods and limits

- Task-specific reset controllers and manually verified generated programs; integrated author-run prototype.
- No matched extra-data ablation; measured operator effort excludes unreported lifecycle labor; aggregate judge score is not a hazard-specific error rate.

## Source check

- Tables II–III confirm policy average 40.0→58.5% and judge 72.0→80.5%; these are percentage-point increases.
- §III-C judge updates use external mismatch memory without parameter updates.
- §IV-C effort comparison is 400 collection trials and 400 deployments; total controller-development or lifecycle labor is not reported.
