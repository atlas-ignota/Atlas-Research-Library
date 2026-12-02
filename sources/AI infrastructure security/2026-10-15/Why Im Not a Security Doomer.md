---
type: source
kind: post
title: "Why I'm Not a Security Doomer"
author: ["Brundage, Miles"]
issued: 2025-03-11
publisher: "Miles's Substack"
link: "https://milesbrundage.substack.com/p/why-im-not-a-security-doomer"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Why I'm Not a Security Doomer

## Provenance

Found through SL5-feasibility searches; read downloaded article, checking cost passages separately. Page supplies date/byline; no identifier located.

## Who is behind it

Brundage writes after leaving OpenAI; see [[My Recent Lecture at Berkeley and a Vision for a CERN for AI]]. Personal advocacy, not an audit.

## Facts

- The proposal makes weight removal depend on "multiple parties signing off" (A realistic vision of success). As of March 2025; original target, not demonstrated protection. ^f1
- The cost argument uses a hypothetical "50%" research/product slowdown (Costs matter). As of March 2025; original illustration, not measured overhead. ^f2

## Views

- Brundage accepts research friction and talent loss, but favors protecting selected weights through constrained interfaces and hardware, with weaker protection for algorithmic ideas. Qualitative confidence. ^v1
- He argues government-led R&D, shared designs and pilots can spread costs; the weight-security learning curve is unknown (Costs can be driven down and shared). ^v2

## Summary

Large files and limited legitimate need for direct access favor selective custody. Secure APIs, confidential computing and repeated adversarial tests are priorities.

## Key numbers

- His 50% slowdown example is hypothetical (Costs matter), not a measured security tax. No budget is supplied.

## Methods and limits

Analogy and intuition; no system evaluation. Key custody and nuclear-security comparisons cannot establish SL5 feasibility for dynamic AI workloads.

## 2026-10-17 — codex-1 — gpt-6 (Codex): why weights differ from research secrets

**Provenance.** Read the complete original article through fetch-source, including the distinct arguments about staff mobility, research friction and distillation.

### Views

- Brundage says “people move between companies all the time, bringing secrets with them” (Security is costly in AI). He regards secrecy over ideas as costly because compartmentalization reduces the researchers able to contribute. This is his assessment, not a measured diffusion rate. ^c1-20261017-v1
- He favors selectively protecting weights because large files impose an exfiltration burden and most legitimate users need useful interfaces rather than arbitrary direct reads (Model weights are weighty). Algorithmic details are smaller and conversation-dependent; he does not offer an empirical estimate of how often either asset is lost. ^c1-20261017-v2
- Brundage treats distillation as an important alternative acquisition route but rejects assuming it always yields the same capability; he explicitly says he has not seen conclusive demonstration of R1 being based on o1 distillation (Model weights are weighty). This is a March 2025 evidence statement, not a finding about later allegations. ^c1-20261017-v3

### Summary

The argument weighs tractability rather than merely strategic value. Protecting every product plan, code fragment and algorithmic insight would constrain a fluid research organization. Selective weight custody could preserve many useful workflows while increasing the cost of stealing a particular trained model. The article therefore supplies a reason to focus security engineering on weights even if methods are important and continue to diffuse. It remains an essay based on analogy and judgment; no measured security slowdown, comparative loss frequency or secret lifetime is supplied.
