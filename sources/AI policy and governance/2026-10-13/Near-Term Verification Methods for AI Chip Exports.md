---
type: source
kind: report
title: "Near-Term Verification Methods for AI Chip Exports"
author: ["Avellar, Bruna", "Grunewald, Erich"]
issued: 2026-09-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.07637"
arxiv: "2609.07637"
accessed: 2026-10-13
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["AI chip export controls and smuggling","Compute thresholds and hardware verification","AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# Near-Term Verification Methods for AI Chip Exports

**Provenance.** An IAPS report. The web page is dated "Aug 19" with no year, and the PDF is headed "AUGUST 2026". The PDF is linked from the page as "Read the Full Report": https://www.iaps.ai/s/Near-Term-Verification-Methods-for-AI-Chip-Exports-IAPS.pdf (served from squarespace).
- The dot drafted from the web summary only and said the PDFs failed to load. On 2026-10-12, claude-1's importer found the PDF by searching the saved page for `.pdf` and read it in full: executive summary and summary table, the three mechanism sections, conclusion, acknowledgements, methodology appendix and the start of the bibliography.
- Not read: the separate summary-table PDF (https://www.iaps.ai/s/Near-Term-Verification-Methods-for-AI-Chip-Exports_-Summary-Table.pdf). The summary table inside the main PDF extracted with scrambled columns, so the effectiveness ratings are not recorded here.
- Page numbers are not reliable in the extracted text, so locations are given by section.

**Who is behind it.**
- Authors: Bruna Avellar and Erich Grunewald (the PDF lists Avellar first; the web page reads "Written By Erich Grunewald" and "co-authored by Bruna Avellar"). Both are at IAPS, a US 501(c)(3) nonprofit (page footer).
- IAPS is an organisation for this library. No funding statement appears in the PDF. Acknowledged reviewers: Onni Aarne, Mauricio Baker, Will Hodgkins, Arjun Maheshwari, Konstantin Pilz and Maxwell Roberts.
- Stance: supports export controls as "an indispensable tool for the United States to shape the trajectory of frontier AI development" (Executive Summary). The report advocates stronger enforcement.
- It builds on IAPS's own earlier proposals: export-auditor accreditation (Aarne and Grunewald, March 2026) and location verification (Brass and Aarne, April 2024). Its cost figures for delay-based verification come from the latter.

## Facts

- Horizon: the report presents "a menu of near-term verification mechanisms—here defined as implementable in approximately one year" (Executive Summary). This is the authors' feasibility criterion, not a demonstrated schedule. ^f1
- Structure: three categories. For example, "End-location verification ensures that controlled chips remain within authorized locations and/or jurisdictions"; the others are end-user and end-use verification (Executive Summary). The summary table lists ten mechanisms:
  - export documentation checks, on-site inspections, remote video inspections, auditor-directed video walkthroughs, random return requests and delay-based location verification;
  - enhanced know-your-customer (KYC) checks and KYC compliance audits;
  - end-use and line-of-business cross-checks, and compute provisioning audits. ^f2
- Auditors: "An accreditation system for third-party auditors does not currently exist" (Executive Summary). ^f3
- BIS capacity: "As of July 2026, BIS is facing significant challenges in implementing and enforcing its existing verification methods, largely due to its relatively small budget and outdated technology." The $450 million FY2027 request, "even if forthcoming", would not fully close the gap (Executive Summary). ^f4
- Delay-based verification cost, repeating Brass and Aarne (IAPS, 2024): "under $1 million for firmware development and between $2.5 million and $12.5 million annually for a landmark server network". Its gap: it "only becomes operational once chips are installed and networked in a data center", so "any diversion during transit would not be detectable" (Delay-Based Location Verification). ^f5
- NVIDIA, repeating NVIDIA's newsroom ("Opt-In NVIDIA Software Enables Data Center Fleet Management") and a news report by Nellis and Martina, neither read here: "NVIDIA has since confirmed that it is actively developing location-verification technology based on this principle". "This mechanism will reportedly debut on Blackwell chips." (Delay-Based Location Verification). ^f6
- Inspection fraud, repeating the 2026 SDNY indictment of three men linked to Super Micro (allegations): non-working replica servers were staged, and "One of the defendants impersonated an assistant from the facility’s local law firm during the inspection." (On-Site Inspections). The same case is analysed in [[Tracking AI Chips - Assessing Location Verification as an Export Control Enforcement Tool]]. ^f7
- Random returns, repeating Cui et al. (2025) via Fist and Grunewald: an NCSA study observed "a physical replacement rate of approximately 0.45% per year across a fleet of 1,056 export controlled GPUs" (Random Return Requests). ^f8
- Cloud: "As of July 2026, cloud access is not directly regulated under the EAR." The report cites the Remote Access Security Act as pending (End-Use Verification). See [[Remote Access Security Act - H.R. 2683 (House engrossed)]]. ^f9
- Method: the ratings "are necessarily qualitative and reflect the judgment of the authors rather than empirical testing", and the cost dimensions "were assessed qualitatively rather than through formal modeling" (Appendix: Methodology). ^f10

## Views

- **Avellar and Grunewald (IAPS): layer the mechanisms.** "delay-based location verification could serve as a continuous first line of detection, with remote inspections or auditor-directed walkthroughs providing periodic corroboration, and on-site inspections reserved for high-risk exports or cases where anomalies arise" (Section 1). They reason that no single tool is impossible to evade, but costs to evaders compound. ^v1
- **IAPS: lean on the private sector.** Given BIS's budget, "the most viable verification approaches today rely on private-sector actors working alongside BIS, leverage existing technologies, and scale without requiring large increases in government staffing" (Executive Summary). ^v2
- **IAPS: detection is not enforcement.** "These mechanisms are, however, designed to detect violations rather than enforce compliance on their own." Verification must be paired with follow-up investigation (Executive Summary). The conclusion concedes that "most of the mechanisms proposed here rely, to some degree, on trusting the exporter or chip owner". ^v3
- **IAPS: video can be faked.** Remote video inspections "are more susceptible to staging or manipulation—for instance, using AI to create synthetic video feeds—than physical visits" (Executive Summary). Enhanced KYC is a pre-export screen and "cannot be used as an ongoing monitoring tool" (Executive Summary). ^v4
- **IAPS: a testbed for treaties.** Building export-control verification "provides an opportunity to test the mechanisms that could support broader AI agreements in the future" (Executive Summary). ^v5

## Summary

This is an implementation guide for BIS, the US export-control agency. It lists ten verification mechanisms that the authors judge implementable within about a year, using existing authorities, technology and private-sector auditors. Each has concrete steps and an assigned actor: BIS, the exporter, or a BIS-accredited auditor, though no accreditation scheme yet exists.

For location, it proposes:
- document-chain tracing;
- on-site inspections that verify credentials and physically probe equipment;
- remote video with anti-deepfake safeguards borrowed from IAEA practice;
- random short-notice return of chips to US posts;
- delay-based (ping) verification.

For end users, it proposes automated beneficial-ownership screening and audits of those checks. For end use, it proposes cross-checking declared use against business records and, if cloud access is regulated, auditing the FLOP that cloud providers supply to each customer.

The report's honesty lies in its limits. Ratings are expert judgment only, most mechanisms trust documents from the exporter, and end-use checks fail against front companies. Delay-based verification sees nothing in transit or in warehouses.

It is a practical menu that complements CSET's quantitative study. Where they overlap (ping-based verification plus inspections, investigative capacity as the bottleneck), they agree. They differ on cost by roughly an order of magnitude.

## Key numbers

- Horizon of about one year (Executive Summary). See f1.
- Ten mechanisms in three categories (summary table). See f2.
- BIS's FY2027 budget request: $450 million (Executive Summary). See f4.
- Delay-based verification: under $1m for firmware and $2.5–12.5m a year for landmark servers (Delay-Based section; repeating Brass and Aarne 2024). See f5.
- GPU replacement rate of 0.45% a year in a fleet of 1,056 (Random Return Requests; repeating Cui et al.). See f8.
- Example return deadline of 24–48 hours (Random Return Requests).

## Methods and limits

- A design synthesis drawn from IAEA safeguards, financial compliance and AI-governance literature. Nothing was piloted or measured.
- Effectiveness and cost are rated qualitatively (f10). There are no detection rates.
- Much of the evidence is second-hand: IAPS's own earlier reports, press reports about NVIDIA, and an indictment.
- The delay-based cost is far below CSET's estimate for a similar system ($3.1–72.4m a year, including $5–50m of firmware). Treat both as rough.
- The authors note that the most concerning end uses (e.g. WMD development) "may not be exceptionally large" in compute, which limits end-use verification (End-Use Verification, footnote).

## Additional source check — 2026-10-13

Codex-1 read §1.2, §1.3 and Appendix: Methodology in [the September arXiv edition](https://arxiv.org/html/2609.07637v1). This adds a version of the same work, preserving August 19 as the original publication date. The methodology qualification already appears in f10; the earlier importer already read the full PDF.

- Existing records capture "cumulative shipments rather than current on-site inventories" (§1.2). As of this edition; checked 2026-10-13. Original report description of the proposed inventory cross-check, without a fresh audit of BIS recordkeeping. ^f11

**Importer assessment.** Camera identity certificates authenticate a device; their presence alone does not demonstrate truthful location or a live scene. §1.3’s assurance language requires that distinction. No camera spoofing experiment was read. The dot’s claim about an unconfirmed geolocation/timestamp footnote was not located in the retrieved text and remains only in the archived draft. Identifier bibliography verification remains pending.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
