---
type: "source"
kind: "report"
title: "Seeking Enterprise Customer Data Held by Cloud Service Providers"
author: ["United States Department of Justice Computer Crime and Intellectual Property Section"]
issued: "2017-12"
publisher: "US Department of Justice Criminal Division"
link: "https://www.justice.gov/criminal/criminal-ccips/file/1017511/dl"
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

# Seeking Enterprise Customer Data Held by Cloud Service Providers
**Provenance.** Four-page December 2017 CCIPS guidance, found through provider-policy citations and read in full. DOJ's newer /media/924951 download and the ?inline route are alternate locations, not separate works.

**Who is behind it.** Federal prosecutors' cybercrime policy unit advises prosecutors and agents. It has operational/legal expertise and an institutional interest in effective investigations. Guidance describes recommended practice and service variation rather than a court-imposed guarantee or measured response series.

## Facts
- Providers may lack "appropriate tools to preserve or disclose data" for particular enterprise users (p.2). As of December 2017; original DOJ guidance about provider/service variation. ^f1
- The guidance expressly notes that an enterprise may "encrypt data on its own systems" before transmitting it to the cloud (p.2). Same date; original guidance acknowledging provider access limits, not evidence that provider copies are readable. ^f2
- Investigators should consider provider preservation under "18 U.S.C. § 2703(f)" before approaching the enterprise, to reduce destruction risk (p.2). Same date; original recommendation, conditioned on whether the provider can preserve. ^f3

## Views
- CCIPS generally favors approaching the enterprise if practical and safe because it may have primary control and better extraction capability; a criminal or untrustworthy enterprise may require going directly to the provider (pp.1–3). No universal time limit or assurance that the alternate recipient can decrypt is supplied. ^v1

## Summary
The guidance provides an explicit two-recipient strategy: preserve through the provider when possible, then seek evidence from the enterprise that controls it. This can protect data before a potentially alerted employee destroys it. But it also warns that different cloud services expose different preservation and extraction tools, and that providers may never receive plaintext if the enterprise encrypts locally.

The preference for approaching an enterprise is practical as well as procedural. The enterprise often knows which accounts or transactions matter and can isolate them, avoiding broad provider collection. When the enterprise is itself criminal, unwilling, technically incapable, or unsafe to approach, the guidance permits provider-directed process. The document does not resolve how to proceed when that provider holds only ciphertext and the enterprise is uncooperative.

For rogue AI workloads this is a useful operational template with a visible missing step. Retaining cloud objects and logs may prevent destruction while key custody is investigated, but the preservation request does not itself recreate an absent key or export live confidential memory. The customer, independent key broker or application operator might be the better evidence source; whether it is reachable, cooperative and still capable must be established. If no one retains the capability, changing the addressee does not solve the technical problem.

## Key numbers
- Four-page guidance, December 2017. It specifies no measured preservation latency or decryption deadline.

## Methods and limits
Recommended practices based on CCIPS/provider/prosecutor experience; no named confidential-workload case or quantified success rate. It is guidance, not a new grant of authority.
