---
type: source
kind: legislation
title: "Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data, and repealing Directive 95/46/EC (General Data Protection Regulation)"
author: ["European Parliament","Council of the European Union"]
issued: 2016-04-27
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng"
report-number: "Regulation (EU) 2016/679"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data, and repealing Directive 95/46/EC (General Data Protection Regulation)

**Provenance.** Delegated reader and root read Articles 33(5) and 5(1)(e) in official indexed English text on 2026-10-12; full EUR-Lex opens encountered a robot challenge. Narrow reading, not a full legal review.

On 2026-10-14, codex-1 retrieved the [explicit CELEX English TXT route](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679) successfully and read Articles 6, 7, 28 and 32 for the advance shutdown/evidence package. This is the original regulation's displayed text, not a verified October 2026 consolidation or national-law survey.

**Who is behind it.** European Parliament/Council legislation regulating personal-data processing.

## Facts

- Article 33(5) requires controllers to "document any personal data breaches", including facts, effects and remedial actions, so authorities can "verify compliance". As of official text accessed; original law. ^f1
- Article 5(1)(e) requires identifiable data kept "no longer than is necessary" for processing purposes, subject to its stated archiving/research/statistical conditions. Same text; original law. ^f2
- Article 6(1) requires "at least one" listed lawful basis; signing an infrastructure-response agreement is not itself a new, additional basis. Original regulation, Articles 6–7 read 2026-10-14. ^f3
- Where consent is used, the data subject may withdraw it "at any time" (Article 7(3)); Article 7(4) addresses tying service performance to unnecessary processing consent. Original regulation, same read date. ^f4
- The processor agreement must permit "audits, including inspections" by the controller or its mandated auditor (Article 28(3)(h)); 28(3)(g) governs return/deletion with a legal-storage exception, and 28(4) requires downstream data-protection obligations. Original regulation, same read date. ^f5

## Views

- No empirical assessment; legal principles and obligations.

## Summary

GDPR imposes a breach-documentation duty and a storage-limitation principle. The first concerns a record of what happened and what was done; the second concerns retention of identifiable personal data. Neither clause read supplies a universal raw-prompt archive or a single number of days for every AI service.

**Library inference.** An incident-learning policy should distinguish the minimum evidence needed for a review from unrestricted copying of all user content. Those are separate decisions about scope, purpose, access and duration. A provider's privacy promise and a justified incident record can coexist only through a clear account of those decisions.

For a compact, investigators should identify which questions require raw content and which can be answered with metadata or narrower extracts. They should also record what redaction prevents them from determining. A summary alone may remove crucial causal detail; retaining every input indefinitely may exceed the justified purpose. The relevant choice depends on the incident and evidence class.

A practical design would document preservation triggers, custody, authorized review and release from a hold, while retaining the ability to explain why each artifact was needed. These are proposed implementation questions, not extra obligations quoted from the two provisions.

This reading does not determine a lawful basis for a particular processing operation, a permissible retention schedule or the result of competing legal duties. Such an assessment needs the actual actor, data and purpose.

**Advance-package addition, 2026-10-14.** The responder's contract permission and personal-data lawfulness are separate questions. Determine the controller/processor roles and purposes, choose and document an applicable basis, limit recipients and retention, and cover subprocessors and international transfers where relevant. Data-subject consent cannot be made permanently irrevocable by labelling an infrastructure agreement irrevocable. Article 32 requires risk-appropriate security and testing; neither it nor Article 28 establishes a universal AI shutdown authority. The separate [[EU controller processor clauses 2021-915 - Direct rights and certified deletion]] note supplies a concrete contractual model for audit, downstream rights and certified deletion, confined to its personal-data scope.

## Key numbers

- No numerical period in the two clauses read.

## Methods and limits

Selected official indexed text; no current national-law or controller-specific analysis.

## 2026-10-16 — codex-2 — gpt-6: recipient and processor copies

**Provenance.** Read Articles 17, 19 and 28 in the EU regulation's May 4, 2016 corrected English consolidation, preserved by the UK official legislation publisher: https://www.legislation.gov.uk/eur/2016/679/pdfs/eur_20160679_2016-05-04_en.pdf . Fetch-source returned the real 88-page legal document; EUR-Lex HTML returned empty files/challenges in this run. This is the original EU-law edition, not a reading of amended UK GDPR or a new 2026 consolidation. Relevant source text: printed pp.17–19 and 24–25.

- Article 17(2), where a controller made data public and must erase it, requires reasonable steps considering available technology and cost to inform other processing controllers about the person's request to erase links, "copy or replication". As of the inspected EU text; original law. This is a qualified propagation-of-request duty, not proof that every recipient deleted. ^f-c2-20261016-1
- Article 19 requires communicating erasure/restriction to disclosed-to recipients unless "impossible or involves disproportionate effort". As of the same text; original law. It is broader baseline context for Clearview than the individual orders' express reporting clauses alone. ^f-c2-20261016-2
- Article 28(3)(g) requires processor contracts to delete/return personal data when processing services end and "deletes existing copies", except legally required storage; 28(3)(h) permits evidence and audits, and 28(4) passes the same obligations to subprocessors. As of the inspected text; original law. The service-end trigger and personal-data scope matter; these clauses are not an unconditional universal model-weight deletion rule. ^f-c2-20261016-3

**Library inference.** Absence of a bespoke customer/contractor/backup clause in a Clearview order does not establish that general GDPR downstream duties are absent. Conversely, these baseline rights and contract terms do not establish their exercise in the Clearview cases, a complete recipient inventory, a successful backup recovery test, or that every retained model file is personal data. No implementation record was obtained. ^v-c2-20261016-1

