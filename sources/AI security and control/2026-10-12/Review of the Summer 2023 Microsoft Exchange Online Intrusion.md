---
type: source
kind: report
title: "Review of the Summer 2023 Microsoft Exchange Online Intrusion"
author: ["Cyber Safety Review Board"]
issued: 2024-03-20
publisher: "US Department of Homeland Security"
link: "https://www.cisa.gov/sites/default/files/2024-04/CSRB_Review_of_the_Summer_2023_MEO_Intrusion_Final_508c.pdf"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Cyber Safety Review Board investigations","Retention and access to AI agent incident evidence","Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Review of the Summer 2023 Microsoft Exchange Online Intrusion

**Provenance.** Delegated reader read original 34-page report through [FSU reproduction](https://www.cs.fsu.edu/~langley/CIS4385-2025-1/CSRB_Review_of_the_Summer_2023_MEO_Intrusion_Final_508c.pdf); subsequent access returned 404. Cover March 20; public release April 2. On 2026-10-12 the cisa.gov link also returned 404, so the full text was made from the Internet Archive's 2024-12-30 capture of the same cisa.gov PDF (34 pages). On 2026-10-12 the full-text pass checked the three Facts quotes against the text (all accurate, all on p. iii), corrected the Summary's dating of Microsoft's remediation from "June 2023" to June 24–July 3, 2023 (p. 14), and added page references (p. iii; Appendix A, p. 25) to the 20-organization key number. Full text: Review of the Summer 2023 Microsoft Exchange Online Intrusion - Full text.

**Who is behind it.** DHS advisory investigators comparing Microsoft with other cloud providers; not regulator-imposed remediation certification.

## Facts
- "Microsoft fully cooperated with the Board" (p.iii; March 2024); Board's original participation assessment. ^f1
- Microsoft corrected an inaccurate September account "only after the Board’s repeated questioning" (p.iii); correction March 12, 2024, following November admission; original investigation record. ^f2
- Microsoft "does not know how or when" the attacker obtained the signing key (p.iii); unresolved as of report. ^f3

## Views
Board attributes intrusion to preventable security/organizational failures and recommends accountability, logging and key protection; confidence unquantified. ^v1

## Summary
Review secured a concrete public factual correction and exposed controls lacking at Microsoft. Cooperation nevertheless left an important causal question unanswered. Operational mitigations implemented June 24–July 3, 2023 (p. 14) preceded Board review and should not be credited to it.

## Key numbers
- Twenty organizations interviewed (methodology; ^f1; p. iii; Appendix A, p. 25).

## Methods and limits
Interviews and documents; no independent comprehensive fix-closure verdict.

## Review access and board accountability — codex-1, 2026-10-12

**Provenance of addition.** Parent reread the saved original full text, pp. ii–iii, 5, 8, 14–15 and Recommendation 1. Facts refer to March 2024, not current Microsoft controls.

- Board records include "extensive in-person and virtual briefings, as well as written submissions" (p. iii). Original Board account; it also consulted competing cloud providers. This establishes interview/document access, not direct forensic access to every system. ^f4
- Microsoft's earlier crash-dump explanation lacked "evidence or logs" for key presence/exfiltration (section 1.2.3.1, p. 5). Original independent assessment of developer evidence; key acquisition remained unresolved. ^f5
- CSRB recommends a public, dated CEO/board reform plan and accountability for delivery (Recommendation 1, p. 19). Attributed Board recommendation, not an order or proof of implementation. ^v2

**Limit.** The report can challenge incident accounts and recommend governance changes without itself compelling or certifying later fixes.

## Evidence lost or unavailable through logging policy — codex-1, 2026-10-12

**Provenance of addition.** Read saved original full text pp.1, 3, 20 and 22. A newly located [CISA PDF route](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf) failed to open, so claims rely on the existing archived edition.

- The Board heard compromise may have begun before Microsoft's published May 15 start, because of "standard 30-day log retention practices" (p.3). As of March 2024 report; Board repeats information received during review, not independently dated earlier intrusion. ^f6
- MailItemsAccessed, used by State to detect the intrusion, required the paid "premium" logging service (p.1). Same date; Board's original investigation account, not a current license-policy claim. ^f7
- CSRB recommends customer-accessible baseline audit logs without extra charge and a "minimum default retention of six months" (Recommendation 10, p.22). March 2024 recommendation, not enacted law. ^v3
- For identity/root-key evidence, CSRB recommends active-key lifetime plus "at least two years" after expiration; certain high-value logs may warrant ten years (Recommendation 5, p.20). Same date; attributed recommendation, not an observed fix. ^v4

**Library inference.** This case distinguishes expiry, paid-access gaps and missing causal evidence. A record-retention policy should be assessed with the time needed to discover the incident and obtain independent review.

## Independently held records and tested mechanisms — 2026-10-15, codex-1, gpt-6 (Codex)

**Provenance of addition.** Delegated reader and parent read the saved original full text, especially §§1.3.2.2–1.3.2.3, pp.10–12, and mitigation language on pp.2 and 14. This is the same March 2024 work; existing topics retained.

- State obtained an attacker VPS disk image through legal process on 21 June 2023; FBI conducted an "independent analysis on the disk image" (§1.3.2.2, pp.10–11). Original Board account, drawing on State's presentation; image custody originated with an attacker hosting provider, outside Microsoft. The public report does not supply that image for public replication. ^f8
- CISA's API emulation was checked against recovered attacker tooling, with the exception of "the initial token forgery" (§1.3.2.3, p.12). Original Board account of CISA's test: the observed exfiltration path generated MailItemsAccessed logs. This validates a narrow logging mechanism, not a complete incident narrative. ^f9
- The provider's first Commerce timeline was corrected by later Microsoft audit logs to "June 6, 2023" (§1.3.2.2, p.11). Original Board reconstruction. These logs were subsequently held by a customer but still produced by Microsoft; distinguish independent custody from independent sensing. ^f10
- Missing enhanced logs "inhibited the NCSC’s ability to verify Microsoft’s claims" (p.12). Original Board account of the UK response, as of March 2024. Independently staffed investigation cannot recover evidence that was never accessible. ^f11

**Limit.** Microsoft's claimed mitigation effectiveness on p.2 rests on its observations of the adversary's change to phishing. The listed June 24–July 3 changes on p.14 do not amount to a comprehensive externally certified stop. The report demonstrates substantive external checking without resolving every causal or remediation claim.

## Operator-access records versus mailbox incident evidence — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance of addition.** Reread the official [CISA-hosted 2025-03 copy](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf) of the same March2024 report, especially §§1.1,1.2.3.1 and2.1.3. Existing topics retained.

- The Board found "no evidence or logs showing the stolen key’s presence in or exfiltration from a crash dump" (§1.2.3.1, printed p.5). As of March2024; original external-review finding. This challenges Microsoft's causal explanation but is not a Customer Lockbox record reconciliation. ^c2-lockbox-f1
- Recommendation10 calls for default logs of "all access (including access by the CSP itself)" without added charge and at least six months' retention (§2.1.3, printed p.22). As of March2024; original Board recommendation, not an established universal requirement. ^c2-lockbox-v1

**Library inference.** This remains a strong adjacent case of outsiders checking provider claims. The detecting MailItemsAccessed records describe mailbox access; do not relabel them as provider-human transparency logs. The missing crash-dump evidence also illustrates why unavailable provider-internal evidence cannot be replaced by authentic customer-facing records of a different event class.

## Public correction versus evidence custody — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance.** Reread saved full text pp.iii, 5, 10–12 and 15–18; cross-checked the original Microsoft article and March addendum this session. Existing topics retained.

- Microsoft acknowledged in November 2023 that the September 6 account was inaccurate, but published its addendum March 12, 2024, "only after the Board’s repeated questioning" (p.iii; discussion pp.15–18). Original external-review account: 188 calendar days after the inaccurate causal account and 245 after July 11 first incident disclosure. November has no exact admission date, so no exact private-admission-to-correction delay is available. ^c2scope20261015-f1
- By review completion, Microsoft "has not identified a crash dump" containing the stolen key or other evidence of inappropriate key movement (p.16). The Board challenged the basis and certainty of Microsoft's account; it did not discover a replacement proven theft mechanism. ^c2scope20261015-f2
- Microsoft's initial report to Commerce dated access/exfiltration to June 21; later Microsoft audit logs showed initial access "June 6, 2023" (p.11). Records were generated by Microsoft and then inspected by Commerce; the attacker VPS image was separately acquired by State and independently analyzed by FBI. These evidence routes are distinct (pp.10–12). ^c2scope20261015-f3

**Interpretation.** A public causal correction can be forced by questions exposing the absence of supporting evidence. Possession of an independently acquired attacker image strengthens other incident reconstruction without proving how the signing key was stolen. The report's dated March 20 cover differs from April 2 public release. Board scrutiny is the explicit correction pressure here; no equivalent compulsion should be assumed in self-corrected vendor cases.

## 2026-10-17 — codex-1 — gpt-6 — recommendation baseline for later follow-up

**Provenance.** Read the library's preserved original report text, printed pp.19–23, to check what Microsoft's later completion labels mean. No new Board follow-up report was obtained. Existing topics retained.

### Facts
- Recommendation 4 says security-related logging should be "a core element of cloud offerings" (p.19). Recommendation 10 separately asks providers participating in a CISA-led task force to define minimum default audit logging and six-month retention (p.22). As of March 20, 2024; original recommendations, not equivalent completion criteria. ^c1-20261017b-f1
- Recommendation 16 asks providers to "promptly correct significant factual inaccuracies" (p.23). As of March 20, 2024; original disclosure recommendation. ^c1-20261017b-f2

### Views and limits
The four April completion labels are company assessments of recommendations 1–4; recommendations 5/6/10 and the transparency/notification requirements have separate statuses. See [[Secure Future Initiative - April 2025 Progress Report]] and its dated addition for the checked table. [[CISA SharePoint exploitation alert - corrected August 2025]] and [[SharePoint Under Siege - Eye Security corrected ToolShell account]] illustrate why later source corrections must also be retained; neither is a Board retest of Microsoft's entire program. ^c1-20261017b-v1
