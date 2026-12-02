---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Media Sanitization Practices During Product Return Process"
author: ["Seagate Technology"]
issued: "2016-03"
publisher: "Seagate Technology"
link: "https://www.seagate.com/files/www-content/support-content/warranty/_shared/Files/media-sanitization-practices-032116_GB.pdf"
report-number: "TP689.1-1603GB"
tier: 2
---

# Seagate: media sanitization during product returns (2016)

**Provenance.** Read all three pages of Seagate's official best-practices statement. Found through warranty return/recertification searches. Historical vendor process under NIST Rev.1, not proof that its implementation or current policy is unchanged.

**Who is behind it.** Drive manufacturer and warranty processor describing its own controls. It claims coordination with NSA/CMRR, but no independent audit, certification population or test report is included.

## Facts

- Seagate acknowledges a customer "may not be able to erase" (Objective, p.1). Original vendor statement, March 2016; failure to erase is distinct from an actual outsider recovery. ^f1
- Depots separate No Trouble Found drives for quicker recertification; others go to factories for evaluation/repair. SATA NTF units receive enhanced ATA erasure; factory repair units receive fuller reprocessing (Product return process, p.2): "No Trouble Found (NTF)". Original process claim. ^f2
- Unrepairable/no-demand drives undergo physical head-and-disk-assembly destruction before metal reclamation (Media destruction, p.2): "physical destruction". Original process claim, March 2016, not a count of verified destructions. ^f3
- The summary explicitly addresses security "while a returned drive is in transit to Seagate" and recommends clearing before sending (p.3). Original acknowledgment of the pre-receipt custody interval; no shipment duration supplied. ^f4

## Views

- Seagate argues depot security and early sanitization protect returned products, while customers should remove data before dispatch. Vendor assurance, without an empirical failure probability or a disclosed incident. ^v1

## Summary

Warranty processing can involve transport, screening, repair and resale rather than immediate destruction. Seagate's historical statement distinguishes drives with no detected fault from units needing factory repair. It describes erasure before recertification and destruction for units that will not be repaired.

The source supports neither the claim that all returned drives leak nor the claim that a failed drive is harmless. It explicitly recognizes that customers may be unable to erase a return and that data exists during transport. It gives no actual recovered-record count, outsider-access case, discovery clock or harm figure. Its technical mapping to the 2014 NIST revision should be evaluated against current guidance rather than treated as current NIST language.

## Key numbers

- March 2016 edition; three-page process statement.
- No quantified returned-drive population, erasure failure rate or exposure duration.

## Methods and limits

Manufacturer process description. Claims about hidden-sector erasure and repair sanitization are not independently tested here.
