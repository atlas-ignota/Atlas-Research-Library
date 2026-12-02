---
type: "source"
kind: "report"
title: "In the Matter of Mimecast Limited — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2024-10-22"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2024/33-11322.pdf"
report-number: "33-11322; 34-101400; 3-22271"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Mimecast Limited — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order

**Provenance.** Official SEC settlement order, read findings and relief. Mimecast SEC order - Selective customer and code scope disclosure 2024 - Full text.

**Who is behind it.** Negotiated SEC findings, accepted without admitting or denying them (except jurisdiction), rather than findings after trial. The Commission is both enforcer and issuer of the account; cooperation credit affected the penalty. Sections 17(a)(2)/(3) allow negligence liability, without proof of scienter.

## Facts

- Mimecast's early 2021 filings quantified the certificate-related connection and a small targeted subset but omitted access to encrypted credentials for approximately “31,000 customers” and server/configuration information for approximately 17,000, out of approximately 40,000 customers (¶¶6,8,10–14, pp.3–4). Original SEC 2024 finding. These categories overlap and are not counts of customer accounts successfully exploited. ^f1
- Investigation found “no evidence” of access to the relevant decryption keys or customer email/archive data (¶8, p.3). Original finding, 2024 account of the investigation; retain the distinction between encrypted-credential access and plaintext/customer-email compromise. ^f2
- March 16, 2021 disclosure described a “limited number” of repositories and code insufficient to build/run a service; SEC found omission of the sensitive functional scope misleading (¶¶15–16, p.4). The stolen code was 58% of exgestion, 50% of M365 authentication and 76% of M365 interoperability code. It was still a small portion of the complete product code. Original findings; percentages have three separate functional denominators. ^f3
- Penalty “$990,000”, payable within ten days, and cease-and-desist relief (§IV.A–B, p.6). SEC credited extensive cooperation and internal-investigation sharing; knowingly false/misleading regulator submissions can reopen the reduction (§IV.D, p.7). Original 2024 disposition. ^f4

## Views

- SEC reasons that the security function of stolen code can matter even if it is a small portion of the total product (¶16). Its conclusion is a materiality assessment, not proof that the code enabled a later attack. ^v1

## Summary

Mimecast disclosed several true components of the incident, including stolen encrypted credentials and some source-code access. The SEC objection was the resulting overall impression: quantification for the narrower certificate event, no corresponding scale for the broader credential/configuration access, and a repository count that did not reveal the functions represented in the stolen code.

This makes the order particularly useful for incident summaries that mix different denominators. Numbers for tenants targeted with one certificate cannot stand in for customers whose encrypted credentials were accessed. Likewise, fraction of all product code and fraction of a security-critical component answer different questions. The enforcement record preserves the important limiting result that investigators found no evidence of key or email/archive access. It does not show that every omitted technical percentage is independently material.

## Key numbers

- About 31,000 credential / 17,000 configuration customers, against about 40,000 total (¶¶6,8,14; ^f1).
- 58% / 50% / 76% of three functional code subsets (¶16; ^f3).
- $990,000 penalty (§IV.B; ^f4).

## Methods and limits

Negotiated findings; no post-enforcement disclosure measurement. Preserve encrypted/plaintext and accessed/exploited distinctions, and do not sum overlapping populations or apply component percentages to the whole product.
