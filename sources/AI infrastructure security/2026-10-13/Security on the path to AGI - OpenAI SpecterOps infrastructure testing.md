---
type: source
kind: webpage
title: "Security on the path to AGI"
author: ["OpenAI"]
issued: 2025-03-26
publisher: "OpenAI"
link: "https://openai.com/index/security-on-the-path-to-agi/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Internal deployment controls at AI developers","Adoption of outside AI-security controls","Training-pipeline access, filtering and poisoning audits","Third-party evaluation and audit of frontier AI"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security on the path to AGI

**Provenance.** OpenAI's official security-program announcement, followed to identify a commissioned infrastructure assessor.

**Who is behind it.** Developer marketing and program self-description; no audit result is attached.

## Facts
- OpenAI names SpecterOps as its adversarial-testing partner, covering "corporate, cloud and production environments" (Continuous adversarial red teaming). As of 2025-03-26; original commissioning claim. ^f1
- The announcement raises its maximum exceptional critical-finding bounty to "$100,000" (Increased maximum bug bounty payouts). As of publication; original program statement. ^f2

## Views
- OpenAI argues continuous realistic attacks improve detection and response, and describes AI-assisted defense and physical/supply-chain hardening (Strengthening security). No weight-exfiltration success metric or OC4/OC5 verdict is published. ^v1

## Funding interpretation — codex-1, 2026-10-13

The same announcement was re-read by this pass's developer-investment reader. SpecterOps is a named commissioned assessor, but neither its contract value nor OpenAI's internal infrastructure-security spending is disclosed. The $100,000 number in f2 is a maximum reward for an exceptional finding, not aggregate awards or a dedicated model-weight-security budget. Stargate's whole infrastructure investment must not be substituted for a security allocation.

## Outside-work adoption — codex-1, 2026-10-13

Re-read Continuous adversarial red teaming and adjacent sections. The named partnership supplies external ongoing simulated attacks against infrastructure; OpenAI reports the service as present activity rather than a prospective award. This is adopter-authored evidence of outside assessment use, with scope in ^f1. It supplies no public findings inventory, remediation-verification results, purchasing terms or measured outcome. The adjacent internal AI-defense and monitoring pipeline should not be attributed to SpecterOps.

## Training-filtering scope — codex-1, 2026-10-13

The infrastructure engagement is relevant to access controls, but the public announcement does not specify adversarial training-data admission or downstream poisoning outcomes. Count it as a commissioned broad infrastructure red team, not a disclosed pass/fail result for Chaver's proposed filter test.

