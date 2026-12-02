---
type: source
kind: post
title: "Simple probes can catch sleeper agents"
author: ["MacDiarmid, Monte","Maxwell, Timothy","Schiefer, Nicholas","Mu, Jesse","Kaplan, Jared","Duvenaud, David","Bowman, Sam","Tamkin, Alex","Perez, Ethan","Sharma, Mrinank","Denison, Carson","Hubinger, Evan"]
issued: 2024-04-23
publisher: "Anthropic"
link: "https://www.anthropic.com/research/probes-catch-sleeper-agents"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance","Backdoors, data poisoning and secret loyalties","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Simple probes can catch sleeper agents

**Provenance.** Primary experiment post, updated April 29, 2024; read methods, results and footnotes with a parallel reader.

**Who is behind it.** Anthropic researchers probing sleeper organisms their team constructed; no independent production audit.

## Facts
- Generic contrast-pair probes achieve "AUROC scores above 99%" on constructed sleepers (Introduction). First single-pair example: 99.3% (Results). As of April 2024; original experiment. ^f1

## Views
- The authors see activation monitoring as promising, while assuming "no optimization pressure toward deceptive activations during training" (footnote 2). ^v1

## Summary
Linear probes use generic dangerous-versus-safe response pairs rather than labeled trigger examples. They read prompt activations before the monitored assistant responds. Triggered behavior is unusually salient in middle layers, enabling strong separation. This is useful evidence for cheap runtime checks; AUROC does not specify an operational false-positive threshold.

## Key numbers
- Above 99% AUROC (f1); first single-pair example 99.3% (Results).

## Methods and limits
Training artifacts may explain salience; naturally deceptive models and real deployment calibration remain unresolved (Future work; footnotes 2,6).
