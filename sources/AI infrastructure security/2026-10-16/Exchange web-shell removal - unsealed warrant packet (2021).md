---
type: "source"
kind: "testimony"
title: "In the Matter of the Search of Certain Microsoft Exchange Servers Infected with Web Shells: Unsealed Warrant Packet"
author: ["United States Department of Justice", "United States District Court, Southern District of Texas"]
issued: "2021-04-13"
publisher: "U.S. District Court, Southern District of Texas; published by U.S. Department of Justice"
link: "https://www.justice.gov/archives/opa/press-release/file/1386631/dl?inline="
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Botnet and malware takedowns","Legal authorities to take down a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "4:21mj755; warrant issued 2021-04-09"
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of the Search of Certain Microsoft Exchange Servers Infected with Web Shells: Unsealed Warrant Packet

**Provenance.** Public redacted motion, affidavit, warrant and attachments, found from DOJ's April 13 announcement. Read the technical/testing/notice sections and visually inspected scanned application, unsealing order, notice conclusion, issued warrant and blank return. Equivalent migrated URL: https://www.justice.gov/media/1136141/dl?inline= . April 13 unsealing order expressly makes the redacted packet public; older sealed stamps do not mark this public version confidential.

**Who is behind it.** DOJ/FBI seeking and defending their operation; affiant identity redacted, warrant signed by Magistrate Judge Peter Bray. Sworn predeployment descriptions and a government completion assertion, without independent endpoint audit.

## Facts

- **Reach cannot be calculated.** The March 31 scan established remaining identified web shells, but initial, residual and target counts are redacted (¶¶16–17, affidavit p.6, PDF p.10). Date anchor: "March 31, 2021". This is pre-operation discovery, not post-deletion confirmation. Original FBI evidence as of April 9, 2021. ^f1
- **Narrow action preserves a copy before deleting.** FBI uses known web-shell passwords, copies the specified shell, then invokes deletion of its exact path (¶20, affidavit pp.7–8, PDF pp.11–12). Exact preservation anchor: "make an evidentiary copy"; anonymized delete-command example specifies the shell path. Other content and functionality alteration are excluded by Attachment B. Original proposed procedure as of April 9, 2021. ^f2
- **Testing on an FBI server.** The command successfully deleted the shell and "did not impact other files or services of the computer"; FBI evaluated code and briefed an outside expert (¶20, affidavit p.8, PDF p.12). No test-system matrix, sample count, expert report or field integrity/service audit is supplied. Original internal test assertion as of April 9, 2021. ^f3
- **Notice route and delay.** Application requests notice by May 9 or earlier if secrecy unnecessary (¶27, p.10); ¶¶29–30 route email to public contacts, privacy/domain providers, then ISP fallback, attaching warrant and receipt plus FBI/DOJ web publication (pp.10–11; PDF pp.14–15). Issued warrant authorizes "30 days" delayed notice (PDF p.18). Original request/authorization as of April 9, 2021; no delivered-owner count. ^f4
- **Completion claim is distinct from a return.** April 13 motion cites "the conclusion of the FBI operation" (PDF p.1). The public warrant's "Return" (PDF p.19) is visually entirely blank: execution, recipients, inventory and signature fields are unfilled. This packet contains no per-host deletion receipts or completed notice inventory. Original government assertion and actual document state as of April 13, 2021. ^f5

## Views

- FBI reasons remaining owners may lack the ability to find/remove unusually named shells and remote removal reduces continuing intrusion risk (¶¶16–17). This is its rationale; owner capabilities and reception were not independently measured. ^v1

## Summary

This intervention addressed a particular remaining set of web shells from an early Exchange compromise campaign. It did not provide a general Exchange repair service. The technical action was unusually narrow: authenticate to a known malicious shell, retain an evidentiary copy and command deletion of that file at its known path. The public filing supplies a plausible target-selection and preservation boundary, along with FBI lab testing, code evaluation and an outside-expert briefing.

The evidence is weaker on production confirmation. The cited March 31 public scan predates the action, and the relevant counts are redacted. The motion says the operation concluded, but the issued warrant's return form is blank. This does not imply that execution or notice failed; it means the released packet cannot show the number of machines confirmed cleaned, the result of a post-deletion rescan, or owner receipt. The blank return must not be mistaken for a completed compliance report.

The separate [DOJ announcement](https://www.justice.gov/archives/opa/pr/justice-department-announces-court-authorized-effort-disrupt-exploitation-microsoft-exchange) claims removal from hundreds of US computers and confirms that patching and additional malware were outside the operation. That operator claim is neither a global infected-host denominator nor independent proof of preserved services.

## Key numbers

- Warrant issued April 9, 2021, 4:13 pm; redacted packet unsealed April 13 (PDF pp.18,3).
- March 31 discovery scan; all usable target counts redacted (^f1).
- Thirty-day initial delayed notice; requested deadline May 9 or earlier (^f4).
- Confirmed-clean/known-infected fraction and production collateral-error count: not supplied.

## Methods and limits

Original court packet, with image pages visually checked and transcribed for the full text. No independent scans, service-health measurements, complete docket or filled returns obtained. Authorization restrictions and laboratory results are not a proof that nothing else changed on every production host.
