---
type: topic
title: "AI security remediation workflows and verification"
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# AI security remediation workflows and verification

**Scope.** AI-assisted security engineering workflows, temporary engineering allocations, runtime reproduction, patch review, release cohorts and evidence that a merged repair reached deployment. AI vulnerability discovery, maintainer triage and deployed fixes retains discovery/triage funnels and maintainer capacity; ICS vulnerability disclosure to deployed fix covers industrial deployment constraints.

**Read this first.** This organizes existing library source-note readings and attributed evidence transferred from [[AI vulnerability discovery, maintainer triage and deployed fixes]]. Their editions, sampling, attribution and reading limits remain attached. No primary publication, artifact or operational outcome was independently rechecked in this organizer run.

## Overview

- **Release aggregates need their own cohort and attribution boundary.** Mozilla reports 271 initial-evaluation fixes; Chrome's 1,072-bug release total is not wholly attributable to Big Sleep. [Mozilla f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/The%20zero-days%20are%20numbered%20-%20Mozilla.md) [Chrome f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Stronger%20with%20every%20update%20-%20Chrome%20security%20in%20the%20AI%20era.md)

- **A published production workflow does not measure every repair outcome.** Microsoft reports MDASH use by its security teams, while Cloudflare's remediation statement supplies no per-fix count or date. [Microsoft f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Defense%20at%20AI%20speed%20-%20Microsoft%20MDASH%20production%20findings.md) [Cloudflare f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Project%20Glasswing%20-%20what%20Mythos%20showed%20Cloudflare.md)

- **Generated patches and a disclosure policy leave separate acceptance and deployment questions.** Aardvark prepares human-reviewed patches; OpenAI's outbound policy specifies review and publication terms, rather than audited compliance. [OpenAI 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Introducing%20Aardvark%20-%20disclosure%20and%20validation%20claims.md) [OpenAI policy f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/OpenAI%20outbound%20coordinated%20disclosure%20policy.md)

- **OpenAI distinguishes engineer allocation, runtime validation and proposed deployed-fix retesting.** Its two November accounts report a 25% product-engineer sprint and selected-service validation metrics, without independently verified fleet remediation. [Security sprint f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Preparing%20Our%20Next%20Security%20Sprint%20-%20Engineering%20Allocation%20and%20Evidence%20Limits.md) [Defense Factory f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md)

## Facts

### Production workflows and release cohorts

- **Chrome Security Team (2026-07-30).** Chrome 149–150 fixed 1,072 security bugs: "we have fixed 1072 security bugs" (same section). Original release aggregate; not all attributable to Big Sleep. [Chrome Security Team 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Stronger%20with%20every%20update%20-%20Chrome%20security%20in%20the%20AI%20era.md)

- **Chrome Security Team (undated).** Q3 reports "3,138 security bugs fixed so far in 2026" (Exploit Defense). As of Q3 2026; original total, not an exclusively AI-discovered count. [Chrome Security Team undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Chromium%20Security%20Quarterly%20Updates%20-%202026%20adoption%20and%20fixes.md)

- **Holley (2026-04-21).** Firefox 150 shipped repairs for Mythos findings: "fixes for 271 vulnerabilities identified during this initial evaluation" (opening). As of April 21, 2026; original maintainer account. [Holley 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/The%20zero-days%20are%20numbered%20-%20Mozilla.md)

- **Klarich (2026-05-13).** Advisory cohort was "26 CVEs (representing 75 issues)" (same section); majority of findings came from frontier-model scans. Original release count, not 75 necessarily AI-only issues. [Klarich 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Defenders%20Guide%20to%20Frontier%20AI%20-%20Palo%20Alto%20May%202026%20update.md)

- **Kim (2026-05-12).** MDASH is "being used by Microsoft security engineering teams" (introduction); a few unnamed customers were testing it. As of May 12, 2026; original adoption account. [Kim 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Defense%20at%20AI%20speed%20-%20Microsoft%20MDASH%20production%20findings.md)

- **Bourzikas (2026-05-18).** Reported action endpoint: "remediated where action was needed" (closing process statement). Original claim; no counts or dates for individual repairs. [Bourzikas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Project%20Glasswing%20-%20what%20Mythos%20showed%20Cloudflare.md)

- Akrites describes a workflow in which its SIRT validates severity and merges duplicates, with maintainers and engineers preparing and testing fixes before synchronized disclosure. This is a programme’s documented coordination design, rather than measured throughput, reduced maintainer burden or evidence that all reported findings became deployed repairs. [Akrites workflow f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Akrites%20-%20Patch%20the%20Commons%2C%20Together.md)

- Brown describes Buttercup's standalone release as accepting OSS-Fuzz-compatible repositories with existing harness/build infrastructure and using seven patching agents. Its under-ten-minute demo used an intentionally inserted flaw, without demonstrating arbitrary-repository uptake or a production zero-day. [Brown 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Buttercup%20is%20now%20open-source%20-%20architecture%20and%20portability.md)

- Google's Adkins announced the first 20 Big Sleep-discovered vulnerabilities reported by August 4, 2025. This provider reporting milestone gives no project split, invalid-output denominator or fixed-count endpoint; subsequent reports cannot automatically be assigned to this cohort ([Adkins 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Big%20Sleep%20first%2020%20reports%20-%20Google%20August%202025%20announcement.md)).
- OpenAI's October 30, 2025 Aardvark launch reports ten open-source discoveries with CVE identifiers and a workflow producing Codex-generated, Aardvark-scanned patches for human review. The provider supplies neither a report denominator, fix-time ledger nor proof that those generated patches were accepted upstream ([OpenAI 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Introducing%20Aardvark%20-%20disclosure%20and%20validation%20claims.md)).
- OpenAI's outbound-disclosure policy requires a security engineer to review automated findings before disclosure and a second engineer for human findings. It generally declines bounty participation and commits to no strict publication timeline, with usual consent and listed exceptions. These are self-imposed reporting terms rather than an audit of compliance or verified recipient protection ([OpenAI 2025 policy accessed 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/OpenAI%20outbound%20coordinated%20disclosure%20policy.md)).

