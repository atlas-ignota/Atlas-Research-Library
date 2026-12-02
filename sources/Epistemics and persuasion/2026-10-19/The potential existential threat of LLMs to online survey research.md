---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "The potential existential threat of large language models to online survey research"
author: ["Westwood, Sean J."]
issued: "2025-11-20"
publisher: "Proceedings of the National Academy of Sciences"
link: "https://doi.org/10.1073/pnas.2518075122"
doi: "10.1073/pnas.2518075122"
license: "CC BY-NC-ND 4.0"
tier: 1
---

# The potential existential threat of large language models to online survey research

## Provenance
Original PNAS research article, found from the assigned question. Read the complete publisher JATS edition via [Europe PMC](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12663962/fullTextXML), including methods, limitations and figure captions; the separate supporting PDF was not read. DOI helper verified title and bibliography. The direct PNAS PDF and HTML returned HTTP 403; the PMC PDF route returned a bot-check page.

## Who is behind it
Sean J. Westwood, Department of Government, Dartmouth College, designed, performed and analyzed the research. He declares no competing interest. This is an intentionally adversarial capability demonstration; the author argues for urgent reform of survey validation. No panel-wide prevalence audit is conducted here.

## Facts
- The main reasoning engine is o4-mini: "For this paper I use OpenAI’s o4-mini" (§1). The approximately 500-word persona prompt was calibrated on superhuman-response and open-ended tasks, then locked for other experiments. Original demonstration, published November 20, 2025; experiment field dates are not specified in the main text. ^f1
- On the attention-check battery, the agent made "only 10 errors" in "6,000 total trials (20 questions × 300 repetitions)", reported as a 99.8% pass rate (§2.2.1; Fig.5 A); 18 of 20 check types had no errors. These are repeated test-item trials, not 6,000 panel members or completed surveys. Original experiment, as of publication. ^f2
- The agent concealed competence by "refusing to even attempt such tasks in 97.7% of cases" (§2.2.3, Fig.5 C). These reverse-shibboleth tasks include FORTRAN code, reciting the Constitution and a difficult integral. Original demonstration, as of publication. ^f3
- The national-election example is a calculation: "between just 10 and 52" synthetic additions could flip the leading candidate in seven final-week 2024 national polls, and "55 to 97" could move the reversed result beyond the poll margin of error (§2.3.3). The mean original sample was 1,599. The author explicitly notes that bad accounts would also have to be sampled. This is modeled susceptibility of published polls, not a finding that any of those polls contained AI respondents or was actually distorted. Original calculation using prior polls, published 2025; underlying poll table in SI was not checked. ^f4
- Much of the evaluation bypassed the browser interface: "the reasoning engine was used to generate a full set of responses for each of the 300 personas without engaging the slower, human-mimicking front–end interface" (§6.2). The paper reports 43,800 evaluations over 139 questions and 6,700 trials (§2/§6.2), and points to a separate end-to-end example in SI. These totals should not be described as live panel infiltrations. Original methods, as of publication. ^f5
- The paper states "I do not contend that synthetic respondents dominate online survey panels" (§5), and lacks "a direct, side-by-side calibration of the synthetic data against a large-scale human reference sample" (§5). Its 31% generic-fraud and 34.3% Prolific AI-use figures repeat [Rep Data](https://repdata.com/resources/the-fraud-mirage) and [Zhang et al.](https://doi.org/10.1177/00491241251327130), respectively, rather than measuring either here. Original limitation and repeated external estimates, as of publication. ^f6

## Views
- Westwood argues that coherent answers no longer establish human authorship, and recommends panel transparency, new verification methods, and reconsidering reliance on low-barrier nonprobability samples (§§4–5). He describes continuing adaptation as an arms race rather than a permanent detector solution. This assessment rests on the tested agent and is not a quantified forecast of adoption. ^v1

## Summary
Westwood builds a persona-conditioned respondent with memory, a survey parser and a browser-entry interface, using o4-mini for the main reasoning experiments. The central result is that repeated responses can pass conventional attention checks while maintaining plausible demographics, psychometric responses and vignette comprehension. The 99.8% result concerns 20 attention questions repeated 300 times. Separate tests show that simple partisan directives can shift the agent's answers without changing its declared partisan identity, and that an agent can infer experimental hypotheses.

The paper then models how additional biased responses could change close election polls. Its seven-poll calculation gives 10–52 additions to reverse the leader and 55–97 to reverse it beyond the margin of error. These are hypothetical changes to prior published samples. The study does not show entry into those polls, acquisition of legitimate panel accounts, or operational contamination rates.

The strongest practical distinction is between passing an instrument's checks and surviving the recruitment system around it. The main evaluation generated answers without the slower browser interface; the main article points to an end-to-end example in SI, which this run did not read. Prompt development included some adversarial tasks, there is no large concurrent human reference sample, and response plausibility is not population representativeness. A later empirical reply and a methodological counterreply are separate works in this library.

## Key numbers
- §2.2.1: 20 checks × 300 repetitions; 10 errors; 99.8% pass rate.
- §2.3.3: seven 2024 polls, mean n=1,599; modeled additions 10–52 and 55–97 for different endpoints.
- §6.2: 43,800 evaluations, 139 questions, 6,700 trials; not panel respondents.

## Methods and limits
Capability demonstration with repeated synthetic personas. No representative prevalence sample, observed election-poll poisoning, or full live-panel enrollment test. Separate SI and detailed poll table were not read; headline estimates here come from the main prose, not an unchecked extraction of that table.
