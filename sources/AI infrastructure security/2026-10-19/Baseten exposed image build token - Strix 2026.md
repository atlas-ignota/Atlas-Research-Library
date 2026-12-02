---
type: source
kind: post
title: "We wanted to use Baseten for inference. We ended up with admin access to Baseten GitHub repos"
author: ["Schapiro, Alex"]
issued: 2026-09-01
publisher: "Strix"
link: "https://www.strix.ai/blog/baseten-harbor-github-pat-takeover"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# We wanted to use Baseten for inference. We ended up with admin access to Baseten GitHub repos

**Provenance.** Read the complete original researcher article and response timeline. Page header dates publication September 1, 2026; disclosure section says only September for draft sharing. No separate provider-owned public impact statement was found.

**Who is behind it.** Alex Schapiro sells the autonomous Strix testing agent used in the demonstration; this is a self-evaluation and strong product-marketing account. The researcher reports private provider acknowledgment and received apparel as thanks. Permission checks are more specific evidence than claims of overall infrastructure takeover.

## Facts

- Anonymous registry pulls exposed a live build-history token associated with a March 3, 2023 build, still usable in July 2026 (Then, a token that actually worked; How does a token end up there?). GitHub returned "admin: true , push: true" for several internal repositories (Okay, what can basetenbot do?). Original controlled read-only permission checks; no credential is reproduced. ^f1
- The author explicitly states "We didn't clone the customer repo, push anything, or change any configuration." (Okay, what can basetenbot do?). Original research limit as of September 1, 2026: authority over repositories is demonstrated, customer-data/model access or cluster takeover is not. ^f2
- First report: "July 13, 11:10 PM" (Disclosure). Original researcher account, year 2026 from surrounding text; timezone unspecified. ^f3
- Registry restriction: "July 14, morning" (Disclosure), when Baseten made the project private but the researcher reported that the token remained valid. Original researcher chronology. ^f4
- Token rotation confirmation: "July 14, 4:34 PM" (Disclosure), when the researcher says Baseten Security confirmed critical severity and said the token had been rotated. Original report of provider response, not an independently read rotation log; timezone unspecified. Remaining lower-severity findings were closed July 17. ^f5

## Views

- Schapiro recommends scanning image metadata/build history and revoking old build tokens, because deleting a credential file or restricting future pulls does not invalidate already obtained credentials (How does a token end up there?; Go check your old images). No measured recurrence rate supplied. ^v1