### Runtime validation, staffing and deployed-fix evidence

- OpenAI's November 2026 Defense Factory account reports 90.6% accepted ownership and 53 urgent/high-priority first-day closures. Its selected-service runtime reproduction figure is 19.5%, with 0.81% post-validation false positives, but absolute denominators and fleet retest coverage are absent. The account keeps automatic reopening off after merged/deployed gaps and labels deployment retesting a proposed custom integration; issue closure does not establish independently verified deployment. [OpenAI Defense Factory 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md)

- OpenAI says its previous security sprint allocated 25% of product engineers to reproducing findings and preparing patches for review. Its November 2 account separately announces a Cathedral sprint and $1 billion of subsidized defender access over six months. Duration, absolute staffing and finding counts are unspecified; temporary engineering allocation and planned support do not measure installed fixes or independent retests. [OpenAI security sprint 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Preparing%20Our%20Next%20Security%20Sprint%20-%20Engineering%20Allocation%20and%20Evidence%20Limits.md)

## Views

- OpenAI advocates continuous defense using reproducible environments and access to frontier cyber models. The two company accounts do not provide quantified confidence, installed-remediation coverage or independent field validation. [Defense Factory v1](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md) [Security sprint v1](../sources/AI%20infrastructure%20security/2026-11-05/Preparing%20Our%20Next%20Security%20Sprint%20-%20Engineering%20Allocation%20and%20Evidence%20Limits.md)

## Contradictions

- Chrome release totals, Mozilla's initial-evaluation cohort and selected-service OpenAI validation percentages use different populations. They cannot be pooled as one AI-discovery-to-installed-fix conversion rate. [Chrome f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Stronger%20with%20every%20update%20-%20Chrome%20security%20in%20the%20AI%20era.md) [Mozilla f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/The%20zero-days%20are%20numbered%20-%20Mozilla.md) [Defense Factory f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md)

## Key numbers

- OpenAI security sprint: 25% of product engineers, duration and absolute headcount unspecified. [Security sprint f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Preparing%20Our%20Next%20Security%20Sprint%20-%20Engineering%20Allocation%20and%20Evidence%20Limits.md)
- Defense Factory: 90.6% accepted ownership, 53 urgent/high-priority first-day closures, 19.5% runtime reproduction and 0.81% post-validation false positives; absolute denominators and matched cohorts are absent. [Defense Factory f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md)

## Open questions

See the linked parent and neighbouring topics for existing agenda questions. No new Q-note was created.

## Gaps

The reported workflows and release counts do not establish installed fleet coverage, a matched discovery-to-deployment ledger or independently replicated control effectiveness.

## Sources
- [Defense Factory](../sources/AI%20infrastructure%20security/2026-11-05/Defense%20Factory%20-%20Runtime%20Validation%20and%20Deployed-Fix%20Evidence%20Limits.md) · tier 1 · webpage
- [Quarterly Updates — Chrome Security 2026 Q2 and Q3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Chromium%20Security%20Quarterly%20Updates%20-%202026%20adoption%20and%20fixes.md) · tier 1 · webpage
- [Introducing Aardvark: OpenAI’s agentic security researcher](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Introducing%20Aardvark%20-%20disclosure%20and%20validation%20claims.md) · tier 1 · post · 2025
- [Preparing our next security sprint to harden OpenAI](../sources/AI%20infrastructure%20security/2026-11-05/Preparing%20Our%20Next%20Security%20Sprint%20-%20Engineering%20Allocation%20and%20Evidence%20Limits.md) · tier 2 · post · 2026
- [Stronger with every update: How we’re making Chrome and the web safer in the AI Era](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Stronger%20with%20every%20update%20-%20Chrome%20security%20in%20the%20AI%20era.md) · tier 2 · post · 2026
- [The zero-days are numbered](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/The%20zero-days%20are%20numbered%20-%20Mozilla.md) · tier 2 · post · 2026
- [Defender's Guide to the Frontier AI Impact on Cybersecurity: May 2026 Update](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Defenders%20Guide%20to%20Frontier%20AI%20-%20Palo%20Alto%20May%202026%20update.md) · tier 2 · post · 2026
- [Defense at AI speed: Microsoft’s new multi-model agentic security system tops leading industry benchmark](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Defense%20at%20AI%20speed%20-%20Microsoft%20MDASH%20production%20findings.md) · tier 2 · post · 2026
- [Project Glasswing: what Mythos showed us](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Project%20Glasswing%20-%20what%20Mythos%20showed%20Cloudflare.md) · tier 2 · post · 2026
- [Akrites | Patch the Commons, Together](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Akrites%20-%20Patch%20the%20Commons%2C%20Together.md) · tier 3 · webpage
- [Buttercup is now open-source!](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Buttercup%20is%20now%20open-source%20-%20architecture%20and%20portability.md) · tier 2 · post · 2025
- [Big Sleep first 20 reported vulnerabilities — Heather Adkins announcement](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Big%20Sleep%20first%2020%20reports%20-%20Google%20August%202025%20announcement.md) · tier 3 · post · 2025
- [Outbound coordinated disclosure policy](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/OpenAI%20outbound%20coordinated%20disclosure%20policy.md) · tier 2 · webpage · 2025
