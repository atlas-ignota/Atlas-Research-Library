---
type: "source"
kind: "judgment"
title: "Kadrey v. Meta Platforms, Inc. — Discovery Order adopting plaintiffs’ proposed protective order"
author: ["Hixson, Thomas S.","United States District Court, Northern District of California"]
issued: "2024-01-22"
publisher: "United States District Court, Northern District of California"
link: "https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-03417/pdf/USCOURTS-cand-3_23-cv-03417-1.pdf"
report-number: "3:23-cv-03417-VC, ECF 82"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Kadrey v. Meta Platforms, Inc. — Discovery Order adopting plaintiffs’ proposed protective order

**Provenance.** Two-page original discovery ruling, downloaded from GovInfo and read in full; found by searching Kadrey protective-order disputes.

**Who is behind it.** Magistrate Judge Thomas S. Hixson resolves competing proposed controls from Meta and the author plaintiffs. His statements about typical overdesignation are judicial experience, not measurements of this case’s document population.

## Facts

- The court rejects Meta’s proposed blanket U.S.-only restriction for protected documents: "Meta wants to impose the geographic restriction on every single document that has the lowest level of confidentiality" (p.2). As of 2024-01-22. Original order. ^f1
- Meta had proposed five paper source-code copies with further copies supplied only by Meta; the court rejects that restriction: "Meta proposes to limit Plaintiffs to five paper copies of source code" (p.2). As of 2024-01-22. Original order. ^f2
- The court adopts plaintiffs’ proposed protective order and directs submission of an executable order: "the Court adopts Plaintiffs’ proposed protective order" (p.2). As of 2024-01-22. Original order. ^f3

## Views

- Hixson finds a deposition witness’s signed acknowledgment and necessity limitation sufficient for ordinary confidential documents, without designator consent (p.1). ^v1
- Hixson considers source-code recipient logs and locked paper storage sufficient to make Meta’s extra paper-copy restriction unnecessary; requiring Meta to supply every copy could intrude on plaintiffs’ expert work product (p.2). No technical assurance level is stated. ^v2

## Summary

This ruling identifies which proposed security controls did not survive judicial balancing. Meta sought consent before ordinary confidential documents could be shown to deposition witnesses, a geographic restriction across protected material, and a five-copy ceiling for paper source code. The court rejected all three proposals and adopted plaintiffs’ form, subject to submission for signature.

The rationale distinguishes ordinary confidential material from narrowly defined material presenting genuine security risks. Hixson observes that litigants often designate routine nonpublic records confidential and says a blanket geographic restriction is therefore excessive. He leaves open the possibility of a narrower geographic restriction for genuinely sensitive material. The later entered order should be consulted for the final source-code export language.

For paper code, the court relies on protections already proposed: records identifying readers and storage in a secured, locked area. It also treats a requirement to involve Meta in each additional copy as potentially invasive of work product. This is useful evidence that a court may choose controls different from a developer’s requested restrictions. It does not order model weights or a specified training corpus produced, identify an inspection attendee, or document a violation. See [[Kadrey v Meta - protective order and 2026 amendment]] for the entered and amended instruments.

## Key numbers

- Five-copy source-code proposal rejected (p.2); this is not an operative five-copy cap.

## Methods and limits

Read both pages. The ruling describes proposed rules; final controls must be read from ECF 90 and its amended edition.
