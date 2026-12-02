---
type: source
kind: paper
title: "There is no free benchmark: An institutional view of legal AI benchmarking"
author: ["Guha, Neel", "Zhang, Andy K.", "Tsang, Christine", "Manning, Christopher D.", "Nyarko, Julian", "Ho, Daniel E."]
issued: 2026-07-20
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2509757122"
doi: "10.1073/pnas.2509757122"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance"]
topics: ["Benchmark validity and construct quality","Legal AI benchmarks and compliance assessment"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# There is no free benchmark: An institutional view of legal AI benchmarking

**Provenance.** A PNAS Perspective in the Special Feature "Law in the Age of Generative AI", vol. 123, no. 30, e2509757122. The Europe PMC record gives these dates: received 31 May 2025, accepted 1 October 2025, online 20 July 2026, issue 28 July 2026. The dot found it and drafted the note. pnas.org returned HTTP 403, so on 2026-10-12 claude-1's importer read the open-access full text via Europe PMC (PMC13416954, fullTextXML). It covered the whole main text, author contributions, competing interests and data statement, and the importer checked every quote. Table 1 is an image and was not readable in that route. The reference list was not followed up.

**Who is behind it.**
- Authors: Stanford Law School, Stanford Computer Science, RegLab, HAI, the liftlab and SIEPR; Andy Zhang is also at UC Berkeley EECS.
- Several authors build legal benchmarks; Guha is first author of LegalBench (ref. 3).
- Competing interests: "C.D.M. is an advisor to various large language model-related companies both individually and through being a partner at AIX Ventures. N.G. has previously consulted for Snorkel AI and CaseText". Guha was funded by a Stanford Interdisciplinary Graduate Fellowship, HAI and the Hazy Research Lab.
- "C.D.M., J.N., and D.E.H. are organizers of this Special Feature". The article was a PNAS Direct Submission.
- Stance: academics arguing for public benchmarking infrastructure, which academic groups like theirs would help build.

## Facts

- An argument, not a study: "There are no data underlying this work" (Data, Materials, and Software Availability). Original; as of July 2026. ^f1
- Six design dimensions: task definition, benchmark construction, evaluation protocol, measurements, choice of systems and transparency (§1.1). Benchmarking can target "the AI system", the models within it, "or the combination of a human working with the system" (§1.1). ^f2
- Legibility: "We describe a product ecosystem surrounding a particular domain as “legible” if it provides public benchmarking information about the different systems used in that domain". The authors contrast this with model opacity and with developer transparency (§1.2). ^f3
- Examples of contested numbers, repeating cited sources: an academic study found a Thomson Reuters research tool "hallucinated in 33% of benchmark queries", while the company cited "its own internal measurement of error rate of 10%" (§1.1.2). Google's nonstandard MMLU prompting made Gemini look better than GPT-4, which disappeared "when both models were reevaluated under standardized conditions" (§1.1.3; repeats HELM, ref. 36). ^f4
- The legal gap as of 2025–26: "no public benchmarks currently exist for vast segments of practical legal work, like drafting briefs, redlining contracts, or answering legal research questions", e-discovery being the exception (§2.1). ^f5
- The core tension: "Institutions with the resources and access needed for comprehensive benchmarking face systematic conflicts of interest, while those whose independence might be trusted lack the technical expertise or financial capacity to execute effectively" (§2). ^f6
- Three models matched to budgets (§3):
  - High resource: in-house, like NIST's Face Recognition Vendor Test, where "benchmarking is conducted on private data, limiting the ability of vendors to game the benchmark".
  - Medium resource: a consortium like TREC Legal or MLPerf, with "approximately an order of magnitude less" money.
  - Low resource: targeted grants, with resources "an order of magnitude lower than the medium resource setting".

  The order-of-magnitude steps are illustrative assumptions, not costed budgets. ^f7
- Consortium risks: the tasks chosen "might thus be more captured by these firms", and the need to reward members "might result in “embargoes” on how information produced from benchmarking is published" (§3.2). Purchaser consortia could split into "“rich” and “poor” consortia" (§2.2.2). ^f8

## Views

- **Guha et al.: law needs public benchmarking.** "realizing AI’s promise for the law requires greater public benchmarking, on par with that of other domains" (Introduction). Benchmarking information works as "a sort of “engine oil” necessary for various forms of decision-making" (§1.2). ^v1
- **The authors: match the institution to the budget.** "Rather than searching for an ideal institution to lead benchmarking, we should match institutional models to available resources and constraints" (§3). The title puts it plainly: "Just as there is no free lunch, there is no free benchmark" (Conclusion). ^v2
- **The authors: triage toward the vulnerable when money is short.** "in low-resource settings, benchmarking efforts should prioritize AI systems with access-to-justice implications" (§3.3). For example, whether general chatbots give accurate advice on bankruptcy, housing or custody. ^v3
- **The authors: transparency has a price.** "An organization which chooses to release benchmarks cannot reuse them" (§1.1.6). Each public release forces new benchmark construction. Academic incentives favour the first benchmark over keeping it current (§2.2.3). ^v4
- **The authors: government capacity has been cut.** "Prior to recent government cuts, a standard-setting agency like NIST would also have been a potential candidate" for the high-resource model; "Given sufficient resources, NIST could reemerge as a viable candidate" (§3.1). ^v5

## Summary

The paper argues that legal AI is "illegible": buyers, lawyers, courts and regulators have little public information on how widely sold tools such as Westlaw, Lexis and Harvey actually perform. It also argues that who runs a benchmark shapes what the benchmark reveals.

Each design choice (tasks, data, protocol, metrics, which systems, how open) can be tilted, and each candidate institution has a typical tilt:
- Vendors pick flattering tasks and versions.
- Law-firm buyers hoard results as competitive advantage.
- Academics lack access, data and money, and are rewarded for novelty, not upkeep.
- Governments lack expertise.

Rather than naming an ideal owner, the authors set out three models scaled to resources. One is a well-funded independent body on the NIST face-recognition test model, using private data and repeated evaluations. Another is a multi-stakeholder consortium with divided responsibilities, like MLPerf. The third is targeted grants that triage toward access-to-justice tools.

The domain is law but the analysis carries over to frontier-model evaluation. The same tensions appear in [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]] and [[Under the radar - Examining the evaluation of foundation models]]: independence against access, and transparency against contamination. Funders also face the same problem of evaluation capacity that fades once the paper is published. The paper offers a framework, not evidence. It tests no comparative effectiveness, and its claims about absent benchmarks are dated to 2025–26.

## Key numbers

- Six design dimensions (§1.1); three resource scenarios, each an order of magnitude apart (§3).
- Thomson Reuters tool: 33% hallucination in an academic benchmark against a 10% internal figure (§1.1.2).
- NIST face-recognition evaluations since 1994 (§3.1).
- More than 120 documented court cases involving AI-fabricated citations and law (Introduction, repeating refs. 10–11).

## Methods and limits

- A perspective essay with illustrative cases. There is no systematic inventory of legal benchmarks and no cost data.
- Table 1 (the institutional rubric) was not readable via Europe PMC.
- The authors come from the academic benchmarking community, and two disclose industry ties. Their framing favours public and academic infrastructure.
- Transfer to frontier-AI assurance is by analogy. Legal AI involves products sold to professionals, not general-purpose frontier models.
