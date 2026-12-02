---
type: "source"
kind: "report"
title: "Google VRPs in Review – 2025"
author: ["Mendez, Tony","Göhmann, Dirk"]
issued: "2026-03-11"
publisher: "Google Bug Hunters"
link: "https://bughunters.google.com/blog/google-vrps-in-review-2025"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Google VRPs in Review – 2025

**Provenance.** Official annual review; read the public article API's original Markdown after the normal page/helper yielded a JavaScript shell. API metadata gives March 11; the [short overview](https://blog.google/security/vrp-2025-year-in-review/) is dated March 31. Originals saved as downloads/google-vrps-2025-api.json and -body.md. Read AI, event and relevant OSS sections.

**Who is behind it.** Google's technical programme manager and technical writer describe their employer's own rewards and security results. Programme accounting is original but unaudited here.

## Facts
- Google reports over $350,000 since dedicated AI VRP launch and over $890,000 for AI rewards in 2025: "bringing our 2025 AI reward total to over $890,000" (AI). As of this 2026 review of 2025; original paid-amount claim. The dedicated programme is a subset, not an additional total to add. ^f1
- Tokyo's April 2025 AI bugSWAT generated over 70 valid reports and $400,000 rewards (AI: "over 70 valid reports"). Same as-of; original event result. The earlier highlights say 70-plus filed; the dedicated AI section labels them valid. Treat event awards as overlapping annual activity. ^f2
- The review credits Nassi, Cohen and Yair's [Invitation Is All You Need](https://arxiv.org/abs/2508.12175) with accelerating additional Gemini defenses (AI: "accelerated rollout"). Same as-of; developer attribution, original underlying study not read in this pass. ^f3
- The OSS section records external prompt injection against Gemini's issue-triage workflow and says submitted findings informed organization-wide workflow controls (OSS: "org-wide controls"). Same as-of; original remediation account; no individual reward or AI share of OSS totals given. ^f4

## Views
- Google calls live collaboration the fastest hardening route (AI); no controlled comparison establishes that ranking. ^v1

## Summary
This updates the library's October 2025 $430,000 cumulative figure with a differently scoped 2025 annual total. It also links paid outside research to named defense work. Payment claims do not establish durable fixes or independent retesting. The broad $17 million annual VRP total covers all domains and must not be called AI spending.

## Key numbers
- >$890k annual AI, including >$350k postlaunch; Tokyo $400k/70-plus valid reports (AI; f1–f2).

## Methods and limits
Company accounting, no transaction ledger or exhaustive report-to-patch crosswalk. Programme categories and overlapping events prevent simple addition.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Google VRP 2025 - Paid Rewards Are Not Effectiveness Estimates

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Complete main article read; extended post and linked program/legal terms uninspected.

### Who is behind it

Google reports its own program outcomes; this is not an independent audit.

### Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Google reports awarding over $17 million to over 700 researchers in 2025, "across all of our programs" (opening overview). ^c1-imp-34-f1

- The "new, dedicated AI VRP" launched in 2025, previously organized within Abuse VRP (§VRP Highlights in 2025). ^c1-imp-34-f2

- April's Tokyo AI bugSWAT yielded "70+ reports filed" and "over $400,000 in rewards issued" (§VRP Highlights in 2025, bugSWAT bullet). ^c1-imp-34-f3

### Views and limits

Analyst assessment: these are reported payments, not advertised reward ceilings. The annual total is program-wide, not AI-only; event amounts must not be added to that aggregate. Filed reports do not establish counts of validated, unique or individually rewarded vulnerabilities. Paid rewards alone establish neither repair effectiveness nor avoided harm. No legal safe-harbor conclusion follows from unread terms. ^c1-imp-34-v1

### Bibliography verification

Metadata checked against the primary page; no DOI or arXiv identifier supplied.
