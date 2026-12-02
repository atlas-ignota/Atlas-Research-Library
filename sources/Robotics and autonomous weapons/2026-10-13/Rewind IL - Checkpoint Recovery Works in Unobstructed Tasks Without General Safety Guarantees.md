---
type: "source"
kind: "paper"
title: "Rewind-IL: Online Failure Detection and State Respawning for Imitation Learning"
author: ["Zheng, Gehan","Seenivasan, Sanjay","Johnson-Roberson, Matthew","Zhi, Weiming"]
issued: "2026-04-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.16683"
arxiv: "2604.16683"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1109/LRA.2026.3734897"
---

# Rewind-IL: Online Failure Detection and State Respawning for Imitation Learning

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/html/2604.16683); [arXiv edition](https://arxiv.org/html/2604.16683v2).

**Who is behind it.** Developer study; affiliations and funding not audited.

## Facts

- The six-task ACT averages are 66.7 to 80.0% without perturbation, and 18.3 to 76.7% with perturbation. Exact excerpt: "20 rollouts" ([Table II caption](https://arxiv.org/html/2604.16683v2)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Direct-return safety expressly assumes unobstructed workspace; planning in clutter is proposed rather than tested. Exact excerpt: "unobstructed" ([Section IV-D,Recovery and respawning](https://arxiv.org/html/2604.16683v2)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: checkpoint selection enables reliable policy continuation. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: joint-state return is not general scene restoration. This is an importer inference. ^v2

## Summary

Rewind-IL separates deciding when a policy is failing from selecting a recorded checkpoint to return to before continuing. On recovery, the controller directly targets the stored robot configuration, clears stale action and temporal-ensemble buffers, and resumes the policy. Its six-task hardware table reports twenty rollouts per condition. ACT mean success rises from 66.7 to 80.0 percent without perturbation and from 18.3 to 76.7 percent under disturbance. The paper's safety explanation for direct return expressly assumes the workspace between failure state and checkpoint is unobstructed. Retracing stored actions or using a motion planner is proposed for cluttered settings.

The mechanism can reduce accumulated policy error by returning the robot to a state from which continuation is more reliable. Its inferential target is completion in the tested tasks with the specified rewind procedure. Restoring joint positions does not necessarily restore objects displaced during failure, undo damage or preserve a clear path in a changed scene. Clearing stale commands addresses continuation logic without independently settling those physical issues. The observed improvements are useful evidence for checkpoint-based intervention, but the unobstructed-workspace assumption must travel with any claim about safe physical rollback.

## Key numbers

- The six-task ACT averages are 66.7 to 80.0% without perturbation, and 18.3 to 76.7% with perturbation. (Table II caption; see Facts.)

## Methods and limits

Checkpoint return, failure trigger and six-task hardware comparisons.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.

- Pin link to v2 September30 revision; body numbers agree.
