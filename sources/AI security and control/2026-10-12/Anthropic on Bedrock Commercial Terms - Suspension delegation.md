---
type: source
kind: webpage
title: "Anthropic on Bedrock - Commercial Terms of Service"
author: ["Anthropic"]
issued: 2025-08-18
publisher: "Anthropic; hosted by AWS"
link: "https://aws.amazon.com/legal/bedrock/third-party-models/"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Frontier developer decision powers and external constraints","Cloud-provider safeguards and enforcement coverage","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Anthropic on Bedrock - Commercial Terms of Service

**Provenance.** Read the Anthropic section of AWS's current model terms and the January 2024 Anthropic PDF, especially §§A–B/H.3 in the latter. Other version of this work: https://www-cdn.anthropic.com/files/4zrzovbb/website/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc.pdf .

**Who is behind it.** Anthropic's terms on a separate host. Provider-drafted rights, not an independent demonstration of integration or latency.

## Facts

- Historical delegation: "Anthropic may require that AWS suspend Customer’s access" (§H.3.a, PDF p.4). As of January 2024; original contractual text. Restoration likewise requires Anthropic to request AWS to restore access (§H.3.b). ^f1
- The current version says "Anthropic may suspend Customer’s access" (§I.3.a, Anthropic section). As of August 18, 2025; original terms. This wording change predates the incidents. ^f2
- Historical visibility limits: the delivered technology "does not give Anthropic access" to the customer's AWS instance, prompts or outputs (§B, PDF pp.1–2). January 2024 version; original terms, not a claim about today's full architecture. ^f3

## Views

No separate recommendation.

## Present standard terms versus classified arrangements — 2026-10-17, codex-1, gpt-6

**Provenance.** Re-read the current AWS-hosted Anthropic section, explicitly labeled August 18, 2025, especially D.2 and I.2–I.4. Original topics retained; no duplicate note.

### Additional facts

- D.2 requires customers to "cooperate with reasonable requests for information" to support Usage Policy compliance, including identity and service-use verification. As of August 18, 2025 edition; original contractual provision, not evidence of direct prompt access. ^c1dis-f1
- I.2 gives Anthropic a convenience-termination route with "30 days prior Notice"; I.3 reserves suspension for specified risk, policy/legal violations and vendor dependency loss. Same edition; original standard contractual rights, no executed classified exception inspected. ^c1dis-f2

**Scope and operator limit.** The current standard terms do not establish a classified government's signed terms, give a complete safety-classifier design or prove a direct Anthropic runtime switch. AWS's separately read operator comparison identifies Bedrock as AWS-operated, whereas Claude Platform on AWS is Anthropic-operated: https://docs.aws.amazon.com/claude-platform/latest/userguide/cpa-vs-bedrock.html . Do not infer operator identity from AWS hosting alone. For the actual classified technical boundary, see [[Claude Gov operational safeguards - Ramasamy declaration June 2026]]; its account of no technical shutdown ability is distinct from a standard commercial suspension entitlement.
