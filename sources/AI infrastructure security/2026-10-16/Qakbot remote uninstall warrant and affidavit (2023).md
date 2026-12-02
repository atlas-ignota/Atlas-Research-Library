---
type: "source"
kind: "testimony"
title: "Computers Infected with Qakbot Malware: Application, Affidavit and Search Warrant (2:23-MJ-4244)"
author: ["Federal Bureau of Investigation", "United States District Court, Central District of California"]
issued: "2023-08-21"
publisher: "U.S. District Court, Central District of California; published by U.S. Department of Justice"
link: "https://www.justice.gov/d9/2023-08/23mj4244_application_redacted.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Botnet and malware takedowns","Legal authorities to take down a rogue AI deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "2:23-MJ-4244; Documents 3 and 3-1"
status: "unreviewed"
standing: "noncanonical"
---

# Computers Infected with Qakbot Malware: Application, Affidavit and Search Warrant (2:23-MJ-4244)

**Provenance.** Original redacted FBI application and affidavit, found through DOJ's Qakbot victim resources. Read all extractable pages; visually read the scanned application cover and the issued warrant's return form. Companion issued warrant: https://www.justice.gov/usao-cdca/file/1312061/dl?inline= . Both concern the same search, not separate operations.

**Who is behind it.** FBI investigators seeking authorization and reporting their own engineering assessment. The affiant's identity and background are redacted. This is prospective probable-cause evidence, not an independent outcome audit.

## Facts

- **Denominator is time-bounded telemetry.** Paragraph 11 identifies approximately 700,000 computers worldwide with an active infection at some point between September 2022 and June 15, 2023, of which about 200,000 appeared currently infected in the US: "between September 2022 and June 15, 2023" (affidavit pp.6–7; PDF pp.10–11). Infection identification used botnet communications (¶12); footnote 2 cautions that one public IP can cover multiple devices. Original FBI estimate as of August 21, 2023; not a completed-cleanup count. ^f1
- **Targeting and execution.** The proposal replaces infected Tier 1 servers' supernode modules and encryption keys, redirects communications to FBI servers, then delivers the uninstaller to connecting bots; their ordinary polling interval was "one to four minutes" (¶¶10,15, affidavit pp.6,8–10). Attachment A restricts this warrant to US infected computers communicating with Qakbot infrastructure. Paragraph 19 requests fourteen days of distribution (affidavit p.11). Original proposed procedure as of August 21, 2023. ^f2
- **Safety evidence is operator testing and code review.** The FBI states it "has extensively tested" the supernode module and uninstaller (¶18, affidavit pp.10–11), and evaluated source code for effects on other software. No test sample size, platform matrix, fault-injection results or production service-health audit is disclosed. Original predeployment assertion as of August 21, 2023. ^f3
- **Scope preserves other content by design, not by a measured field comparison.** The modules "do not collect content" (¶17, affidavit p.10); their scope excludes other previously installed malware. The FBI records IP/routing data for notification and determining continuing botnet control (¶¶15–17; Attachment B). No per-device deletion receipt, independent endpoint scan, before/after file comparison or post-reboot verification protocol is specified. Original scope/procedure as of August 21, 2023. ^f4
- **Notice and return.** The application requests notification delayed until thirty days after collection ends, including extensions; earlier notice if secrecy is no longer necessary (¶¶21–22, affidavit pp.11–12). The issued warrant requires a copy, receipt and inventory, and allows "30 days" of delayed notice (issued warrant PDF p.1). Its published p.2 "Return" is an entirely blank form: execution, inventory and signature fields are empty on visual inspection. Original requirements/form as of August 21, 2023; the packet supplies no completed compliance report. ^f5

## Views

- The FBI argues delayed notice avoids warning administrators, destroying evidence or changing behavior (¶21). This is its investigative rationale, with no quantified confidence. ^v1

## Summary

This filing specifies two linked interventions: replace the infected machines that relay botnet traffic, then use that controlled channel to deliver endpoint uninstallation instructions. The FBI first changes the supernode encryption key to exclude the criminals and sends all subsequent bot traffic to an FBI dead end. Victims then receive the uninstaller through their existing Qakbot channel. The process acquires limited infection and routing information while excluding ordinary communications content and other malware from its authorized scope.

The engineering assurance disclosed to the court consists of extensive FBI testing and source-code evaluation. These are useful preparation evidence, but the filing supplies neither the test matrix nor postdeployment checks that would establish preserved legitimate service across the affected fleet. Contact through Qakbot's encrypted protocol identifies an infection; it does not itself prove successful removal afterward. The routing data can help determine continuing control, but the public application does not define a durable, host-authenticated success receipt.

The widely repeated 700,000 figure describes computers observed infected over an earlier interval. It cannot be read as 700,000 successfully cleaned computers, nor as a simultaneous operation-day population. A denominator with that meaning, a matched confirmed-clean numerator, and a completed warrant return are all missing from these documents. The attached blank return is a form supplied with the issued warrant, not evidence that the operation was never performed. Later public claims and independent technical observations must be assessed separately.

## Key numbers

- About 700,000 globally observed infected; about 200,000 apparently current US infections (¶11, ^f1).
- One-to-four-minute ordinary polling (¶10, ^f2); fourteen-day requested distribution period (¶19, affidavit p.11).
- Thirty-day requested/authorized notice delay (¶21 and issued warrant p.1, ^f5).
- Confirmed-clean numerator and matched operation-day denominator: not published here.

## Methods and limits

Read original court text rather than press summaries; inspected scanned cover and blank return visually. No table values used. Production logs, full docket, completed returns, delivered-owner receipts and independent endpoint audits were not available in the material read. The affidavit supports scoped design and preparation, not a measured zero-collateral-error rate.
