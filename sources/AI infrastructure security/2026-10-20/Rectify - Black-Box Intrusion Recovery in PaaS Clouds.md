---
type: "source"
kind: "paper"
title: "Rectify"
author: ["Matos, David R.","Pardal, Miguel L.","Correia, Miguel"]
issued: "2017-12-11"
publisher: "Proceedings of the 18th ACM/IFIP/USENIX Middleware Conference"
link: "https://doi.org/10.1145/3135974.3135978"
doi: "10.1145/3135974.3135978"
original: "https://web.mit.edu/mflpar/www/pubs/2017_Matos_Pardal_Middleware_Rectify.pdf"
version: "Read edition shown as 2017; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "ACM copyright; personal/classroom copying and attributed abstracting allowed, other redistribution requires permission."
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rectify: Black-Box Intrusion Recovery in PaaS Clouds

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Rectify - Black-Box Intrusion Recovery in PaaS Clouds.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://web.mit.edu/mflpar/www/pubs/2017_Matos_Pardal_Middleware_Rectify.pdf); this is a source reading, without experimental replication.

## Who is behind it

Matos, David R.; Pardal, Miguel L.; Correia, Miguel produced the source. The findings and limits below are attributed to this source; no independent replication was checked.

## Facts

- After an administrator selects malicious operations and starts recovery, a single undo averages 12 seconds;1,000 requests take around 16 minutes. Each experiment repeated 10 times after injecting 1,000,000 HTTP requests into each of WordPress, MediaWiki and LimeSurvey. Exact excerpt: "Undoing a single request took an average of 12 seconds" (Section8.3, Time to Recover). As of 2017 paper. Original prototype evaluation. ^f1
- Irregular routing in the tested Yii 2 application gave classification accuracy below 20%; regular-route tests use 3,000 generated HTTP requests,1,000 per application and 10 sampled URLs per application. Exact excerpt: "an accuracy below 20%" (Section8.4, Signature Matching, Yii2 paragraph). As of 2017 paper. Original classifier evaluation; prose, not inferred table alignment. ^f2

## Views

- Authors propose learning correlations between HTTP requests and database statements to permit recovery without modifying application source code. They identify regular, predictable URL structure as a prerequisite (Introduction, Section 8.4). ^v1

## Summary

Rectify repairs PaaS-hosted web applications by linking incoming HTTP requests to database statements and issuing compensating database operations. Supervised learning provides these links so that application source code need not change. The evaluation uses WordPress, LimeSurvey and MediaWiki. After administrators choose malicious requests, undoing one request averages 12 seconds and 1,000 take around 16 minutes; experiments are repeated 10 times. A separate signature-classification test uses 3,000 generated requests across the three applications. Performance depends on URL structure: an irregular-route Yii 2 application yields accuracy below 20%. These results establish prototype behavior under selected workloads. Classifier accuracy and recovery execution time do not by themselves measure complete recovery of all transitive effects, false repairs or external-service consequences.

## Methods and limits

Title/byline/copyright; introduction and Sections 8.3,8.4, selected 8.5 and conclusion.

No artifact or independent replication. Infrastructure is trusted, detection excluded, learned routes matter. Draft limitations on transitive and external effects remain material; they were not the two independently sampled facts.

## Import checks and corrections

- Retain below20% Yii2 caveat. Set full-text unavailable if recording full-text field, because publisher explicitly restricts redistribution.

**Full-text handling.** The first-page ACM notice says other republication, server posting and redistribution "requires prior specific permission"; no open article licence was found.

## Source and versions

- https://web.mit.edu/mflpar/www/pubs/2017_Matos_Pardal_Middleware_Rectify.pdf
