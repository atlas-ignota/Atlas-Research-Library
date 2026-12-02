---
type: source
kind: webpage
title: "Activating AI Safety Level 3 protections"
author: ["Anthropic"]
issued: 2025-05-22
publisher: "Anthropic"
link: "https://www.anthropic.com/news/activating-asl3-protections"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers","Model-weight and datacentre security engineering","Insider controls in nuclear and classified programmes","Insider threats and access controls at AI organisations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Activating AI Safety Level 3 protections

**Provenance.** Anthropic's deployment announcement, read to establish an operating owner for weight-security controls.

**Who is behind it.** The developer assesses its own protections. ASL-3 is its own standard, not a RAND SL3 audit.

## Facts
- Anthropic reports "two-party authorization for model weight access" (Security). As of 2025-05-22; original operator claim. It also lists binary allowlisting and change management. ^f1
- It states "we have implemented preliminary egress bandwidth controls" (Security). As of publication; original claim; cap values and hardware enforcement are not disclosed. ^f2

## Views
- Anthropic expects tighter outbound limits to make exfiltration before detection difficult (Security). This is a forward-looking assessment; footnote 6 excludes novel nation-state chains and sophisticated insiders from scope. ^v1

## Audit scope and RAND comparison — 2026-10-15, codex-1, gpt-6

**Provenance.** Read the announcement and accompanying [May 2025 implementation report](https://www-cdn.anthropic.com/807c59454757214bfd37592d6e048079cd7a7728.pdf), especially §§3.1–3.3 and Appendix B. Kept both together; this is the detailed report supporting the same announcement.

### Facts

- Anthropic reports previous third-party audits of its "initial ASL-3 design of controls" (§3.2.6, printed p.16). As of May 2025; original operator account. It does not publish an assessor, opinion, RAND grade or completed control-effectiveness results here. ^f3
- Security staffing was "5.2%" (§3.2.4, p.16). As of May 2025; original company count, including security-adjacent roles. ^f4

### Summary

The report describes operating controls across six attack categories, including temporary multiparty weight access, endpoint allowlisting and reviewed code changes. It maps measures to Anthropic's own ASL-3 criteria. It reports external design review and general compliance certifications, while further external assessment remains planned. This supports implementation and review claims without establishing RAND SL3 achievement.

### Key numbers

- Six attack categories (§3.1.3, pp.12–13); staffing: ^f4.

### Methods and limits

Developer self-report. Sophisticated insiders and advanced state attackers are excluded (§3.1.1, p.12); ASL-3 and RAND SL3 are distinct specifications.

## 2026-10-17 — codex-1 — gpt-6 — Threshold decisions and follow-through

**Provenance.** Read the official May 2025 implementation report, especially abstract, §§1.2,2.2,3.2–3.3 and appendices. Same work and announcement as above; no duplicate note. Launch date is May 22, 2025 from the announcement.

### Facts

- Opus 4 activation was precautionary: “could not rule out the need for the ASL-3 Standard” (abstract, p.2). Original May decision; the company had not affirmatively determined CBRN-3 was reached. Sonnet 4 remained under ASL-2 (§1.2 footnote 2, p.5). ^f-c1-20261017-1
- Real-time classifier guards “are deployed for Claude Opus 4” (§2.2.1.1, p.7). Initial coverage focuses on biological weapons (footnote 6). Offline monitors, a continuing bounty and threat intelligence complement them (§2.2.2). Original May implementation claims. ^f-c1-20261017-2
- The report lists “more than 100 new controls” (§3.2, p.13), including preliminary egress limits, temporary two-party weight access, allowlisting and reviewed changes. As of May; original operator claim, with effective low egress thresholds still a future objective (p.14). ^f-c1-20261017-3
- Anthropic says “we may resume operating under ASL-2 protections” if further testing shows them sufficient (§1.2, p.5). This is a stated option, not evidence that protections were actually removed. ^f-c1-20261017-4

### Summary and limits

The initial event is a cannot-rule-out decision followed by claimed simultaneous deployment and security measures. Design audits and ordinary certifications are reported, while continuing assessment of effectiveness remains prospective. The public record here lacks an independent opinion that every ASL-3 measure was effective on every host at launch. The separate [[AI Safety Level 3 Deployment Safeguards Report - May 2025]] supplies the detailed misuse argument; [[Boundary Point Jailbreaking of Black-Box LLMs]] later tests a defense component.

