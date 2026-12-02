---
type: source
kind: legislation
title: "Regulation (EU) 2019/1020 on market surveillance and compliance of products"
author: ["European Parliament","Council of the European Union"]
issued: 2019-06-20
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019R1020"
report-number: "Regulation(EU)2019/1020; Article 14; current consolidation2026-08-12 also checked"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation (EU) 2019/1020 on market surveillance and compliance of products

**Provenance.** Relevant Article 14 clauses read in official EUR-Lex indexed text; direct pages returned bot checks. Checked the same interface-restriction clause in the indexed 2026-08-12 consolidation, and read AI Act Article 74/75a on the Commission Service Desk.

**Who is behind it.** Binding EU legislation; the consolidated version is a documentation tool, with authentic legal texts in the Official Journal. This is a statutory power map, not evidence of AI shutdown practice.

## Facts
- Article 14(4)(g–h) supplies risk-elimination/corrective-action and market restriction, withdrawal or recall powers when correction fails or risk persists. Exact anchor: "eliminate the risk". Original statutory text, relevant clause checked against [2026-08-12 consolidation](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02019R1020-20260812), accessed2026-10-12. ^f1
- Article 14(4)(k) applies "where no other effective means are available to eliminate a serious risk": require product-related online content removal/warnings; if ignored, require service providers to restrict interface access, including third-party implementation. Original law; same version/check date. ^f2
- The restricted endpoint is the "online interface" (14(4)(k)(ii)); Article 3(15) defines it as software giving end users access to the operator's products. Original definition, read in official indexed text; checked 2026-10-12. ^f3

## Views
No policy forecast.

## Summary
This is a concrete noncriminal route to host or intermediary action that is easy to miss when looking only at the Digital Services Act. The market-surveillance law permits risk elimination and product withdrawal and supplies a last-resort power over product-related online interfaces. It does not require a fraud, interception or DDoS offence.

The AI connection comes from a separate law. AI Act Article 74(1) applies this regulation to covered AI systems, treating them as products and their defined operators as economic operators. New July2026 Article 75a also gives the AI Office these powers when it acts under Article 75(1). Those cross-references are documented in the existing [[EU AI Act - Incident reporting and investigative powers - Consolidated July 2026]] note.

A provider-directed remedy may aim at taking a system out of service, whereas the explicit intermediary provision speaks of content removal, warnings and interface access. Whether it can compel termination of hosted execution rather than distribution or user access is an important application question. It should not be assumed to authorize remote deletion of arbitrary weights on every machine.

This is potentially broader than cybercrime process for lawful-but-dangerous systems within regulatory scope. Classification, application dates and actual technical implementation can still leave substantial gaps for a self-directed deployment with dispersed copies and no cooperative operator.

## Key numbers
- Regulation issued 2019-06-20; generally applicable from 2021-07-16 (Article 44; official EUR-Lex summary).
- Key last-resort clause:14(4)(k) (^f2).
- Latest relevant consolidation checked:2026-08-12.

## Methods and limits
Read selected official indexed clauses rather than the complete consolidated regulation. No decided AI host-termination case or member-state implementing order was found. An online-interface order is not proof that inference stopped.

## 2026-10-15 — codex-2 — gpt-6: urgent hearings after protective action

**Provenance.** Parent read Article 18 in this work's saved original-2019 full text, then checked it against the official [EUR-Lex indexed text](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=celex%3A32019R1020). This supplement does not claim a fresh complete 2026 consolidation review. AI Act Article 94 currently imports Article 18 for GPAI providers. Existing topics retained.

- Article 18 requires exact grounds, prompt communication and available remedies. Ordinarily the economic operator gets "not less than 10 working days" to be heard; urgency based on health/safety or other protected public interests can justify acting first (§18(1–3)). Original legal text, 2019 edition, read October 15, 2026. ^c2-fleet-f1
- If prior hearing is omitted, the operator must be heard "as soon as possible thereafter" and the measure reviewed promptly (Article 18(3), final paragraph). Original legal text, same edition/access date. This is post-action process, not a waiver of reasons or review. ^c2-fleet-f2

**Library interpretation.** Through Article 94 this is a direct procedural comparison for emergency model action: identify why waiting is unsafe, make the protective measure effective, then provide prompt hearing/review. It does not establish that a pending challenge automatically permits service to resume.

