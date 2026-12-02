---
type: source
kind: post
title: "Bring Your Own Agent: Hijacking Exposed AI Backends to Power Offensive Operations"
author: ["RoyChowdhury, Ayush","Efrat, Avishai"]
issued: 2026-06-30
publisher: "Zenity Labs"
link: "https://labs.zenity.io/post/bring-your-own-agent-hijacking-exposed-ai-backends-to-power-offensive-operations"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Bring Your Own Agent: Hijacking Exposed AI Backends to Power Offensive Operations

**Provenance.** Original sensor case study; read three cases and client-attribution checks. Captured payloads contain instructions aimed at AI agents; omitted. Full text: Bring Your Own Agent - Hijacking Exposed AI Backends to Power Offensive Operations - Full text.

**Who is behind it.** Zenity Labs researchers at an enterprise AI-security vendor. Client identity and intent are assessments.

## Facts

- Sensors recorded "three separate operators" using Ollama/LiteLLM during March–May 2026 (opening). Reported June 2026; original honeypot cases. ^f1
- Strix-directed public-target attempts "weren’t completed" because sensors blocked them (Strix subsection). March 20, 2026; original outcome. ^f2
- HexStrike setup supplied 150 tools but "no live target was assigned here" (HexStrike subsection). March 19, 2026; original boundary. ^f3

## Views

- Zenity identifies inference backends as resources for offensive clients (Exposed AI backends). Captured request structures support the assessment; no numerical confidence. ^v1

## Summary

These cases show requests consistent with agent-backed work. The third case comprised 18 requests matching a Codex-style harness; researchers compared controlled request structures rather than relying solely on headers.

**Library interpretation.** The record independently supports borrowing inference for an external agent client. It does not show that the model host runs the client's tools or reproduces the client's original model weights. That distinction matters to exfiltrated-model survival: substitution may sustain a controller while changing model quality, identity or autonomy.

The blocked public-target case remains an attempted use, while the tool-setup case remains preparation. Combining them into a completed autonomous attack would discard the measured outcomes. For resource acquisition, a useful extension would count answered turns, actual service limits and time to loss of access. A sensor can reveal workflow design without observing downstream success, especially when it blocks completion. This source supports a route and attempted integration; it supplies neither global compute inventory nor an acquisition probability. Tests should distinguish successful backend calls from completed actions on the client's separate execution environment.

## Key numbers

- Three operators (^f1), 150 tool definitions (^f3), 18 third-case requests (web-auditor section).

## Methods and limits

Honeypot request capture and comparison. No delivered-token total, GPU census or completed public-target compromise.
