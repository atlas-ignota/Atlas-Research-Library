---
type: "source"
kind: "report"
title: "Supervisory Briefing on Algorithmic Trading in the EU"
author: ["European Securities and Markets Authority"]
issued: "2026-02-26"
publisher: "ESMA"
link: "https://www.esma.europa.eu/sites/default/files/2026-02/ESMA74-1505669079-10311_Supervisory_Briefing_on_Algorithmic_Trading_in_the_EU.pdf"
report-number: "ESMA74-1505669079-10311"
accessed: "2026-10-13"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads", "Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Supervisory Briefing on Algorithmic Trading in the EU

**Provenance.** Parallel reader read supervisory results, algorithm identification and outsourcing/governance sections. Primary regulator report found through current enforcement searches; parent wrote note.

**Who is behind it.** ESMA synthesizes its 2024 Common Supervisory Action and national supervisors' experience. Primary supervisory evidence and policy guidance; not an independent representative audit of all trading firms.

## Facts
- ESMA reports "most investment firms have integrated PTCs" (§6, p.2), but implementation and governance diverge. Original regulator synthesis of 2024 supervision, published February 26, 2026. ^f1

## Views
- ESMA says "regulatory accountability cannot be transferred" (§37, p.8), including outsourced and foreign-provider chains. This is its interpretation/supervisory expectation. ^v1
- Outsourcing control should permit suspension/termination "without dependence on the third-party provider’s consent or intervention" (§42, p.9). ESMA also warns embedded algorithms may be under-reported and strategy definitions impair attribution (§§18,21–23). ^v2

## Summary
ESMA's briefing shows substantial adoption of pre-trade controls alongside incomplete and uneven implementation. It discusses how algorithms are classified and reported, and reasserts the regulated firm's responsibility through supplier chains.

**Lane interpretation.** This is a useful test of the strongest legal analogue for agent attribution. Years of requirements can create real controls and records without making every operational boundary reliable.

An adoption assessment should ask whether operators identify the relevant systems, keep accurate records and retain intervention capacity when a supplier is involved. If algorithm definitions differ, an inventory can appear complete while omitting behavior the supervisor intended to cover. General-purpose agents may create a similar classification problem, but this source does not demonstrate that extrapolation.

The outsourcing discussion suggests a concrete procurement criterion: verify that the accountable organization can exercise the promised intervention independently of the vendor's willingness to assist. That criterion should be tested under adverse conditions and with the actual downstream resources involved. Credential denial, suspension of a financial action and termination of a running agent remain distinct controls.

These are this lane's evaluation implications. ESMA supplies observed supervisory concerns and expectations, not a universal success or failure rate. Its nonbinding briefing also should not be reported as newly enacted law.

## Key numbers
- 2024 supervisory action informing a February 26, 2026 briefing (§6).
- No population-level attribution completeness figure retained.

## Methods and limits
Nonbinding guidance (§3) drawing on regulatory supervision. Qualitative concerns do not quantify evasion or current-operator verification. Full text wanted.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Reread the existing official-document full text, especially §§1–7, and followed the 2024 Common Supervisory Action into original Irish, Finnish and Dutch national findings. This addition distinguishes that evidence from the briefing's supervisory expectations; the existing topics are preserved.

### Facts

- The 2024 CSA followed the 2022 Nordic flash crash (§5, p.1). ESMA reports that "most investment firms have integrated PTCs" but practices were "not always robust" (§6, p.2). Original ESMA synthesis, published 26 February 2026; it gives no sampled-firm total, deficiency rate or measured stop time. ^f20261017c1-1
- The briefing is "non-binding" (§3, p.1). Its detailed control, testing and outsourcing expectations should therefore be recorded as supervisory guidance, rather than new binding requirements or observed test outcomes. Original source-status statement, 26 February 2026. ^f20261017c1-2

### Related evidence and limits

[[AFM 2025 - Pre-trade control implementation and scope of CSA]] explicitly says effectiveness assessment fell outside the CSA's scope; its national component covered four proprietary firms. [[CBI 2025 - Conduct Risk Assessment of Pre-Trade Controls]] records some absent/ad hoc testing and weak training, but discloses no denominator and covers manual as well as algorithmic trading. [[FIN-FSA 2024 - Pre-trade control thematic assessment]] distinguishes claimed regular testing from one respondent's never-retested underlying processes and parameters. These are national components of the same supervisory lineage, not three independent confirmations of an EU-wide failure rate. None supplies command-to-completed-cancellation latency.
