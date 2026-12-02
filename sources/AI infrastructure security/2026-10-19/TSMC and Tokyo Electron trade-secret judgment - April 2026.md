---
type: "source"
kind: "judgment"
title: "智慧財產及商業法院刑事判決：114年度刑國營訴字第1號、第2號、115年度刑國營訴字第1號"
author: ["智慧財產及商業法院"]
issued: "2026-04-27"
publisher: "Judicial Yuan, Taiwan"
link: "https://judgment.judicial.gov.tw/FJUD/printData.aspx?id=IPCM%2C115%2C%E5%88%91%E5%9C%8B%E7%87%9F%E8%A8%B4%2C1%2C20260427%2C4"
report-number: "114年度刑國營訴字第1號、第2號；115年度刑國營訴字第1號"
tier: 1
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["Insider recruitment and economic-espionage evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TSMC and Tokyo Electron trade-secret judgment, April 2026

**Provenance.** Public, substantially redacted Chinese trial judgment, read directly from Judicial Yuan's HTML text after following news coverage to the court. Matching [court summary](https://www.judicial.gov.tw/tw/cp-1888-1534131-c9241-1.html) also read; it is an account of this same decision. No unredacted secret exhibits were sought. ROC years 112/113/114/115 correspond to 2023/2024/2025/2026. Section references below follow the judgment, not webpage line counts.

**Who is behind it.** Intellectual Property and Commercial Court panel: presiding judge Chang Ming-huang (張銘晃), judges Feng Hao-ting (馮浩庭) and Peng Kai-lu (彭凱璐). Judicial findings based on admissions, witnesses, company records, forensic reports and logs. Company-supplied containment claims remain identified as such. Public text conceals most technical details.

**Subsequent status.** The April decision allowed appeal. [[TSMC trade-secret appeals - July 2026]] reports the Supreme Court's July 30 rejection of Chen Li-ming's and Chen Wei-chieh's appeals; Wu and Ko's terms had become final in May. Lu's appeal remained pending in that July report. No primary Supreme Court disposition or later Lu outcome was obtained in this run.

## Facts

- The judgment sentenced Chen Li-ming to an aggregate ten years: "應執行有期徒刑拾年"; Wu Ping-chun to three, Ko Yi-ping to two and Chen Wei-chieh to six; Lu Yi-yin received ten months suspended for three years for evidence destruction (主文). TEL Taiwan's NT$150 million aggregate fine was suspended for three years, conditioned on NT$100 million to TSMC and NT$50 million to the treasury within one year after finality: "應執行罰金新臺幣壹億伍仟萬 元" (主文). Original April 27, 2026 findings; these are not the prosecutors' requested terms. ^f1
- The earliest dated copying in the judgment occurred on August 18, 2023: "於112年8月18日上午11時許"; Wu displayed information on his company laptop and Chen photographed six images (事實一(一)). A related weekly report was emailed to TEL Taiwan and Japan on August 25. Original finding; it predates the August 2025 publicity by almost two years. ^f2
- Subsequent 2nm copying used authorized staff's work-from-home access: "連線遠距工作平臺" followed by Chen photographing the display, on February 13 and May 15, 2025 (事實一(三)–(四)). The May event included Chen himself searching/opening files after Ko connected. Original findings, not evidence that every remote session was malicious. ^f3
- The A14 branch used another person's credentials after Chen Wei-chieh had changed departments: "向不知情且無犯罪故意之同事○○○借用帳號密碼" (事實一(五), May 9, 2024). He downloaded flow data, later photographed it, cropped account/avatar borders and adjusted exposure to obscure a dynamic watermark. Original finding; A14 means 14 angstroms, not 14 nanometres. ^f4
- TSMC's security department noticed an abnormality, began interviews on June 10, 2025 and compared database access records: "乃自114年6月10日起陸續訪談" (事實一). With consent, phones went for forensic examination; on June 13, keyword OCR of Chen's image files identified specified secret images: "再以「OCR」光學字元辦識關鍵字" (same section). The judgment does not disclose the first alert's rule or its exact time. ^f5
- The additional A14 theft escaped that first review: "亦未發現本案圖檔涉及台積電公司14埃米製程流程之機密資訊" (理由乙、貳、一(五)2). The court says TSMC had not independently detected Chen Wei-chieh's acquisition, the cropped pictures no longer visibly showed watermark/account, and investigators proceeded after Chen Li-ming disclosed its outline. Original judicial assessment of a separate discovery path. ^f6
- Onward-disclosure scope was presented as TSMC's investigation result: "均未洩漏與東京威力公司及其母公司日本TEL公司以外之第三方" (理由乙、參、一(一)1, citing TSMC's September 9, 2025 submission). The court used this in mitigation. It does not establish that nothing left TSMC or that no information reached Japan; the findings include TEL/Japan reports. ^f7
- The court acknowledged existing TEL security arrangements, including "限制轉寄與複製權限等措施" (理由乙、參、二(一)). It nevertheless found no risk reassessment based on Chen's performance goals and inadequate concrete controls for collecting former-employer information (same section, item 2). Original corporate-liability finding, not a claim that TEL had no controls. ^f8
- TEL suspended the employee's access after discovery, supplied electronic records and decryption assistance, and agreed with TSMC and its parent to strengthen protection/sharing principles: "並有與台積電公司協商強化就類似事件之再發生建立防止措施之具體作為" (理由乙、參、二(二)). The agreement's terms were expressly withheld: "相關和解條件，因三方約定保密，爰不予揭露". Original finding of responsive steps, without public implementation specifications or effectiveness results. ^f9
- The court recorded deletion of copies from TEL Taiwan/Japan cloud systems based on TSMC's March 26, 2026 filing and confirmation: "現已刪除留存在東京威力公司、日本TEL公司雲端系統之相關電磁紀錄" (理由乙、伍、二). This is the documented parties' confirmation accepted by the court, not an independent audit of all possible copies. ^f10

