---
type: "source"
kind: "testimony"
title: "In re Application for Warrants to Search Certain Servers Controlling Cyclops Blink Botnet: Warrant and Affidavit"
author: ["Federal Bureau of Investigation"]
issued: "2022-03-18"
publisher: "U.S. District Court, Western District of Pennsylvania; published by U.S. Department of Justice"
link: "https://www.justice.gov/archives/opa/press-release/file/1491286/dl?inline="
accessed: 2026-10-16
tier: 1
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Botnet and malware takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "Magistrate Nos. 22-437 and 22-438"
status: "unreviewed"
standing: "noncanonical"
---

# In re Application for Warrants to Search Certain Servers Controlling Cyclops Blink Botnet: Warrant and Affidavit

**Provenance.** Original 22-page scanned public court package, downloaded with fetch-source. Its extracted text is empty; relevant affidavit pages, issued warrant and return were read as page images. Scope read: ¶¶17–26,36–39, Attachments A–B and forms; attribution background skimmed. Related Eastern District of California warrant is a separate filing from the same operation: https://www.justice.gov/archives/opa/press-release/file/1491281/dl?inline= (downloaded, not fully read).

**Who is behind it.** FBI seeking authority, agent identity redacted. Manufacturer WatchGuard and federal partners assisted its testing. This is a prospective government account, not independent certification. Full-text conversion remains wanted: genuine scanned PDF obtained but no complete faithful transcription made.

## Facts

- **Observed population is incomplete.** March 17 discovery identified 26 C2 IPs, 13 US and 13 foreign (¶20, printed pp.8–9). Footnote 6 says "multiple devices are associated with the same IP address" and vice versa; at least one additional segment was outside FBI visibility. Original discovery caveat as of March 18, 2022; addresses are not a complete unique-machine denominator. ^f1
- **Local identity and narrow effect.** Commands confirm CPD malware, log device serials, copy malware/C2 lists, remove CPD and block remote management (¶¶21,24, pp.9–11). Footnote 7 says a serial number is "unique to each device" and distinguishes devices behind a shared IP for notice. Original proposed procedure as of March 18, 2022. ^f2
- **Predeployment testing.** FBI worked with WatchGuard/federal partners on FBI-obtained appliances; tested copy/deletion "did not impact other files or functionality on the device" (¶25, p.11). Firewall changes were also tested (¶26, p.12). No test sample size, complete model matrix or independent audit supplied. Original operator lab evidence as of March 18, 2022. ^f3
- **Production indication is command receipt.** CPD relays "a confirmation that it has received the commands" to FBI infrastructure (¶25, p.12). That is an explicitly described indication through the hostile component, not a disclosed post-erasure file scan or legitimate-service test. No continuing channel maintained after the procedure. Original proposed mechanism as of March 18, 2022. ^f4
- **Some legitimate configuration intentionally changes.** Blocking management access is "non-persistent"; owner can edit/delete rules or restart to reverse it (¶26, p.12). Manufacturer support was informed. Attachment B permits these rules but otherwise excludes unrelated content/function changes. Original intended effect as of March 18, 2022; saying nothing else changed would erase this deliberate management restriction. ^f5
- **Notice authorization and missing return.** Issued warrant dated March 18, 4:30 pm requires execution by March 31 and checks "30" days delayed notice (physical PDF p.1). ¶36 requests notice by April 17 or earlier; ¶¶38–39 route direct contacts→privacy/domain provider→ISP plus public notices and warrant/receipt (pp.15–16). Published return (physical p.2) has only a case number: execution, recipient, inventory, certification date/signature are blank, visually verified. Original authorization/proposed routing as of March 18, 2022; not a completed compliance record. ^f6

## Views

- FBI attributes low voluntary remediation to limited owner skills/awareness (¶17, p.7), based on a 39% observed decline in previously identified bots by March 18. This is an explanation for intervention and a pre-operation observation, not the remote-cleanup success rate. ^v1

## Summary

The FBI proposed to remove the command-device component of Cyclops Blink and block management access that the attacker used. Serial numbers supplied stronger device identity than a public address alone; specified copies preserved malware and its C2 lists. Manufacturer-assisted testing gave a concrete preparation basis, while limited protocol commands bounded the intended action.

The disclosed runtime indication came from CPD acknowledging receipt. The filing does not describe an independent clean-state or service-health check after execution. It deliberately changes remote-management reachability, with a reversible rule rather than a permanent configuration edit. Reversibility supports recovery but also means a restart restores the previous exposure unless the owner fixes it.

This warrant concerns C2 devices, and [[Cyclops Blink completion announcement (DOJ 2022)]] explicitly says the FBI did not communicate with underlying bots. Disconnecting thousands of bots is therefore not cleaning thousands of machines. Even the C2 inventory is address-based and incomplete: the footnote acknowledges an unseen segment and uncertain mapping from addresses to devices. DOJ's later all-remaining-identified-C2 completion claim is useful within that selected set, but cannot yield a confirmed-clean share of the entire infected population.

The packet contains an issued authorization and a blank return form. It does not show per-device final results, completed notice receipts or an independently measured collateral-error rate. [[Shadowserver Special Reports - Cyclops Blink]] documents residual likely infected addresses afterward; those are network observations of a broader population, not a matched audit of the FBI's selected C2 devices.

## Key numbers

- March 17: 26 discovered C2 IPs, split 13 US/13 foreign (^f1); not 26 proven unique machines.
- 39% pre-operation decline in previously identified bots as of March 18 (¶17, ^v1).
- Execution by March 31; 30-day delayed notice authorization (^f6).
- Confirmed-clean unique-machine fraction: unavailable in this filing.

## Methods and limits

Read original scanned pages visually; empty helper text rejected as a full text. Discovery, laboratory testing, command receipt and final host state are distinct endpoints. No full docket, completed return, independent host check or owner-reported harm dataset obtained.
