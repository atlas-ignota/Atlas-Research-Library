---
type: "source"
kind: "report"
title: "Order Compelling Apple, Inc. to Assist Agents in Search, No. ED 15-0451M, Document 19"
author: ["United States District Court for the Central District of California"]
issued: "2016-02-16"
publisher: "United States District Court for the Central District of California"
link: "https://www.justsecurity.org/wp-content/uploads/2016/03/FBI-Apple-Magistrate-Order.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Order Compelling Apple, Inc. to Assist Agents in Search, No. ED 15-0451M, Document 19
**Provenance.** Three-page filed order signed by Magistrate Judge Sheri Pym, hosted by Just Security; the DocumentCloud mirror is the same work. The latter extracted no body text, so the readable Just Security copy was used. Its extraction has OCR/line-spacing errors. Read all three pages.

**Who is behind it.** A federal magistrate granted the government's ex parte All Writs Act application. This is the initial assistance order, before resolution of Apple's opposition; it is neither an appellate precedent nor evidence that the proposed method was built or succeeded.

## Facts
- The order invoked "the All Writs Act, 28 U.S.C. § 1651" in aid of a previously issued search warrant for a specified iPhone 5C (p.1). As of February 16, 2016; original court order. ^f1
- Assistance had three required functions: disable automatic erasure, permit electronic passcode attempts, and avoid software-added delay; the text permits a "signed iPhone Software" image bound to this phone, running in RAM (p.2 §§2–3). As of the order; original requested technical behavior. It did not merely ask for an existing Apple-held decryption key. ^f2
- Apple could propose another agreed technical means, report reasonable cost, and seek relief within "five business days" for unreasonable burden (p.3 §§4–7). Preservation remained law enforcement's responsibility (§6). As of the order; original terms, not a guaranteed completion time. ^f3

## Views
- In his same-day [customer letter](https://www.apple.com/customer-letter/), Tim Cook opposed creating the software because it could be reused and undermine user security. This is Apple's advocacy, not a court finding about the tool's eventual reach. The letter was read in this session. ^v1

## Summary
This order demanded assistance to make passcode guessing practical on one seized phone. It specified the functions needed and suggested a device-specific signed software image. The government thus sought to use Apple's software-signing and engineering capability, rather than possession of a universal key. The order allowed an alternative implementation and an application for relief based on burden. Its five-business-day interval governed an objection, not successful decryption.

Apple opposed the demand publicly and in court. The subsequent public record shows the FBI obtained access using a third party before the pending enforcement and vacatur motions were adjudicated. The March 29 order vacated this order and denied those motions as moot; see [[San Bernardino iPhone - Order vacating assistance demand 2016]]. The OIG later investigated the FBI's capability search; see [[San Bernardino iPhone - DOJ OIG inquiry into alternative access 2018]].

For confidential AI infrastructure, an order directed at a software or firmware authority is conceptually distinct from asking a host to export readable state. Whether a changed image could run, be accepted by attestation, obtain keys, and access already-existing ciphertext would require evidence about that system. No such confidential-computing facts are established by this iPhone order.

## Key numbers
- Three functions; one specified iPhone; five business days to seek burden relief (pp.2–3).
- February 16–March 29: 42 calendar days until vacatur, calculated using the separately read final order; no merits resolution of the contested assistance demand.

## Methods and limits
Operative initial order, plus separately identified provider response and later disposition. No evidence here that Apple implemented the software; no analogy to arbitrary GPU firmware or sealed-state recovery is demonstrated.