## Views

- The court held that intent to use protected information outside Taiwan sufficed; actual foreign use was not necessary (理由乙、壹、一(二)2–3). This is the judgment's legal reasoning, not proof that a rival foundry used the information. ^v1
- The court found that performance appraisals praising difficult-to-obtain customer/competitor information made the supplier's supervision duty concrete (理由乙、壹、一(三) and 參、二). It did not accept generic compliance measures as sufficient for the particular risk. ^v2

## Summary

The court found a series of distinct acquisitions rather than one continuous incident. Chen Li-ming left TSMC in December 2022 and joined TEL Taiwan as a marketing/product manager. Seeking equipment opportunities, he solicited current TSMC colleagues. The conduct included on-site screen photography in August 2023, photographing work-email attachments during a dinner in May 2024, and photographing files opened through remote work in February and May 2025. A separate A14 branch involved borrowed credentials, downloads, edited photographs and later incorporation of information into supplier reports.

Detection was staged. TSMC began interviews and log comparisons in June 2025; forensic OCR then identified some phone images. The court states that the A14 material was not identified in that first review and that the additional suspect's conduct was uncovered after Chen's disclosure. Thus a single company announcement about early detection cannot supply one detection latency for every theft. Calculated from the judgment's dates, August 18, 2023 to the June 10, 2025 interview start is 662 days; May 15 to June 10 is 26 days. These are intervals to a documented investigative milestone, not measured alert latency or continuous exfiltration duration.

Corporate liability rested on inadequate supervision in a known risky business context, despite existing security controls. The court credited access suspension, investigative cooperation, deletion confirmations and a prevention agreement. Public terms do not show precisely what remote-access, image-capture, credential-sharing or supplier-review controls changed, nor whether changes were tested. The court's treatment of TSMC's no-further-third-party account must remain narrower than a categorical claim that no secrets were leaked.

## Key numbers

- Prison terms 10/3/2/6 years; evidence-destruction term ten months suspended three years (主文).
- TEL fine NT$150 million suspended three years; conditions NT$100 million to TSMC plus NT$50 million to treasury within one year after finality (主文).
- Calculated elapsed intervals to June 10 interviews: 662 days from earliest dated copying; 26 days from May 15 copying (事實一 and 一(一)/(四)).

## Methods and limits

The public judgment cites admissions, witnesses, access/desktop/cloud logs, forensic examinations and company filings. Most technical substance and some testimony are redacted. Tables/annexes referenced in the judgment are not included in the fetched print-text edition. No detector performance, full population of copied material or independently tested remediation results are published. The accompanying full text preserves the public HTML edition with clearly marked omissions of irrelevant personal/family/medical mitigation passages.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/TSMC Insider Theft - Court Findings on Detection and Control Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Combined trial judgment,public redacted HTML.

**Who is behind it.** Court panel judgment; accepted company testimony and forensic evidence not independently audited by this reader.

### Facts

- Interviews began June 10, 2025 after abnormalities; first alert date unspecified. Exact excerpt: "乃自114年6月10日起陸續訪談" (事實一 openingparagraph). As of 2025-06-10. Original judicial finding from cited investigation evidence. ^c1imp-20261019-39-f1
- Earliest dated copying occurred August 18, 2023. Exact excerpt: "於112年8月18日上午11時許" (事實一(一)). As of 2023-08-18. Original judicial finding. ^c1imp-20261019-39-f2
- Phone forensic OCR review occurred June 13, 2025. Exact excerpt: "再以「OCR」光學字元辦識關鍵字" (事實一 openingparagraph). As of 2025-06-13. Original judicial finding. ^c1imp-20261019-39-f3

### Reading limits

Read originalheading, relevant facts/detection paragraphs and reasoning excerpts; public technicalredactions; no privateexhibits or replication. Do not reproduce privatepersonalfamily/medicalmitigation data in fulltext.

Other public docket rendition of this same combined judgment: https://judgment.judicial.gov.tw/FJUD/printData.aspx?id=IPCM%2C114%2C%E5%88%91%E5%9C%8B%E7%87%9F%E8%A8%B4%2C2%2C20260427%2C1. This is not a separate work, despite a different lead case in the URL. No appeal/finality review was performed.
