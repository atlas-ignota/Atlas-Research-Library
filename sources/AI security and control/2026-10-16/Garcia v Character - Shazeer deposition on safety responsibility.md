---
type: "source"
kind: "report"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Civil litigation and AI incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
author: ["Shazeer, Noam"]
publisher: "United States District Court, Middle District of Florida"
title: "Videotaped Deposition of Noam Shazeer, August 28, 2025 — public redacted filing in Garcia v. Character Technologies"
issued: "2025-08-28"
link: "https://storage.courtlistener.com/recap/gov.uscourts.flmd.433581/gov.uscourts.flmd.433581.226.4.pdf"
report-number: "6:24-cv-01903, Doc. 226-4, filed 2025-11-17"
---

# Shazeer — safety responsibility testimony

**Provenance.** Read targeted pp.28–33, 38–41, 55–62, 79–82, 101–105 and 181–184 of the 243-page public redacted transcript. It retains "HIGHLY CONFIDENTIAL" legends. No full text made under the user's confidential-notice rule. The November 17 filing notice establishes that this is a public exhibit, despite the retained legend.

**Who is behind it.** Character cofounder/former CEO and AI researcher, defendant giving sworn recollections. Technical expertise does not remove litigation incentives, memory limits, attorney objections or the distinction between high-level responsibility and implementation knowledge.

## Facts

- He says Character used trained classifiers: "we trained -- we trained safety classifiers." (55: 7–8). Original sworn testimony, August 28, 2025; not a performance measurement or independent verification of operational coverage. ^f1
- Describing his involvement, he says "I was not very close to the work." (60: 25), after accepting ultimate CEO responsibility and identifying Romal Thoppilan as most responsible for implementation (59: 20–60: 25). Original historical responsibility account, August 28. ^f2

## Views

- Shazeer describes a layered approach using fiction notices and filtering across harmful-content categories and says safety issues received high priority (pp.39–40, 62). He recalls occasionally insisting on algorithm fixes when shown inappropriate outputs (pp.101–105), without supplying dated remediation records. ^v1
- He says he agreed with Google on avoiding sexual content and self-harm; disagreements he identifies instead concern treatment of stereotypes (pp.32–33). His testimony does not support an unqualified claim that he admitted leaving Google to escape all safety limits. ^v2

## Summary

The public deposition supplies a concrete account of organizational responsibility and the limits of a founder's knowledge. Shazeer describes high-level participation in safety discussions and brainstorming, while identifying another founding employee as the implementation lead. He accepts overall CEO responsibility but repeatedly qualifies his knowledge of training-data provenance and day-to-day work. This combination is more informative about possible witnesses and records than a broad assurance that safety was a priority.

He explains the use of trained classifiers, human labeling and separate harmful-content categories. He does not recall whether actual Character conversations supplied particular classifier-training datasets. He also describes filtering and notices as layers of protection, recollects responding to examples of inappropriate output, and says algorithmic corrections were prioritized. The testimony supplies claimed practice and recollection; it does not include a complete alert history, tested failure rate, engineering ticket sequence or verified closure of the fatal incident's failure modes.

The transcript also complicates plaintiffs' characterizations of company formation and Google safety constraints. His own answers distinguish disagreements about stereotypes from areas where he says the companies agreed. Accurate incident learning must preserve those qualifications. This note uses the public deposition rather than a plaintiff brief whose parental-control pinpoint did not match the relevant passage in the filed transcript.

## Key numbers

- August 28 testimony; November 17 public filing. No safety-effectiveness metric established in the inspected passages.

## Methods and limits

Targeted reading of a redacted witness transcript. Unredacted portions remain outside this review. Counsel argument in the transcript is not treated as witness testimony or forensic authentication.
