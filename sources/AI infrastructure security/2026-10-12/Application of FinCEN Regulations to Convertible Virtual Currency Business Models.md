---
type: source
kind: report
title: "Application of FinCEN’s Regulations to Certain Business Models Involving Convertible Virtual Currencies"
author: ["Financial Crimes Enforcement Network"]
issued: 2019-05-09
publisher: "Financial Crimes Enforcement Network"
link: "https://www.fincen.gov/system/files/2019-05/FinCEN%20CVC%20Guidance%20FINAL.pdf"
report-number: "FIN-2019-G001"
tier: 1
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Application of FinCEN’s Regulations to Certain Business Models Involving Convertible Virtual Currencies

**Provenance.** Payment agent read wallet and payment-processor sections; root checked hosted-wallet text in the official 30-page PDF. This is interpretive guidance, not a new legislative rule. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the 30-page fincen.gov PDF (printed page numbers equal PDF page numbers); all quotes and pages match. Additions only: f3 now notes that §4.6 begins on p.21 (the exemption analysis is on p.22), v1 now has locations (§1.1, p.2; §4.2, p.15; §4.2.2, p.17), and Key numbers now give the place in the source. Full text: Application of FinCEN Regulations to Convertible Virtual Currency Business Models - Full text.

**Who is behind it.** Treasury's financial-crime regulator explaining Bank Secrecy Act treatment of actual business functions. Classifications depend on facts, not marketing names.

## Facts

- Hosted wallets fall within a financial intermediary category: "Hosted wallet providers are account-based money transmitters" (§4.2.1, printed p.15). Issued 2019-05-09; original agency interpretation. ^f1
- Self-custody differs: "Unhosted wallets do not require an additional third party to conduct transactions." (§4.2.1, printed p.16). Same date; original description. Own-behalf goods/services payments are not money transmission in the described case. ^f2
- CVC payment processors transferring buyer value to merchants generally cannot use the ordinary payment-processor exemption (§4.6, pp.21–22; exemption analysis p.22). They "do not operate" through qualifying clearance/settlement systems (p.22). Same date; original interpretation. ^f3

## Views

- FinCEN emphasizes actual acceptance/transmission and control over funds in applying MSB rules; software labels alone do not settle regulatory status (§1.1, p.2; §4.2, p.15; §4.2.2, p.17). ^v1

## Summary

The guidance separates hosted wallet services, unhosted wallets and CVC payment processors by their actual functions. Hosted custodial providers can be money transmitters with AML-program identity/profile duties. A user controlling an unhosted wallet and buying goods or services for its own behalf is described differently. Intermediation of other parties' value can trigger obligations even when called payment processing.

The point is that accepting cryptocurrency for a compute seller's own service does not automatically make that seller a bank or money transmitter. Nor does a buyer's self-custody payment necessarily require a fresh regulated account at the purchase boundary. A specific facilitator needs analysis of its control over value, not assumptions based on the word noncustodial.

The regulatory distinction is relevant to funding access rather than proving agent independence. An autonomous program might spend funds initially supplied through a verified intermediary. That upstream account history does not demonstrate current operator control over each later purchase. Conversely, no intermediary at one payment boundary does not establish anonymity or immunity from sanctions and provider enforcement.

An assessment should map buyer, seller, custodian, facilitator and initial funding source separately, then identify which legal duty and verification signal attaches to each. Current codified bank/MSB provisions should be checked alongside this older interpretation.

## Key numbers

- FIN-2019-G001; issued 2019-05-09 (title block, p.1); 30-page guidance (pp.1–30). No operator-free-agent benchmark.

## Methods and limits

Interpretive guidance, with selected business-model sections read. Later specific rulings and state licensing requirements not exhaustively surveyed. Full text wanted; Codex cannot run fetch-source. (Update 2026-10-12: the full-text pass read the whole guidance; later FinCEN rulings and current codified rules were still not surveyed.)
