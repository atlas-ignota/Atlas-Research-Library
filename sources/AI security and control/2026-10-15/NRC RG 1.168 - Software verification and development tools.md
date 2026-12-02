---
type: "source"
kind: "report"
title: "Verification, Validation, Reviews, and Audits for Digital Computer Software Used in Safety Systems of Nuclear Power Plants"
author: ["United States Nuclear Regulatory Commission"]
issued: 2013
publisher: "US Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML1307/ML13073A210.pdf"
report-number: "Regulatory Guide 1.168, Revision 2; July 2013"
accessed: "2026-10-15"
license: "US government publication"
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Verification, Validation, Reviews, and Audits for Digital Computer Software Used in Safety Systems of Nuclear Power Plants

**Provenance.** Original NRC guide, found through nuclear software-tool provisions. Read scope/status, §§C.1–C.7 and implementation. The [current digital references page](https://www.nrc.gov/reactors/digital/refguide) still lists Revision2 at access; the PDF's reference-line accession includes an apparent extra trailing digit, whereas its actual public URL is ML13073A210.

**Who is behind it.** NRC Office of Nuclear Regulatory Research; technical lead Karl Sturzebecher. Authoritative acceptable-method guidance, with explicit exceptions to endorsed IEEE standards. Not a new AI rule or evidence of a specific AI project.

## Facts

- Tool witnessing/review/testing may be omitted if the produced software is "subject to V&V activities that will detect flaws introduced by the tools" (§C.6, p.9). As of July2013 guide, checked October2026; original accepted-method condition. If this cannot be demonstrated, the guide applies to tool development. ^f1
- Design adequacy checking must be by "persons other than the designers", with technical, financial and managerial independence discussed in detail (§C.3, p.7). As of guide; NRC explanation of underlying quality-assurance requirements and its accepted implementation. ^f2
- The guide says compliance is "not required" (Purpose of Regulatory Guides, p.2). As of guide; original status statement. Regulations and applicable licensing commitments must be distinguished from this voluntary accepted method. ^f3

## Views

- NRC rejects treating outsourced V&V as transferring licensee responsibility; adequacy and independence must still be verified (§C.3). It also rejects the IEEE conditional-independence option described in its discussion (p.4). ^v1

## Summary

This gives a concrete pre-AI route by which a development tool can be used without proving every aspect of the tool itself: the delivered software must undergo V&V capable of finding the flaws the tool could introduce. If that cannot be demonstrated, tool development inherits the guide's provisions. A claim that output was merely reviewed is weaker than the stated condition; the error-detection capability needs substantiation.

That logic is relevant by inference to AI generators, but the guide never names LLMs. It also covers much more than functional testing: independence, lifecycle records, regression, reviews, audits and software integrity. The accepted baseline is IEEE1012-2004 and IEEE1028-2008 with NRC positions, plus tool handling under IEEE7-4.3.2-2003 as endorsed by RG1.152. Reading this older guide does not establish the entire current licensing basis of any plant or permission to substitute a novel AI proof for a required task.

## Key numbers

- Revision2, July2013; §C.6 p.9 contains the tool-output route.
- Integrity level4 or mapped equivalent for safety-system software (§C.1, pp.6–7); this is the IEEE integrity scheme discussed by the guide, not IEC SIL4.

## Methods and limits

Acceptable compliance method under nuclear quality regulations, with equivalent alternatives possible. It reports no AI-generated code, test or proof that NRC actually accepted. Independent proof checking is a potential implementation to assess, not a completed approval shown here.
