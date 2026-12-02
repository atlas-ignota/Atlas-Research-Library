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
title: "In the Matter of Morgan Stanley Smith Barney LLC: Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15b and 21C of the Securities Exchange Act of 1934 and Sections 203(e) and 203(k) of the Investment Advisers Act of 1940, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2022-09-20"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2022/34-95832.pdf"
report-number: "Exchange Act Release 95832; Investment Advisers Act Release 6138; File 3-21112"
tier: 1
license: "U.S. federal government work"
---

# Morgan Stanley Smith Barney: SEC device disposal order (2022)

**Provenance.** Original settled SEC order, found through the September 2022 enforcement release. Read the official eleven-page PDF, particularly findings ¶¶1–19 and the penalty. This is the underlying order rather than a separate incident from the OCC's 2020 action. Full text: Morgan Stanley Smith Barney - SEC device disposal order 2022 - Full text.

**Who is behind it.** SEC enforcement findings accepted in settlement without MSSB admitting or denying them, except jurisdiction. Findings are not binding on other persons. The order is authoritative evidence of the regulator's findings, not a contested trial judgment or a complete victim-harm study.

## Facts

- The 2016 Poughkeepsie/Columbus project handled approximately 4,900 devices, "many of which were non-databearing devices"; it included 53 RAID arrays holding approximately 1,000 hard drives, plus approximately 8,000 backup tapes (¶1, p.3). As of the 2022 order; original SEC findings. The 4,900 assets are not 4,900 exposed drives or records. ^f1
- The approved erasure subcontractor was replaced without MSSB's approval. The replacement assumed drives were already wiped and issued "Certificates of Indemnification", which the mover called destruction certificates; MSSB did not review them (¶¶4–8, pp.3–4). As of 2016; original SEC findings. This establishes a failed custody/erasure process. ^f2
- Discovery came from an outside buyer: on October 25, 2017, "nearly a year after the completion" of decommissioning, an Oklahoma IT consultant emailed that he had bought auction drives and "had access to MSSB’s data" (¶9, p.4). MSSB eventually repurchased his drives; no count for that purchase is given. As of October 2017; original finding of actual outsider access. ^f3
- In June 2021 MSSB obtained fourteen further drives from a downstream purchaser. Forensics found thirteen contained "at least 140,000 pieces of customer PII" (¶11, p.5). As of June 2021; original findings. Pieces of PII are neither distinct people nor proven fraudulent transactions. Most 2016 hard drives remained missing at the order date. ^f4
- In July 2020 MSSB notified "approximately 15 million impacted customers" that devices believed wiped still held some unencrypted data (¶12, p.5). As of July 2020; original findings. This is the notification population, not a forensic count of customers whose data outsiders recovered. ^f5
- The 8,000 tapes had only a downstream vendor's January 19, 2018 email claiming June 2016 incineration: MSSB had "no other verification" or documentation (¶10, pp.4–5). Original findings as of 2022; insecure destruction evidence, not a finding that tape data was recovered. ^f6
- For branch WAAS caches, 500 devices were decommissioned in 2019; four were recognized missing in February 2020, and a 2021 historical inventory found another 38 (¶¶14–19, p.6). The latter inventory included devices retired before 2019: "an additional 38 devices could not be located". Original findings. Forty-two is not forty-two proven readable outsider recoveries from the 2019 cohort. ^f7
- Encryption was activated in 2018, but a manufacturing flaw meant "only newly created or overwritten data was encrypted" (¶15, p.6). As of the 2018 activation; original finding explaining why older cache data remained unencrypted. ^f8
- MSSB agreed to "a civil money penalty in the amount of $35,000,000" (§IV.C, p.10). Order issued September 20, 2022; original legal disposition. The order does not identify a resulting identity-theft or financial-fraud population. ^f9

- The RAID drives left together: MSSB "transported hard drive shelves with the drives in place", and a downstream sale likewise included drives in their shelves (¶¶30–31, p.9). Original findings as of 2022; the order explains that assembled operational drives were needed to reconstruct striped data. ^f10

## Views

- The SEC finds MSSB's vendor qualification, subcontractor monitoring, resale policy and disposal procedures inadequate; its reasoning links available warning signs to failures to supervise the custody chain (¶¶20–30). Regulatory assessment in a settled proceeding; no quantitative confidence estimate. ^v1

## Summary

A moving company was supposed to route equipment through an erasure specialist, with inventory records and disposal evidence available to MSSB. After that relationship stopped, the mover sold equipment to a different business that believed erasure had already occurred. Documents accepting possession and risk were passed off as destruction certificates. This was a supplier-change and record-review failure as well as a failure to wipe.

The strongest observed endpoint is actual buyer access in October 2017, almost a year after completion of the 2016 project. A second recovery in June 2021 supplied a specific forensic result: thirteen of fourteen recovered drives held at least 140,000 pieces of PII. The order provides no basis for expanding that tested result to every device, every missing drive, or every notified person. The 15 million figure describes customers notified in July 2020.

Branch-cache losses were discovered through reconciliation rather than a reported buyer. Four missing devices were discovered in February 2020 after the 2019 retirement; another 38 came from a wider historical inventory in 2021. The SEC reports potential readable data, without saying these caches were recovered by outsiders. Tapes form a third evidence category: destruction asserted in email but inadequately verified.

## Key numbers

- Approximately 4,900 mixed assets; 53 RAID arrays with approximately 1,000 drives; approximately 8,000 tapes: 2016 project, ¶1.
- Fourteen drives obtained June 2021; thirteen positive; at least 140,000 PII pieces: ¶11.
- Approximately 15 million notified July 2020: ¶12.
- Four plus 38 missing historical branch devices: ¶¶16–17; $35 million penalty: §IV.C.

## Methods and limits

Regulatory reconstruction and forensic findings summarized in the order; raw images, disposal manifests and individual records are not public here. No exact final-disposal date for each drive, complete recovery rate, subsequent misuse estimate, or attributable victim-loss total. Do not add the SEC and OCC penalties as two separate breaches.
