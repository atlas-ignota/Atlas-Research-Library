---
type: source
kind: webpage
title: "Abuse monitoring"
author: ["Google Cloud"]
issued: 2026-10-09
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/abuse-monitoring"
accessed: 2026-10-12
license: "CC BY 4.0; code samples Apache 2.0"
tier: 2
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Abuse monitoring

**Provenance.** Read ordinary monitoring, Advanced AI and partner-model sections; page's displayed update date is October 9, 2026. Located older Vertex guidance, then current platform documentation.

**Who is behind it.** Cloud/model service provider describing its own safety records.

## Facts

- Ordinary suspicious-prompt logging retains "up to 90 days"; Google Cloud Master Agreement customers are exempt from that prompt logging by default (Abuse monitoring). As of update; original. ^f1
- Advanced AI logs all prompts/responses "up to 30 days"; opt-out may be unavailable and logs lack CMEK (Advanced AI safety). Same date; original. ^f2
- Some Claude models require sharing retained content with Anthropic: "enable sharing this data with Anthropic" (Partner-specific terms, Data retention). Same date; original cloud policy implementing vendor conditions. ^f3

## Views

- Google says retained records support abuse investigation; confidence and completeness unstated. ^v1

## Summary

The current page separates suspicious-activity monitoring from a designated Advanced AI regime. It also identifies partner terms. This is not one default shared by all models and contracts. The advanced scope includes named Claude model families and certain other Claude use when a specified advanced flag is enabled; the exact model/feature configuration must be checked on the page before applying it.

**Library inference.** A review cannot infer retention from a provider's brand alone. The evidence inventory needs the contract regime, model designation, feature flags and content-sharing route used by the particular run. Those inputs determine which organization might hold relevant artifacts and which permissions govern access.

The same distinction matters for incident communications. Records held in the cloud provider's environment and information shared with a model developer can be separate copies with different practical custodians. A reviewer needs to know which copy was consulted, what it contained and whether any filtering or delay occurred.

A content-retention promise is also distinct from an available customer trace. Safety investigation records may serve the provider's enforcement process without offering a routine customer export. An independent incident compact therefore needs explicit access and preservation arrangements rather than assuming abuse monitoring creates a shared evidence repository.

A useful next test would follow a benign flagged run through custody, retrieval and expiry on a specified model/contract combination. This source does not perform that test.

## Key numbers

- Ordinary suspicious prompts up to 90 days; Advanced AI content up to 30 (^f1–^f2).

## Methods and limits

Current official policy; no logged-run test. Older Vertex search results are version leads, not this snapshot.

## 2026-10-19 - codex-2 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the current October 15, 2026 revision via the old Vertex AI URL, which redirects to this same work. The new Google Frontier Models subsection and the scope headings are now relevant.

### Facts

- Ordinary monitoring identifies "Google's Generative AI Services." (Abuse monitoring). As of 2026-10-15; original scope, not an assertion about every customer-deployed model on platform infrastructure. ^f-c2-20261019-1
- The current page separately identifies "Non-Google Advanced AI models" and requires project consent before designated Advanced AI models can be enabled (that section; Access consent and administrator controls). Same date; original distinction. ^f-c2-20261019-2

### Limits for the infrastructure question

The page describes automated classifier investigations and possible suspension under specified service/contract regimes. Neither its general heading nor its placement under Model Garden demonstrates that all self-deployed customer weights are logged. No aggregate enforcement count or detection recall is reported in the sections read. The ordinary regime still describes suspicious-prompt logging up to 90 days and the Master Agreement exemption; the added Frontier subsection is a separate regime. ^v-c2-20261019-1
