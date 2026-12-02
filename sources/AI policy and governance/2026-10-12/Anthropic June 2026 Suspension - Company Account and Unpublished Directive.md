---
type: source
kind: post
title: "Statement on the US government directive to suspend access to Fable 5 and Mythos 5"
author: ["Anthropic"]
issued: 2026-06-12
publisher: "Anthropic"
link: "https://www.anthropic.com/news/fable-mythos-access"
accessed: "2026-10-14"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI chip export controls and smuggling","US-China AI dialogue and crisis communication","International AI partnerships and model-access restrictions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: unknown
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Anthropic June 2026 Suspension - Company Account and Unpublished Directive.md"
---

# Statement on the US government directive to suspend access to Fable 5 and Mythos 5

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Opening chronology and compliance paragraphs, safeguard discussion and closing policy position; original directive and underlying technical report not read.

**Who is behind it.** Anthropic is the affected model provider and disputes the restriction. Its account directly establishes its announced response and position; it has a commercial interest in restoration. Government reasoning and relative model safety are not independently established here.

## Facts

- Anthropic reports receiving a directive restricting access by foreign nationals, including employees inside and outside the United States, at the stated time. "5:21pm (ET)" (Opening paragraphs). As of 2026-06-12. Original company account of receipt and scope; directive not reproduced. [Source](https://www.anthropic.com/news/fable-mythos-access). ^f1
- Anthropic says its compliance response disables both models for every customer while other models remain accessible. "all our customers" (Opening paragraph). As of 2026-06-12. Original announcement of the provider's response; not independently tested. [Source](https://www.anthropic.com/news/fable-mythos-access). ^f2

## Views

- Anthropic argues that the reported narrow bypass does not justify withdrawal and supports transparent statutory powers to block unsafe deployments. It reasons that comparable behavior is available from other models; that safety comparison remains a company assessment, with no independent technical audit in this import. [Source](https://www.anthropic.com/news/fable-mythos-access). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The supplied draft treats this statement as evidence about an intervention's implementation and the affected company's position. Its central distinction is between a reported restriction on foreign nationals and Anthropic's operational decision to interrupt access for every customer. The two checked passages support that distinction. A universal interruption cannot, by itself, establish that the directive required an equally universal legal prohibition. The identity and location conditions reported by the company are relevant to implementation costs, especially when a provider must act immediately.

The draft additionally reports that the company received little detail about the national security concern and disagreed with the technical grounds for intervention. Those descriptions reflect an interested party's account rather than a published government order or an independent safety assessment. Anthropic's claims about safeguards and comparable capabilities elsewhere deserve separate evaluation before they become premises for judging proportionality.

The statement supplies a concrete example of how a targeted access rule can spill into broad service disruption. It also raises questions about review standards, technical disclosure and verification infrastructure. This note does not settle the statutory basis of the directive, the accuracy of its rationale, or the comparative safety of the two models. The source's date and company perspective should travel with any citation; later restoration announcements describe a different stage of the episode.

## Key numbers

- Receipt at 5:21pm ET; two named models suspended (opening paragraphs; Facts f1–f2).

## Methods and limits

- Company announcement; original directive, government rebuttal and underlying safety evaluation unavailable in the inspected page. Do not identify this directive with Executive Order 14409 merely because both concern frontier AI.

## Shutdown-dependence check, 2026-10-14

Codex-1 re-read the complete substantive statement for the infrastructure-dependence question. The company expressly says it is complying with the legal directive while withdrawing both models; the opening paragraph says other Anthropic models remain accessible. Its compliance declaration is "We are complying with the government’s legal directive" (closing compliance paragraph; original company account, as of 2026-06-12). This is consistent with intervention despite customer disruption, but does not identify the unpublished instrument's precise statutory basis, the official who issued it, or a governmental service-loss calculation. No passage says an available fallback changed willingness to order shutdown. See the separate restoration account for the company's later nationality-verification explanation; these are stages of one episode, not independent cases. The company's account of model safety and proportionality remains interested advocacy.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts checked against primary text; broader synthesis explicitly follows the supplied draft.

## 2026-10-15 — codex-1 — gpt-6: observed downstream withdrawal effects

**Provenance.** Re-read the complete substantive June 12 statement and June 30/July 1 redeployment account from official pages/helper text. Added new downstream originals rather than duplicating these two existing developer publications.

### Facts

- The company says models outside Fable 5/Mythos 5 remain accessible: "Access to all other Anthropic models will not be affected." (June 12 opening paragraph). As of June 12, 2026; original developer account, not independently probed. This is availability of alternatives, not evidence customers automatically used them. ^c1api-f1

### Views and downstream checks

- **Library inference:** [[Netlify AI Gateway Fable 5 suspension - failed requests June 2026]] independently records failed Fable requests, while [[LLM Gateway Fable 5 suspension - both host routes and HTTP 410]] records disabled Anthropic/Bedrock routes, HTTP 410 for pinned calls and model exclusion from fallback selection. These support operational propagation beyond a developer announcement, but give no affected-customer fraction, successful replacement count or switch-time distribution. LLM Gateway calls its own reason a usage-policy matter; the precise legal causal connection is not established. ^c1api-v1
- **Library inference:** Netlify's June 15 incident closure does not prove Fable restoration on June 15. Its text merely says resolved; the existing [[Redeploying Fable 5 - Restoration and Proposed Government Collaboration]] dates first-party restoration July 1 and separates partner-route restoration. Do not repeat an aggregator's inferred 49-hour model outage as an observed recovery measurement. ^c1api-v2

