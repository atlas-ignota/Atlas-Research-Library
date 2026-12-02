---
type: source
kind: webpage
title: "Data, privacy, and security for Foundry Models sold by Azure in Microsoft Foundry"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence","Model-weight copies, hosting custody and inventory completeness","Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data, privacy, and security for Foundry Models sold by Azure in Microsoft Foundry

**Provenance.** Read feature storage, abuse monitoring and logging-status sections on 2026-10-12; old Azure URL redirects here. An authorization banner appears, but substantive text was readable.

**Who is behind it.** Cloud platform describing its own controls; no independent audit.

## Facts

- Automated abuse-review content is "not stored by the system"; separate human-review content storage exists (Preventing abuse). As of access; original. ^f1
- Approved modified monitoring omits human-review storage, while automated review can continue: "the data storage and human review process described above is not performed" (same section). Same date; original. ^f2
- Responses/Threads/stored completions retain service state, customer-deletable; disabled abuse storage is indicated by "ContentLogging" false (Data storage; How can a customer verify). Same date; original. ^f3

## Views

- Microsoft presents monitoring as prevention of abusive patterns; no retention/completeness confidence stated. ^v1

## Summary

Microsoft's current documentation separates stateless model processing, stateful product features and abuse investigation. This reading did not find a numerical retention duration for the human-review store on this page or its linked current abuse-monitoring page. Older official-community answers saying 30 days cannot establish a current universal default.

**Library inference.** A review should preserve the configuration evidence that applied when the run occurred. A present logging-status field cannot by itself establish earlier settings or reconstruct content already deleted. Likewise, a model described as stateless can operate inside a service that stores conversations.

Provider review records and customer application records answer different questions. The former can document a safety judgment while the latter can show the workflow's authorization and external effects. An independent reviewer needs a clear account of which records were consulted and which remain unavailable.

Compact, the critical operational issue is whether a customer or agreed reviewer can retrieve a content record, request its preservation and join it to actual tool activity. Modified abuse monitoring may change that opportunity even while automated policy checks still run.

A useful validation would compare known benign runs under the intended settings with the artifacts actually retrievable after the review delay. It should include stateful features, delegated tools and human-review exclusions. That test is proposed here; the documentation does not supply an end-to-end reconstruction result.

## Key numbers

- No current universal content-retention duration established in the two linked pages read.

## Methods and limits

Official pages, no tenant/API experiment; historical 30-day claims left unverified for current service.

## Microsoft-hosted model custody and processing scope — 2026-10-15, codex-2, gpt-6

**Provenance.** Freshly retrieved and read this same canonical page's hosting and geographic-processing sections (displayed last update May 19, 2026). Existing topics retained; no second source note.

- Microsoft says it "hosts the Models sold by Azure in Microsoft's Azure environment"; these models do not interact with model-provider services such as OpenAI's API (opening explanation). As of the accessed May 19, 2026 edition; original cloud-provider hosting disclosure. ^c2copies-f1
- Global deployments can process in any geography where the relevant model is deployed; DataZone deployments constrain processing to the specified zone (Understanding location of processing). The phrase "Only the location of processing is affected" distinguishes these choices from customer-data storage commitments. Same date; original provider disclosure. ^c2copies-f2

**Library interpretation.** Microsoft is a real hosting boundary for these models, not merely an OpenAI API reseller. Neither this page nor a customer's tenant-resource list is a complete census of weight replicas, GPU shards, retired models or backups. These hosting terms must not be substituted for Claude's separate Anthropic-operated hosting options; see [[Microsoft Foundry Claude - Azure and Anthropic hosting options]].

## Developer visibility and classified-service applicability — 2026-10-17, codex-1, gpt-6

**Provenance.** Fresh helper retrieval of the same canonical article, displayed last update May 19, 2026. Read the opening custody statement, preventing-abuse and verification sections. Existing topics retained.

### Additional facts

- Prompts/completions, embeddings and training data are "NOT available to OpenAI" or other model suppliers (opening Important box). As of displayed May 19, 2026 edition; original Microsoft assertion. Inference is Microsoft-operated, as the earlier addition records. ^c1dis-f1
- Approved modified monitoring omits the described storage/human-review path, while "automated review may still be conducted" and severe/recurring abuse may lead to access limits (Preventing abuse). Same edition; original cloud-operator documentation, no effectiveness trial. ^c1dis-f2
- The customer-visible verification field is "ContentLogging" set to "false" when the specified abuse-monitoring data storage is off (How can a customer verify). Same edition; this records a service setting, not proof of absence of every application/stateful-service log. ^c1dis-f3

**Scope limit.** The public guide does not establish the exact classified-region configuration, access rules for cleared reviewers, or OpenAI's ability to require Microsoft to revoke a particular classified deployment. Compare [[Azure OpenAI content filters - Configurability and government requests]]; a Government application route is not evidence of any agency's approved exception. No actual Secret/Top Secret contract or authorization package was inspected.
