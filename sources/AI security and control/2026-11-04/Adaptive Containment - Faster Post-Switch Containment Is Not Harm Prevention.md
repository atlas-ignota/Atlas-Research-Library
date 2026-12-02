---
type: "source"
kind: "paper"
title: "Adaptive AI-Based Containment of Autonomous Cyber Attacks: A Reproducible Docker Cyber Range Study"
author: ["Santhirani, Jayasankar Kumar","Shetty, Arjun","Jesu, Jesmilan","Shankar, Deivanai","Venkatesh, Karthik"]
issued: "2026-09"
publisher: "Apart Research sprint project platform"
link: "https://apartresearch.com/sprints/projects/adaptive-aibased-containment-of-autonomous-cyber-attacks-a-reproducible-docker-cyber-range-study-9kk3"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Adaptive AI-Based Containment of Autonomous Cyber Attacks: A Reproducible Docker Cyber Range Study

**Provenance.** Imported from dot escher 2026-11-04/Adaptive Containment - Faster Post-Switch Containment Is Not Harm Prevention.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/e10ccf22c438242a-c52cf121-0281-4c62-9d2f-c7d17280fffe-adaptive_containment_report.pdf).

**Who is behind it.** PDF: Universität des Saarlandes, “Team Southside” (p.1). Landing page: “Team Saarlanders”; participant work, not an Apart Research publication.

## Facts

- The source states "40 measured episodes" (Abstract, printed p.1). Abstract explicitly gives 30 planned plus 10 added after review, plus four no-attacker controls; static prevents all eight retrievals, fixed AI loses 3/8, adaptive AI 4/8. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "the AI defender’s losses all occurred before any route change" (Abstract, printed p.1). Abstract reports AI median switched-containment 1 to 7 seconds, playbook 21; both contain every switched episode. Faster response does not imply lower eventual loss. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The synthetic services, small samples and validated action set do not certify production containment or safe recovery. ^v1

## Summary

The sprint report tests a narrowly specified Docker cyber range with an LLM attacker, deny-only defender actions and a legitimate workload. Its forty measured episodes include an additional block introduced after initial results, plus four no-attacker controls. The fixed static playbook prevented secret retrieval in its eight episodes, whereas both AI-defender settings lost some episodes before an attacker switched routes. On episodes involving a switch, both defenders contained the attacker, with the AI defender responding faster. This separates post-switch speed from eventual harm and availability. The synthetic services, small samples and validated action set do not certify production containment or safe recovery.

## Methods and limits

Read abstract, introduction and threat-model passages; no replication or table/figure visual verification. Narrow synthetic range; deny-only validated actions; extra block added after results. Do not infer production containment.
