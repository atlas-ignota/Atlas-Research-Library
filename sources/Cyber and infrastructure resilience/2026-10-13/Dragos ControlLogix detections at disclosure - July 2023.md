---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Dragos Enabled Defense Against APT Exploits for Rockwell Automation ControlLogix"
author: ["Dragos, Inc."]
issued: "2023-07-12"
publisher: "Dragos"
link: "https://www.dragos.com/blog/dragos-enabled-defense-against-apt-exploits-for-rockwell-automation-controllogix"
tier: 3
---

# Dragos ControlLogix detections at disclosure

**Provenance.** Original vendor disclosure-day post; read detection distribution and exploitation sections. An undated Knowledge Pack update follows the original text.

**Who is behind it.** OT-security vendor participating before disclosure; commercial interest in its detection platform and managed services.

## Facts
- Some customers received detections "immediately available" (introduction): those enrolled in OT Watch and Neighborhood Keeper. As reported July 12, 2023; original account. ^f1
- Distribution to other customers was an "upcoming Knowledge Pack release" (introduction), later marked available without an update date. Original account; current text read October 13, 2026. ^f2
- Dragos found "no evidence of exploitation in the wild" (Exploitation in the Wild), as of mid-July 2023; first-party assessment. ^f3

## Views
- Dragos recommends firmware updates, restricted network access and selective CIP Socket Object disabling. No quantified prevention claim. ^v1
