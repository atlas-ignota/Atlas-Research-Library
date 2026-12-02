---
type: source
kind: report
title: "An audit of algorithms: Nine algorithms used by the Dutch government"
author: ["Netherlands Court of Audit"]
issued: 2022-05-18
publisher: "Netherlands Court of Audit (Algemene Rekenkamer)"
link: "https://english.rekenkamer.nl/documents/2022/05/18/an-audit-of-9-algorithms-used-by-the-dutch-government"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance"]
topics: ["AI adoption in government","Government AI procurement and audit"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# An audit of algorithms: Nine algorithms used by the Dutch government

**Provenance.** This is the English edition of the Netherlands Court of Audit's second audit of central-government algorithms. The PDF has 58 pages, is dated "The Hague, May 2022" and names a translator. The landing page says the report went to both houses of parliament on 18 May 2022, together with the 2021 Accountability Audit. PDF: https://english.rekenkamer.nl/site/binaries/site-content/collections/documents/2022/05/18/an-audit-of-9-algorithms-used-by-the-dutch-government/An+Audit+of+Algorithms.pdf. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read chapters 1–6 and Appendices 1, 2 and 5 and checked every quote. Appendix 3 (the audit framework) was only skimmed. The organisations' full responses, which are in Dutch on the Court's website, were not read. Page numbers are the printed page numbers.

**Who is behind it.**
- The Dutch supreme audit institution, which reports to parliament.
- It had direct access to the systems it audited: "we were given access to the models used for the algorithms" (§4.7, p. 35).
- It audited against its own framework, from its 2021 report "Understanding algorithms". It says the framework rests on "existing standards, criteria, guidelines and legislation", including ISO/IEC 27002 for the IT controls (§6.2, p. 41).
- Its stance is accountability and compliance. Some of the audited bodies disputed its findings (f7).
- The Court is the auditor here, not an interested vendor.

## Facts

- Result: "three of the nine algorithms that we assessed satisfy the requirements of our audit framework" (§1.1, p. 5). The other six "are not fully compliant with the audit framework" (§4.2, p. 22). An algorithm counts as not fully compliant "if there is a high residual risk in respect of one or more key aspects" (ch. 4, p. 20). As of early 2022; original finding. ^f1
- The cases were chosen by risk: "Our selection is not a cross-section of all the algorithms used by central government as it is based on the degree of risk that they pose" (§2.2.2, p. 11). So the six-of-nine figure is not a failure rate for government algorithms. The nine ranged from decision trees to passport-photo image recognition and a self-learning police model. "none of the algorithms we audited is both technically complex and also responsible for taking automated decisions" (p. 13). ^f2
- Vendor black box: the National Office for Identity Data (RvIG) had outsourced its passport-photo algorithm. The algorithm "has become a ‘black box’ for the National Office. This is because the contract with the supplier does not contain any clear agreements about the algorithm" (§4.3, p. 25). RvIG "is not aware of the variables that are used for checking passport photographs" (§4.7, p. 33). The problem is contractual access, not opacity built into the model. ^f3
- IT controls: "six of the organisations included in our audit do not know whether access to the data and the algorithm is restricted to authorised members of staff" (§4.6, p. 31). ^f4
- Bias checks: "in most cases, no checks are made to identify the presence and consequences of bias" (§4.4, p. 26). The Court says this means it cannot rule bias out. It does not say it found discriminatory outcomes. ^f5
- Method: controls were assessed "based on documentation, interviews and observations during interviews", and "The initial assessments were always made by at least two auditors" (App. 1, p. 44). ^f6
- Responses: the Minister for Digitalisation was "sufficiently confident that, for the time being, the risks identified can be adequately controlled" by the measures already in place (§6.1, p. 40). The Court notes that some audited organisations "do not agree with some or all of our findings". It calls the responses of the Directorate-General for Migration and the police "a matter of concern" (§6.2, p. 41). ^f7

## Views

- **Court of Audit: four recommendations.** It repeats two from 2021 and adds two new ones (§1.2; ch. 5):
  - document agreements and monitor compliance where algorithms are outsourced or bought;
  - protect algorithms with IT general controls designed for them;
  - check for bias "both during the design of algorithms and during their use";
  - take algorithms into account when supervising arm's-length bodies.

  Its reasoning on outsourcing: "We found that outsourced algorithms become black boxes, and that it is unclear which aspects of the data are taken into account in arriving at a decision" (§5.1, p. 37). ^v1
- **Court of Audit: simple systems matter too.** "In fact, simple algorithms in particular are just as likely to have a big impact on private citizens as the more complex algorithms" (ch. 1, p. 4). ^v2
- **Court of Audit: not using algorithms also has costs.** "There are also disadvantages in not using algorithms" (§4.2, p. 23). After the benefits department stopped using its discriminatory risk model, "more staff are needed to check the applications" (p. 24). ^v3
