---
type: "source"
kind: "webpage"
title: "Sustaining Digital Certificate Security"
author: ["Sleevi, Ryan"]
issued: "2015-10-28"
publisher: "Google Security Blog"
link: "https://security.googleblog.com/2015/10/sustaining-digital-certificate-security.html"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sustaining Digital Certificate Security

**Provenance.** Google's follow-up on Symantec's 2015 unauthorized test certificates. Read recovered article body and its predecessor [[Improved Digital Certificate Security - CT detects Symantec 2015]]. Distinct from the 2024 Entrust article with a similar title.

**Who is behind it.** Google software engineer Ryan Sleevi reports Chrome/root-store findings and requirements. Some certificate totals are relayed from Symantec's investigations; Google independently describes its own CT search. No independent research design or funding statement.

## Facts

- Symantec's initial report disclosed "23 test certificates" covering five organizations (second paragraph). Google repeats the CA's count, as of this 2015 follow-up; not an independently enumerated final population. ^f1
- Google then found additional questionable certificates with "only the Certificate Transparency logs and a few minutes of work" (third paragraph), sharing findings with other root operators on October 6. Original outside-check report. ^f2
- Symantec announced an additional "164 certificates over 76 domains" and 2,458 certificates for never-registered domains on October 12 (fourth paragraph). Google repeats a subsequent CA investigation; that internal “audit” is not identified as a WebTrust engagement. ^f3
- Chrome required all newly issued Symantec certificates to support CT "as of June 1st, 2016" (fifth paragraph). This is an announced coverage expansion; the article does not measure completion. Original browser requirement, published 2015-10-28. ^f4
- Google requested a public postmortem, root causes, a WebTrust point-in-time assessment and separate third-party security review. It allowed the corrective-step timeline to remain nonpublic: "we are not requesting that this be made public" (corrective-work paragraph). Original request. ^f5

## Views

- Google criticized Symantec's failure to establish incident scope after notification and investigation, and inferred wider non-EV logging could have exposed problems sooner. The counterfactual is a browser assessment; only the actual additional CT discoveries are observed here. ^v1

## Summary

CT provided more than first detection: it let outsiders challenge the completeness of a CA's own incident account. After Symantec's initial disclosure, Google found more questionable objects in the logs and gave other root operators evidence they could independently check. Symantec's later investigation expanded the reported scope. These are successive, differently defined populations; they should not be flattened into a single clean total without examining overlap and definitions.

The response combined stronger public evidence, public root-cause reporting and commissioned assurance. It extended CT coverage to all new Symantec certificates, requested a point-in-time WebTrust readiness assessment, and specified security-review questions about key exposure and audit-log integrity. Some repair details could remain confidential. The source thus documents a mixed public/private oversight design and an operational change in logging requirements, while supplying no general auditor miss rate.

## Key numbers

- Initial 23 test certificates/five organizations; later additional 164/76 domains and 2,458 never-registered-domain certificates (f1/f3; relayed CA figures).
- Findings shared 2015-10-06; CA expansion 2015-10-12; announcement 2015-10-28; new CT coverage from 2016-06-01.

## Methods and limits

Primary browser narrative with repeated CA counts. “Another audit” describes Symantec's investigation, not necessarily an external auditor. Does not prove every issued certificate was logged or every logged object monitored.
