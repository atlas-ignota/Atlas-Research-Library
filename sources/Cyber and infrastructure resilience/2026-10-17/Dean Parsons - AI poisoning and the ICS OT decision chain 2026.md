---
type: "source"
kind: "post"
title: "AI in ICS/OT Cybersecurity: Adopting AI with Safety Top of Mind (Part 2)"
author: ["Parsons, Dean"]
issued: "2026-10-15"
publisher: "SANS Institute"
link: "https://www.sans.org/blog/ai-in-icsot-cybersecurity-adopting-ai-with-safety-top-of-mind-part-2"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Protecting the AI-to-engineering decision chain

**Provenance.** Complete article read from official fetched text. No full text reproduced: footer says "Any unauthorized use is expressly prohibited."

**Who is behind it.** Dean Parsons is a SANS instructor/co-author and ICS Defense Force CEO. Domain practitioner guidance and course promotion; not an attack experiment.

## Facts
- The author biography identifies Parsons as "CEO of ICS Defense Force". As of 2026-10-15; original byline/biography, not verification of the article's technical forecasts. ^f1

## Views
- Parsons warns "attackers can poison AI models and data" (Potential 3), manipulate sensors/historians, exploit prompt injection or alter configuration to hide equipment degradation or induce false maintenance alerts. Illustrative threat assessment; no demonstrated compromise or success rate. ^v1
- He recommends engineering review and keeping AI "without action privileges" (Main Takeaways), preferably outside core control networks with controlled/read-only data paths. This is his preferred adoption boundary, not a description of all existing AI deployments. ^v2

## Summary
Using predictive maintenance as an example, Parsons traces the whole sensor–controller–historian–model–recommendation–engineer chain. He emphasizes checking outputs against physical inspection, measurements, maintenance history and OEM guidance, while validating false positives and negatives as equipment changes.

## Key numbers
No empirical model-poisoning or physical-incident measurements.

## Methods and limits
Leadership-lab framework and engineering recommendations. Primarily advisory AI; does not establish the architecture or safety of a named autonomous controller.
