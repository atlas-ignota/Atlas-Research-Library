---
type: source
kind: dataset
title: "2025 DHS AI Use Case Inventory - June 2026 Revision"
author: ["Department of Homeland Security"]
issued: 2026-06-12
publisher: "Department of Homeland Security"
link: "https://www.dhs.gov/publication/si-use-case-inventory-library"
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

# 2025 DHS AI Use Case Inventory - June 2026 Revision

## Provenance
Official 2025 inventory's June revision, listed June 12, 2026 on the current DHS inventory library page (page updated October 2). Read workbook headers, selected live/classification/retired rows and counted all populated cases. File: https://www.dhs.gov/sites/default/files/2026-07/26_0612_mgmt_cx_2025-june-update-dhs-ai-use-case-inventory.xlsx . Earlier January version: https://www.dhs.gov/sites/default/files/2026-02/26_0128_mgmt_2025-DHS-AI-Use-Case-Inventory.xlsx . Current landing page redirects AI to SI terminology; the workbook retains its AI title.

## Who is behind it
DHS compiles component self-reports and supplies its own high-impact determinations. Disclosed safeguards and justifications are management statements, not independent validation.

## Facts
- The June revision contains 235 named cases; 54 are "a) High-impact" (All Use Cases, B/F columns, row 2 headers). These are 35 deployed, 11 pre-deployment, 1 pilot and 7 retired (E/F). Original agency data; local count 2026-10-19. This is not OMB's older 238-total/55-high-impact snapshot. ^f1
- All 35 deployed high-impact cases report "a) Yes" for testing and assessment (Y/Z), established monitoring/training (AC/AD), and yes for a fail-safe (AE). Review is by an oversight board for 19 and CAIO for 16 (AB). Original June revision declarations, counted 2026-10-19. ^f2
- Appeals among those 35 are established for 15, not applicable for 18, and precluded for 2 by "Law, operational limitations, or governmentwide guidance" (AF). Original June revision data; not-applicable/precluded answers are not waiver grants. ^f3
- SmartLINK (DHS-407) is "Presumed high-impact but determined not high-impact" (F160). Its justification says "Facial verification is only one option for check-in" and describes officer/manual/in-person alternatives (G160). Original June classification rationale, not a waiver or independent agreement with that rationale. ^f4
- Video Analysis Tool (DHS-172) is high-impact and labelled "d) Retired" (A231/B231/E231/F231). Six other high-impact retired entries occupy rows 232–237. Their descriptive/reason fields are blank; retirement is disclosed, but inability to meet practices is not established. Original June revision, retrieved October 19. ^f5

## Views
- DHS reasons that SmartLINK's alternatives mean facial verification is not the primary basis for a rights/safety-affecting action (G160). This is its classification judgment; human review does not by itself establish that the judgment meets OMB's test. ^v1

## Summary
The June revision supplies detailed practice answers absent from DHS's earlier inventory snapshot. It contains 235 named cases and 54 high-impact entries. Only 35 of those entries are deployed; the rest are development, a pilot or retirement. Those distinctions matter because OMB's detailed reporting requirements apply to deployed high-impact cases.

DHS reports completed testing and impact assessments, established monitoring and training, and fail-safes for all 35 deployed high-impact entries. Review is attributed either to an oversight board or the CAIO. Appeal answers vary: eighteen not applicable and two legally or operationally precluded, alongside fifteen established processes. No cell containing waiver language was found in the populated current data, but that absence is not an affirmative agency statement that no waiver exists.

The inventory also records cases presumed high impact but determined otherwise. SmartLINK's justification relies on alternative check-in methods and human review to argue the AI is not the principal basis for a consequential decision. Such a determination changes the category in which practices are reported; it is distinct from retaining high-impact status and waiving a practice.

Seven high-impact entries are retired, including a video-analysis tool, translation services, mobile check-in and a face-capture application. Their retained records do not state why they ended. The file therefore supports a dated retirement count but not a count of terminations caused by unmet safeguards. The agency's September 2025 plan describes authority to retire noncompliant AI, while the inventory supplies later declarations; neither substitutes for executed decisions or testing artifacts.

## Key numbers
- June revision: 235 named cases; 54 high-impact, including 35 deployed and 7 retired (B/E/F).
- Deployed review: 19 board, 16 CAIO; appeals 15 established, 18 not applicable, 2 precluded (AB/AF).

## Methods and limits
- Cell-coordinate extraction avoids flattened tables. Blank rows excluded; original text and row references retained in the run's dhs-analysis.json.
- No waiver reason, term or named noncompliance-caused cessation is supplied. Related plan: [[DHS M-25-21 compliance plan - September 2025]].
