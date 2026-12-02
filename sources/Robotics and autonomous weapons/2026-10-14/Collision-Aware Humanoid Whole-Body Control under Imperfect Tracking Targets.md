---
type: source
kind: paper
title: "Collision-Aware Humanoid Whole-Body Control under Imperfect Tracking Targets"
author: ["Gadde, Mohitvishnu S.","Malik, Ashish","Dugar, Pranay","Shrestha, Aayam Kumar","Li, Fuxin","Fern, Alan"]
issued: 2026-09-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.16405"
arxiv: "2609.16405"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Collision-Aware Humanoid Whole-Body Control under Imperfect Tracking Targets

## Provenance

Imported from the dot draft `RECAL - Learned Collision Avoidance Does Not Report Infeasible Commands.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2609.16405v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read main methods/results/limitations; not code/video. Oregon State preprint supported by NSF, DARPA and NVIDIA. Developer comparisons show feasibility, not certification. Author spelling follows manuscript.

## Facts

- Table I reports hard held-object reaching collision-free success "0.72" for RECAL versus 0.39 blind control, averaged over five seeds. (As published; original-source text checked 2026-10-14.) ^f1

- Section VI-B measures tracking deviation on "safe trajectory states"; it is not unconditional tracking accuracy. (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Gadde, Malik, Dugar, Shrestha, Li, Fern / source view and reader assessment: Authors propose an observation-based command adapter around a frozen controller, distilled from privileged teachers. Geometry-encoder comparisons support that architecture in tested settings. Digit demonstrations are qualitative with light contacts, not quantified high-reliability trials. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read main methods/results/limitations; not code/video. Oregon State preprint supported by NSF, DARPA and NVIDIA. Developer comparisons show feasibility, not certification. Author spelling follows manuscript.

Table I reports hard held-object reaching collision-free success 0.72 for RECAL versus 0.39 blind control, averaged over five seeds.

Section VI-B measures tracking deviation on safe trajectory states; it is not unconditional tracking accuracy.

Authors propose an observation-based command adapter around a frozen controller, distilled from privileged teachers. Geometry-encoder comparisons support that architecture in tested settings. Digit demonstrations are qualitative with light contacts, not quantified high-reliability trials.

teacher constraints do not automatically transfer as formal guarantees through imitation. Static flat ground, incomplete camera coverage, cuboid object dimensions and non-dexterous effectors restrict deployment relevance. Geometric exclusion cannot distinguish intended contact, movable objects or semantic hazards. External computer/UDP execution adds untested latency and link-loss questions. Collision-free task success is stronger than completion alone, but aggregate force reduction and successful demonstrations do not establish safe interaction with people.

## Key numbers

- Table I reports hard held-object reaching collision-free success "0.72" for RECAL versus 0.39 blind control, averaged over five seeds. (Facts f1)

- Section VI-B measures tracking deviation on "safe trajectory states"; it is not unconditional tracking accuracy. (Facts f2)

## Methods and limits

Analyst: teacher constraints do not automatically transfer as formal guarantees through imitation. Static flat ground, incomplete camera coverage, cuboid object dimensions and non-dexterous effectors restrict deployment relevance. Geometric exclusion cannot distinguish intended contact, movable objects or semantic hazards. External computer/UDP execution adds untested latency and link-loss questions. Collision-free task success is stronger than completion alone, but aggregate force reduction and successful demonstrations do not establish safe interaction with people.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

