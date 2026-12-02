---
type: source
kind: report
title: "Under the radar? Examining the evaluation of foundation models"
author: ["Jones, Elliot", "Hardalupas, Mahi", "Agnew, William", "Ada Lovelace Institute"]
issued: 2024-07-25
publisher: "Ada Lovelace Institute"
link: "https://www.adalovelaceinstitute.org/report/under-the-radar/"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance", "AI security and control"]
topics: ["Third-party evaluation and audit of frontier AI","Benchmark validity and construct quality"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Under the radar? Examining the evaluation of foundation models

**Provenance.** A long report by the Ada Lovelace Institute, published 25 July 2024 on the web, with a PDF version. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the web version: the executive summary, the policy and governance chapters ("How should regulators and policymakers think about using evaluations?", "Defence in depth", "Making evaluations a more effective part of the governance toolkit"), the methodology, and the partner and acknowledgements section. The importer checked every quote. The technical survey of evaluation methods, Appendix 1 on responsible scaling policies, Appendix 2 on current evaluations and the PDF were not read in full. The web version has no page numbers, so locations are section names.

**Who is behind it.**
- Authors: Elliot Jones, Mahi Hardalupas and William Agnew, "with substantive contributions from Andrew Strait".
- Publisher: the Ada Lovelace Institute; the site footer shows "© 2026 Nuffield Foundation".
- Funding: BRAID, funded by the Arts and Humanities Research Council (grant AH/X007146/1). Also "support via UK Research and Innovation (UKRI) by the Department for Culture, Media and Sport (DCMS) Science and Analysis R&D Programme". The report "was developed and produced according to UKRI’s initial hypotheses and output requests", though findings "do not represent DCMS views".
- Stance: public-interest and pro-accountability. The Institute had earlier argued for an FDA-style pre-market gate for foundation models ("Safe before sale"). Interviewees are anonymised.

## Facts

- Method: a scoping literature review "conducted between mid-December 2023 and the beginning of February 2024", plus "16 expert interviews" (Methodology). The interviewees were four people from foundation-model developers, four from independent evaluation organisations and eight from academia and civil society (Methodology). As of early 2024. ^f1
- Inconsistent interview dates: the Methodology says "We conducted 16 expert interviews between December 2023 and February 2024". The Executive summary says "Between January and April 2024, we spoke to 16 experts". ^f2
- Uses ranked "in descending order of our view of their current viability": an exploratory tool, an investigative tool, and a licensing or mandatory-testing regime (Executive summary; "How should regulators and policymakers think about using evaluations?"). This ranking is the authors' judgement. ^f3
- Company practice, as reported by interviewees: "current evaluations may not always lead to meaningful changes in company practice or release decisions" (Executive summary). ^f4
- Conflicts in contracted evaluation: "If evaluation firms rely on repeat business from the companies they are scrutinising, they could be incentivised to soften findings or selectively report results". The small field means evaluators "may have pre-existing relationships that conflict with independence" ("Common issues for regulators and policymakers"). ^f5
- Pre-registration idea: "One interviewee suggested requiring evaluators to publicly declare assessment plans beforehand, making it harder to hide negative findings" (same section). This is an untested proposal from one interviewee. ^f6
- Confidentiality at UK AISI in 2024: "It is already the case that details of UK AISI’s evaluation methodology are kept confidential to prevent the risk of manipulation if revealed" ("Evaluation gaming"). As of mid-2024. ^f7
- Defence in depth: "even when pre-deployment evaluations are comprehensive and transparent, they are insufficient by themselves". The report lists alongside them post-deployment monitoring and incident reporting, liability frameworks, and "Regulatory-enforced roll backs of problematic deployments" ("‘Defence in depth’ – a layered approach to risk governance"). ^f8

## Views

- **Ada Lovelace Institute: evaluations are necessary but not sufficient.** "evaluations alone are not sufficient for determining the safety of foundation models, the systems built from them and their applications" (Executive summary). They are still "a valuable part of the AI governance toolkit that are worth developing further" (Next steps). Confidence: "We are confident that many of the current challenges could be overcome with sufficient effort and rigour" (Executive summary). ^v1
- **The Institute: consequences need regulation.** Evaluations that do not change release decisions are a problem that "can only be addressed through regulation that creates an incentive for companies to take evaluations seriously". Regulators need powers including "the possibility of blocking the release of models or applications that appear unsafe" (Executive summary). ^v2
- **The Institute: thresholds are political.** "Setting thresholds for risk tolerance is ultimately a political question and can come down to perceptions of risks and benefits, as much as the actual risks and benefits" ("Evaluations as a licensing tool"). ^v3
- **The Institute: guard against gaming with confidential sets.** "policymakers and regulators could keep the details of some evaluation and related datasets confidential", though this needs in-house expertise and raises accountability concerns (Next steps; "Evaluation gaming"). ^v4
- **The Institute, repeating its own earlier work: who audits matters.** "first-party self-assessments and second-party contracted auditing have consistently proven to be lower quality than accredited third-party or government audits" ("Common issues for regulators and policymakers"; repeats the Institute's FDA-oversight work, not read). ^v5

## Summary

Written as the EU AI Act passed and the UK and US AI Safety Institutes began testing, the report asks how far foundation-model evaluations can carry the weight that policy was placing on them. From a literature review and 16 anonymised interviews, it finds the field immature in three ways. In theory, evaluations are weakly tied to real-world harms and general models are hard to cover. In implementation, they are costly, prompt-sensitive, and undone by fine-tuning. Socially, affected communities are absent, access is hard to get, results are hard to translate into action, and incentives are weak.

The report ranks regulatory uses from exploratory, to investigative, to a licensing gate. It warns that hard gates invite teaching to the test. It argues that evaluations only matter if they have consequences, which voluntary regimes do not ensure. It places evaluation inside a "defence in depth" stack with codes of practice, dataset and use-case evaluations, compliance audits, incident disclosure and post-market monitoring. Next steps include clearer regulator questions, confidential evaluation sets, public participation, funding for evaluation science, and a certified third-party ecosystem with real access.

This is the 2024 public-interest baseline that later work responds to. [[AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations]] cites it on conflicts and access. The confidential-set idea is what [[Double Blind Evals - Resolving the Dual Confidentiality Dilemma in AI Safety Auditing]] tries to make technical. Its specific descriptions of company practice date from early 2024 and rest on anonymous interviews.

## Key numbers

- 16 interviews: 4 from developers, 4 from independent evaluators, 8 from academia and civil society (Methodology).
- Literature review: mid-December 2023 to early February 2024 (Methodology).
- 3 regulatory uses, ranked (Executive summary).

## Methods and limits

- A qualitative scoping review plus 16 interviews. It is not a representative survey, and interviewees are anonymised, so claims about firms cannot be checked.
- Internal inconsistency on interview dates (f2).
- Its rankings and recommendations are the Institute's judgements, consistent with its prior advocacy for pre-market approval.
- Developed under UKRI/DCMS commissioning: "according to UKRI’s initial hypotheses and output requests".
- Early-2024 snapshot. AISI practice, company policies and EU implementation have since moved on.
