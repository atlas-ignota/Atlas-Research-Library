---
type: source
kind: paper
title: "Evil Searching: Compromise and Recompromise of Internet Hosts for Phishing"
author: ["Moore, Tyler", "Clayton, Richard"]
issued: 2009
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-642-03549-4_16"
doi: "10.1007/978-3-642-03549-4_16"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://www.springer.com/tdm"
csl-type: book-chapter
---

# Evil Searching: Compromise and Recompromise of Internet Hosts for Phishing

**Provenance.** Read [author manuscript](https://www.cl.cam.ac.uk/~rnc1/fc09evil.pdf), chiefly §§4.1–4.3; [publisher page](https://link.springer.com/chapter/10.1007/978-3-642-03549-4_16) confirms title/authors. Manuscript pages cited below. Codex cannot run bib.

**Who is behind it.** Harvard/Cambridge ecrime researchers using phishing feeds and exposed usage logs. Academic observational analysis; provider/feed selection constrains representativeness.

## Facts

- Recompromise is inferred from reports "at least 7 days apart" (§4.1, p.9; October 2007–March 2008 data). Original classification, without a confirmed-clean intervening state. ^f1
- General feed hosts reached "19% within 24 weeks" (§4.2, p.10; 36,514 hosts). Original recurrence estimate. ^f2
- Webalizer hosts with/without attack-oriented search referrals reached "48% and 29% respectively" (§4.3, p.11). Original conditional estimates after 24 weeks; Webalizer cohort 1,320. ^f3

## Views

- Moore/Clayton attribute repeated compromise partly to treating symptoms while leaving exploitable weaknesses (§4). Observational reasoning; actor independence inferred rather than verified. ^v1

## Summary

This study observes recurring phishing content, not certified eviction. Its time-gap heuristic cannot by itself distinguish persistent control from independently renewed access.

**Library interpretation.** A recurrence statistic is inseparable from its episode definition. Using a one-day rather than a one-week separation could count continued activity as another incident. Requiring a long gap could omit rapid re-entry. Either choice changes the measured outcome without changing the underlying security state.

The paper is useful because it makes that definition visible. A long quiet interval without a relevant detector is not a substitute for the missing stopped-state evidence.

The search-related difference also points to renewed exposure as a competing explanation. A system can remain attractive and discoverable after visible malicious content is removed. Recurrence then need not imply that the original attacker retained control. This matters when deciding whether a failure belongs to eviction, hardening, or both.

Treat the estimates as historical web-host recurrence comparators. They motivate careful definitions and tracking but do not quantify post-remediation enterprise access or the reliability of modern AI-agent shutdown procedures.

## Key numbers

- General hosts: 9% at four weeks, 19% at 24 weeks (§4.2).
- Webalizer hosts: 15%/33%; search-associated subset: 21% at four weeks, 48% at 24 (§§4.2–4.3).

## Methods and limits

Phishing feeds, report-gap heuristic and selected accessible logs; attacker identity and successful cleanup unverified. Cohort differences and unequal follow-up addressed through time-indexed estimates.
