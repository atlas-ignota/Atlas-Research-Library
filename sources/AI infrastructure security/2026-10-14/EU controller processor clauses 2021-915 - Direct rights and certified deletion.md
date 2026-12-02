---
type: "source"
kind: "legislation"
title: "Commission Implementing Decision (EU) 2021/915 of 4 June 2021 on standard contractual clauses between controllers and processors under Article 28(7) of Regulation (EU) 2016/679 and Article 29(7) of Regulation (EU) 2018/1725"
author: ["European Commission"]
issued: "2021-06-04"
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32021D0915"
report-number: "Decision (EU) 2021/915; OJ L 199, 7.6.2021"
accessed: "2026-10-14"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Commission Implementing Decision (EU) 2021/915 of 4 June 2021 on standard contractual clauses between controllers and processors under Article 28(7) of Regulation (EU) 2016/679 and Article 29(7) of Regulation (EU) 2018/1725

**Provenance.** Read the decision, recitals, contractual clauses and annex templates in EUR-Lex’s English HTML. Found while tracing subcontractor obligations, independent audit and contractual verification of deletion. The short ELI and PDF routes returned empty bodies; the explicit CELEX TXT route supplied the document. This is distinct from international-transfer SCC Decision 2021/914.

**Who is behind it.** European Commission implementing decision with official model clauses. It standardizes controller–processor personal-data terms; it is not an AI shutdown statute, a signed agreement or an empirical verification standard.

## Facts

- Clause 7.6(d) permits a controller to mandate "an independent auditor", including appropriate physical-facility inspections. Original 2021 model clause, read 2026-10-14. ^f1
- Clause 7.7(e) requires a "third party beneficiary clause" allowing the controller to terminate a subprocessor contract and instruct erasure/return if the processor disappears, ceases legally or becomes insolvent. Original model clause, same dates. ^f2
- Clause 10(a) permits instructions to "suspend the processing of personal data" for a processor breach; 10(d) requires deletion and certification or return and deletion, subject to legally required storage. Exact certification anchor: "certify to the controller". Original clauses, same dates. ^f3
- The clauses "do not by themselves ensure compliance" with international-transfer obligations (1(f)); 7.8 requires the separate Chapter V route. Original clauses, same dates. ^f4

## Views

- The Commission’s recital 6 supports adding the clauses to a broader agreement and adding safeguards that do not contradict them or prejudice data-subject rights. It recommends a bounded contractual layer, not a replacement for the wider legal framework. No empirical confidence is stated. ^v1

## Summary

These clauses provide a particularly useful structural precedent for an advance shutdown package: authority and evidence duties can extend beyond the first contractor. The processor must impose substantially the same data-protection obligations on a subprocessor and remains responsible for performance. The controller can audit directly or through an independent auditor. A required third-party-beneficiary clause supplies a direct route to terminate the subprocessor relationship and request erasure or return when the main processor has disappeared or become insolvent.

For an AI response arrangement, the analogous design would give the named response body direct contractual rights against participating infrastructure suppliers, rather than leaving every request dependent on a potentially absent intermediary. This is an analogy, not a statement that the SCC already grants such an AI right. Its disappearance trigger concerns the processor, and its protected subject is personal data processed on the controller’s behalf. Loss of control of an AI does not automatically satisfy that trigger.

The decision also separates suspension, ending the relationship, deletion and evidence. A processor breach can trigger an instruction to suspend personal-data processing. At termination the controller chooses deletion with certification, or return and deletion of existing copies, with an exception for mandatory legal storage. A contractual certificate is an evidence obligation; the source does not show that any particular certificate is accurate or that inference has stopped.

A broader package would need additional workload, model-artifact, account and execution duties, plus a testable verification schedule. These SCC do not authorize remote access to unrelated infrastructure or substitute for a lawful personal-data processing basis. They also do not by themselves cover international transfers; the separate transfer rules and instruments still apply.

## Key numbers

- Clause 10(b)(1): compliance after suspension must be restored within a reasonable time and in any event one month, or the specified termination right applies. This is not a permitted delay before suspending an unsafe workload.
- Four annexes specify parties, processing, security measures and specifically authorized subprocessors.

## Methods and limits

Decision and substantive clauses read; annexes inspected as blank templates. No signed DPA, national contract enforcement, data-subject standing case or actual erasure audit was examined. Application to model copies and compute execution is a proposed extension.
