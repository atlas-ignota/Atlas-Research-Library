---
type: source
kind: post
title: "Attackers Deploy New ICS Attack Framework “TRITON” and Cause Operational Disruption to Critical Infrastructure"
author: ["Johnson, Blake","Caban, Dan","Krotofil, Marina","Scali, Dan","Brubaker, Nathan","Glyer, Christopher"]
issued: 2017-12-14
publisher: "FireEye / Mandiant (now Google Cloud)"
link: "https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Attackers Deploy New ICS Attack Framework “TRITON” and Cause Operational Disruption to Critical Infrastructure

**Provenance.** Original incident-response analysis; migrated article read through fetch-source.

**Who is behind it.** Mandiant responders worked with the asset owner; commercial security vendor with response-service interests.

## Facts

- Attackers reached the SIS engineering workstation: "gained remote access" (Incident Summary). Original observation, 2017. ^f1
- Controllers "initiated a safe shutdown" after redundant-unit application-code validation failed (Incident Summary). Original observation, 2017; an automatic trip, not an observed unprotected hazardous process. ^f2

## Views

- Mandiant assessed destructive-capability development with "moderate confidence" (Analysis of Attacker Intent), reasoning from progression beyond DCS access into SIS. ^v1
- It recommends segregated networks, unidirectional exports and physically controlled programming. ^v2

## Summary

TRITON modified safety-controller memory; the incident exposed attacker access while a validation failure stopped the plant. Destructive intent is an assessment. The appendix distinguishes the recovered sample from a laboratory correction that let its payload persist. Alternative attack scenarios describe possibilities, not additional incidents. Mechanical protections remain a separate layer.

## Methods and limits

Incident response plus controller testing; unnamed plant and no attack-success denominator. No AI involvement established.
