---
type: source
kind: dataset
title: "Social Security Public Artificial Intelligence Listing File - 2025 inventory updated April 2026"
author: ["Social Security Administration"]
issued: 2026
publisher: "Social Security Administration"
link: "https://www.ssa.gov/ai"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Government AI procurement and audit"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Social Security Public Artificial Intelligence Listing File - 2025 inventory updated April 2026

## Provenance
Official SSA page explicitly says its inventory is updated as of April 2026. Current CSV: https://www.ssa.gov/sites/default/files/2026-04/SSA-Individual-AI-Inventory-2025.csv . Read headers and selected records and counted all 33 cases. This is a 2025 inventory revised in 2026. The original CSV uses Windows-1252; decoded explicitly before reading.

## Who is behind it
SSA reports its own disability, benefits and identity-verification systems. Its practice answers and risk/benefit descriptions are self-reported; no independent performance or compliance audit accompanies the CSV.

## Facts
- The CSV contains 33 records, 9 labelled "a) High-impact": 8 deployed and 1 pilot (fields Is the AI use case high-impact? and Stage of Development). Original April 2026 data; local count October 19. No retired case appears. ^f1
- All eight deployed high-impact cases report "a) Yes" for testing and assessment; independent review is CAIO for six and another non-development office/reviewer for two. All eight report established monitoring and training (corresponding safeguard columns). Original April revision declarations, counted October 19. ^f2
- Of those eight, seven report a fail-safe and one says "b) Not applicable". Appeals are established for three, not applicable for four, and precluded by law/operational limits/guidance for one (fail-safe/appeal columns). Original April revision responses, not waiver decisions. ^f3
- IMAGEN, CSV record 2, identifies "overreliance on system-generated findings and possible misinterpretation of results" and says "the system never suggests an adverse outcome for a disability determination" (potential-impacts field). It is deployed/high-impact and reports CAIO review. Original April 2026 risk account; neither claim is independently tested here. ^f4

## Views
- SSA describes IMAGEN as improving efficiency and accuracy by helping employees navigate clinical records (record 2, purpose/benefit fields). It identifies risks through team discussion, case review, user feedback and monitoring; these are agency assessments, without quantified validation in this record. ^v1

## Summary
SSA's current download illustrates why reporting year and publication date must be retained separately. The agency webpage calls it an April 2026 update, while the file is explicitly named as the 2025 inventory. It has 33 use cases, nine high-impact classifications and eight deployed high-impact systems. The remaining high-impact case is a pilot, so its missing practice answers should not be combined with deployed-case responses.

The deployed group covers disability review, benefits redetermination, medical-language analysis, hearing triage, vocational assessment and identity verification. All eight report testing, impact assessment, monitoring and training in place. Review is mostly by the CAIO, with two cases naming another office or reviewer not involved in development. Fail-safe and appeal answers are more varied and include not-applicable and precluded categories; those are not interchangeable with a CAIO waiver.

IMAGEN supplies a useful concrete risk description. It supports navigation of medical records and acknowledges overreliance and misinterpretation, while asserting that it never proposes an adverse disability outcome. This is the agency's account of the tool's role and limitations, rather than proof that every downstream decision is unaffected by its output.

The CSV contains no retired rows or explicit waiver, extension, pause or termination text. That finding is bounded by the public file: it does not show that no private exception or operational withdrawal occurred. It also does not supply the underlying impact assessments or tested fail-safe behavior. The record is most useful as a dated set of practice declarations and a route to specific benefits-decision systems.

## Key numbers
- April 2026 revision: 33 records; 9 high-impact = 8 deployed + 1 pilot. Of 8 deployed: reviews 6 CAIO/2 other; appeals 3 established/4 not applicable/1 precluded.

## Methods and limits
- Counted CSV records, not physical lines: quoted fields contain newlines. No IDs are published; identify examples by exact name and record ordinal.
- No inference from absence of waiver text to a certified zero-waiver total. Current plan remains September 2025 at https://www.ssa.gov/ai/policy/SSA%20AI%20Compliance%20Plan.pdf .
