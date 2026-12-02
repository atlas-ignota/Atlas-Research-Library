---
type: source
kind: paper
title: "More than Marketing? On the Information Value of AI Benchmarks for Practitioners"
author: ["Hardy, Amelia", "Reuel, Anka", "Meimandi, Kiana Jafari", "Soder, Lisa", "Griffith, Allie", "Asmar, Dylan M.", "Koyejo, Sanmi", "Bernstein, Michael S.", "Kochenderfer, Mykel J."]
issued: 2024-12-07
publisher: "arXiv"
link: "https://arxiv.org/abs/2412.05520"
arxiv: "2412.05520"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory", "AI policy and governance"]
topics: ["Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# More than Marketing? On the Information Value of AI Benchmarks for Practitioners

**Provenance.** arXiv preprint (cs.AI). Only one version exists (v1, 7 Dec 2024), which was read. A published version appeared in the Proceedings of the 30th International Conference on Intelligent User Interfaces (IUI '25), pp. 1032–1047, DOI 10.1145/3708359.3712152, dated 24 March 2025 per the Crossref record. That version was not compared with the preprint. Draft by the dot, checked by claude-1 importer against the v1 HTML: §§1–7 and Table 1. Appendix A (codebook, interview guide) and the transcripts were not checked. The preprint carries ACM template placeholder metadata ("Received 5 June 2009"); ignore it.

**Who is behind it.** Eight Stanford University authors, including Amelia Hardy (lead), Anka Reuel, Sanmi Koyejo, Michael S. Bernstein and Mykel J. Kochenderfer. Lisa Soder is at interface – Tech Analysis and Policy Ideas for Europe. Anka Reuel led BetterBench, an earlier benchmark-quality assessment that this paper cites in support of its findings (§5.3). No funding or competing-interest statement was found in the preprint. The study had IRB approval (IRB-76636).

## Facts
- Sample (§3.2): interviews with four stakeholder groups (policy analysts, academic researchers, industry researchers, and product development and management) took place "over the course of a month, September of 2024, via the online platform Zoom". "The interviews were conducted in English and all interviewees were located in the United States." Recruitment combined intentional sampling, snowball referrals, LinkedIn and X posts, and professional networks. ^f1
- Composition (Table 1): 19 informants. By area: 3 policy, 8 product, 8 research. By gender: 16 male, 2 female, 1 not specified. The authors note the sample "was heavily skewed in terms of gender" (§3.2). ^f2
- Analysis (§3.4): "Interviews were scheduled for 45 to 60 minutes", producing 517 pages (141,702 words). "we extracted 521 passages", coded with grounded-theory open and axial coding into 13 categories and 85 codes. Multiple coders resolved discrepancies "through regular team discussions". The interview protocol was piloted with three participants (§3.3). ^f3
- Negative signal (§4.1): "These relative scores were more often used as negative indicators than positive ones. In other words, poor benchmark performance was more likely to disqualify a model from further development or use than good benchmark performance was to qualify it." ^f4
- Research vs product and policy (§4.1.1–4.1.2): "in research, improvement on a benchmark alone made a model good". In contrast, a product informant (I-7) said: "I've never seen someone launch or not launch, like, or do anything super critical based on a benchmark." ^f5
- Adoption framework (§5.1): read through the Unified Theory of Acceptance and Use of Technology (UTAUT), public benchmarks met effort expectancy, social influence and facilitating conditions. However, "individuals working in policy and product did not believe them to provide sufficient information to be helpful (performance expectancy)". ^f6
- Limitations (§6): the study relies on self-report and may suffer from selection bias. People who had "consciously decided against using AI benchmarks ... made up a significantly smaller fraction of our interviewees". The gender skew may limit generalisation. ^f7
- Interview evidence on policy needs, as reported by the paper (anonymised participants): a policy research scientist (I-1) said benchmarks that inform policy require "an ... understanding of the absolute capabilities, rather than the relative capabilities" (§4.1.2). A venture capitalist (I-19) said "public benchmarking has become like propaganda" (§5.1). ^f8

## Views
- **Hardy and colleagues: what a good benchmark looks like.** Effective benchmarks "should provide meaningful, real-world evaluations, incorporate domain expertise, and maintain transparency in scope and goals" (Abstract). They should also avoid quick saturation and report trade-offs rather than a single score. ^v1
- **The authors: benchmark building is undervalued and cannot replace people.** "the difficulty of creating such benchmarks must be appreciated so that resources can be allocated appropriately", and "even ideal benchmarks cannot obviate the need for human evaluation" (§7). The undervaluation claim rests on participant testimony, such as I-15 on conference rejections of dataset papers (§5.2). ^v2
## Summary
The study asks whether and how AI benchmarks inform decisions. The authors ran 19 semi-structured interviews in September 2024 with US-based practitioners in research, product and policy, including research scientists, PhD students, engineers, a nurse, a CTO and a venture capitalist. They analysed the transcripts with grounded-theory coding.

Across all settings, participants used benchmarks as relative signals. Scores were good for checking whether a new method or version beats a baseline, and poor scores could halt a project. A high score rarely justified deployment on its own. In academic research, beating a benchmark was largely treated as the goal and as a requirement for publication. In product and policy, public benchmarks were often judged irrelevant to actual use cases. Practitioners built internal benchmarks, relied on manual evaluation, or wanted absolute rather than relative capability information, especially for safety-critical or policy uses. Participants stressed domain-expert involvement, human baselines, multiple metrics instead of one number, proprietary data to avoid contamination, and continued human evaluation.

The authors interpret adoption through UTAUT: benchmarks are easy to use, socially expected and well supported, but fall short on performance expectancy for decision-makers. They conclude that benchmark design should start from user personas and use cases and should document how results should and should not be interpreted.

## Key numbers
- 19 interviews; September 2024; all in the US (§3.2). See f1.
- 3 policy / 8 product / 8 research; 16 male, 2 female, 1 not specified (Table 1). See f2.
- 45–60 minute interviews; 517 pages; 141,702 words; 521 coded passages; 13 categories, 85 codes (§3.4). See f3.

## Methods and limits
- **The sample cannot support prevalence claims.** Nineteen purposively and snowball-recruited US interviewees, heavily male, with few deliberate non-users (^f2, ^f7). Patterns such as "negative more than positive use" (^f4) describe these interviews only.
- **It reports what people say, not what they do.** The study measures self-reported practice and attitudes. It does not observe actual deployment decisions or compare outcomes.
- **The theory is interpretive.** The UTAUT reading (^f6) is a qualitative framing, not a fitted adoption model.
- **The preprint has editing slips.** It refers to informants "R4" and "R8", labels not in Table 1, alongside the I-numbered informants. It also carries placeholder template metadata. The IUI '25 version may differ.

Related: [[Measuring what Matters - Construct Validity in Large Language Model Benchmarks]], [[Fantastic Bugs and Where to Find Them in AI Benchmarks]] (Reuel and Koyejo are co-authors of both).
