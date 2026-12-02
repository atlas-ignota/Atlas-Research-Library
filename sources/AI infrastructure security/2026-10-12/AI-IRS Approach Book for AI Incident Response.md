---
type: source
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Government doctrine and ownership of AI incident response","Rogue AI incident response planning","National AI incident-response mandates and exercises"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
kind: report
title: "AI-IRS Approach Book for AI Incident Response ~ A Foundation for Trustworthy AI ~"
author: ["Japan AI Safety Institute"]
issued: 2026-01-09
publisher: "Japan AI Safety Institute; Information-technology Promotion Agency"
link: "https://aisi.go.jp/assets/pdf/ai-irs_v1.0_en.pdf"
report-number: "Version 1.0"
tier: 1
---

# AI-IRS Approach Book for AI Incident Response

**Provenance.** Original English book reached from the separate [[AI-IRS - AI Incident Response System]] presentation. Read the scope, controllability and societal-implementation sections; a parallel reader read all 42 pages. [Release page](https://aisi.go.jp/activity/activity_security/260109/) verifies January 9; [Japanese edition](https://aisi.go.jp/assets/pdf/ai-irs_v1.0_ja.pdf) and [English summary](https://aisi.go.jp/assets/pdf/ai-irs_summary_v1.0_en.pdf) are versions of the work. On 2026-10-12 the full-text pass checked f1, f2, v1, the p.6 summary citation and the page count (42) against the PDF; all match. The PDF carries no notice; the site footer credits ©2024 IPA, whose terms of use permit quotation and reproduction with the source indicated. Full text: AI-IRS Approach Book for AI Incident Response - Full text.

**Who is behind it.** Japan's government AI Safety Institute, with its secretariat at IPA. The [institutional overview](https://aisi.go.jp/assets/pdf/20260708_AISI_en.pdf), p.7, places IPA under METI/Digital Agency jurisdiction; this was read by the parallel reader. The book promotes an organizational framework, not national enforcement authority.

## Facts

- AI-IRS is "a conceptual framework for extending existing incident response capabilities" (p.4). Original characterization, as of 2026-01-09. ^f1
- It proposes "Immediate disconnection of unauthorized API usage by AI agents" (p.22), with localized stopping and an isolated higher-privilege control interface. Original proposal, same date. ^f2

## Views

- Japan AISI proposes shared incident-response protocols and an early-warning network across organizations (pp.38–39). These are recommendations; no measured confidence or implemented network is reported. ^v1

## Summary

The book extends organizational response around observability and controllability. It considers autonomous-agent anomalies and component dependencies, connecting diagnosis to selective stopping and recovery. It assigns internal governance leadership to CAIOs and CISOs. Detailed implementation guides and procedures remain future work (p.6).

This is an affirmative government-issued AI response framework beyond the US, UK and EU search. Its conceptual status matters when comparing it with a national emergency plan. Selective containment assumes responders can identify and control the relevant components; an escaped deployment may violate those assumptions. An independent exercise would need to test that boundary. The proposed common protocols and warning network are useful institutional leads, but their publication does not show deployment, participation or effective response. The separate May presentation should remain linked rather than treated as an independent adoption result.

Library assessment: selective stopping is a useful target only when the affected unit and its dependencies can be established with sufficient confidence. If an agent can launch work elsewhere or corrupt the observation channel, a locally successful intervention may leave the wider incident unresolved. Conversely, stopping an entire service can impose unnecessary costs when a bounded component is sufficient. The framework makes that tradeoff visible, but does not quantify either risk. An implementation study should state its assumptions about inventory, trusted monitoring and control privileges before comparing localized containment with a broader shutdown.

## Key numbers

- Version 1.0; 42 pages. Relevant response material: pp.19–22 and 38–40. No shutdown-performance result.
- Four quadrants of observability × controllability, from "unmanaged situation" to "Ideal" (p.13, Figure 2); three illustrative scenarios (pp.27–29).
- Conventional incident response has taken "10-15%" of cybersecurity budgets, cited from Forrester's 2024 benchmarks to argue for sustained AI incident-response funding (p.32); a cited figure, not a measurement by the book.

## Methods and limits

Conceptual mappings and illustrative scenarios, without a completed response exercise. Technical control interfaces are design proposals. They do not allocate a national incident commander or compel infrastructure operators. The three scenarios are explicitly "hypothetical cases" (p.26), and their "Ideal State" outcomes are illustrations, not results. Full text: AI-IRS Approach Book for AI Incident Response - Full text.
