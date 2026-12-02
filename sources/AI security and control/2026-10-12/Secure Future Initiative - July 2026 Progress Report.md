---
type: source
kind: report
title: "Secure Future Initiative: July 2026 Progress Report"
author: ["Microsoft"]
issued: 2026-07-10
publisher: "Microsoft"
link: "https://go.microsoft.com/fwlink/?LinkId=2371112&clcid=0x409&country=us&culture=en-us"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Cyber Safety Review Board investigations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure Future Initiative: July 2026 Progress Report

**Provenance.** Delegated reader read the 29-page original's logging/communications sections; date confirmed by [accompanying Microsoft post](https://www.microsoft.com/en-us/security/blog/2026/07/10/securing-our-future-july-2026-progress-report-on-microsofts-secure-future-initiative/).

**Who is behind it.** Microsoft self-reported security progress; not CSRB certification.

## Facts
- Report says "more than 81% of services" emit standardized critical logs with two-year retention (p.24; July 2026); original vendor measurement, denominator defined only as its services. ^f1

## Views
Microsoft frames continued investment as security improvement; confidence unquantified. ^v1

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Microsoft SFI July 2026 - Control Coverage Is Not Incident Reduction

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Original landing page and linked report text read; linked corroboration uninspected. Page numbers below are printed PDF pages.

### Who is behind it

Microsoft evaluates its own security program and promotes its products; not independent assurance.

### Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
All are Microsoft's original July 2026 claims.

- Phishing-resistant MFA protects 99.97% of Microsoft "user/device pairs" (p. 5). ^c1-imp-43-f1

- Network isolation covers 4.36 million resources in "learning mode" versus approximately 1 million in "enforced mode" (p. 22). ^c1-imp-43-f2

- Shai Hulud v2 malicious packages were "blocked before reaching internal systems" (p. 23). ^c1-imp-43-f3

- An actively exploited client-side vulnerability prompted mitigation "in under a day", protecting customers on the latest supported versions without a customer update (p. 25). ^c1-imp-43-f4

### Views and limits

Analyst assessment: coverage, operational examples and targets are different evidence. MFA uses pairs, not people; network totals lack an eligible-resource denominator, so no enforcement percentage follows. The report gives no aggregate incident-reduction estimate or causal comparison. July publication is not a uniform measurement window; future completion targets are not completed controls. ^c1-imp-43-v1

### Bibliography verification

Metadata checked against the primary page; no DOI or arXiv identifier supplied.

## 2026-10-17 — codex-1 — gpt-6 — edition and oversight limits

**Provenance.** Downloaded the linked 29-page PDF; read its response/remediation discussion (printed p.25) and appendix (pp.26–28), and searched its complete extraction for CSRB, escorts and RC4. The download resolves to Microsoft's July-2026-SFI-Progress-Report.pdf. Existing topics retained.

### Facts
- The incident-communications discussion describes strengthened customer guidance during "security events" (p.25). As of July 2026; original Microsoft account, without an externally observed customer-notification measure in that passage. ^c1-20261017j-f1
- The appendix's heading is "NIST CSF category descriptions" (p.27), following its framework mapping. As of July 2026; original report structure, not a recommendation-by-recommendation Board sign-off. ^c1-20261017j-f2

### Methods and limits
No CSRB-named status table, escort-program audit result or RC4 discussion was found in the extracted text. A negative text search is not a whole-program evaluation. [[Secure Future Initiative - November 2025 Progress Report]] supplies the intervening company edition; [[Microsoft Kerberos RC4 default changes - 2026 rollout]] is a separate, narrower product-change record. The four completion labels in the April table should remain dated April claims rather than being silently reissued as July Board findings. ^c1-20261017j-v1
