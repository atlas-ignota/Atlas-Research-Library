---
type: source
kind: paper
title: "Artificial Intelligence in the Firm: Bottlenecks in Software Production"
author: ["Chen, Fiona", "Stratton, James"]
issued: 2026-08-04
publisher: "Harvard University (job market paper, hosted on the first author's website)"
link: "https://fion.ac/jellyfish.pdf"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI and R&D productivity","AI coding tools and software delivery"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Artificial Intelligence in the Firm: Bottlenecks in Software Production

**Provenance.**
- A job market paper by two Harvard PhD candidates. It has not been peer reviewed.
- The title page says "Current version: August 4, 2026" and "First version: January 7, 2026". The PDF sits on fion.ac, Fiona Chen's personal site, which lists it as Chen's job market paper "with James Stratton, August 2026". There is no DOI or arXiv ID, so the bibliographic fields come from the PDF.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read:
  - the title page, including the acknowledgements and funding;
  - §§1–6 (introduction, data, effects on productivity, output and employment, bottlenecks, model, conclusion);
  - the notes to Figures 11 and 12.
- The importer skimmed the model's propositions but did not check the proofs. The appendices (interview transcripts, robustness checks, classification details) were not read in full.
- The author's site also links press coverage (the Wall Street Journal and the Economist), an OECD Employment Outlook citation and two Jellyfish blog posts about the work. None of these was read.

**Who is behind it.**
- **Authors.** Fiona Chen (PhD candidate in Business Economics at Harvard; per Chen's site, previously a visiting student at the Stanford Digital Economy Lab) and James Stratton (Harvard). They thank Erik Brynjolfsson, Raj Chetty, Larry Katz, Mandy Pallais and Jesse Shapiro for guidance.
- **Data provider is a vendor.** The data come from "a novel proprietary dataset from Jellyfish (JF), a software firm whose main product is an analytics platform for companies to understand the activity of their engineering teams" (§1). Four Jellyfish staff, including Andrew Lau, are thanked "for their partnership and their expertise on AI and software engineering". Jellyfish sells measurement of engineering activity, including the impact of AI tools, so its commercial interests touch the paper's subject.
- **Partner review.** "The manuscript was reviewed by the data partner solely to verify that it does not disclose proprietary information, as required by the research agreement; it was not reviewed for its scientific content." Also: "The conclusions of this study are those of the authors and do not represent the views of Jellyfish."
- **Funding.** "This research was supported by funding from the Stripe Economics of AI Fellowship; Harvard Kennedy School’s James M. and Cathleen D. Stone Program in Wealth Distribution, Inequality, and Social Policy; and the Schmidt Sciences AI at Work Program."
- No competing-interest statement appears.

## Facts

- **Data.** "approximately 300 million work events of 700,000 workers across 700 firms, from January 2021 to March 2026" (§1). §2.1 gives "725,938 workers across 718 firms", drawn from "JF clients who have consented to their data being used for research". This is original data. ^f1
- **Design.** The authors use "a staggered difference-in-differences design, exploiting variation in the timing of firms’ adoption of AI coding assistants and agents" (§1). Identification "relies on the assumption that, absent treatment, early- and late- or non-adopting firms would have followed parallel trajectories in outcomes" (§3.1). Larger firms adopted earlier (Table 4), so the models control for firm size. The agent estimate is "the added effect of agent adoption, relative to AI assistant adoption" (§3.1). ^f2
- **Coding activity rises with agents.** Lines of code rise by "1,494 lines per worker-month (s.e. = 583), or 30% of the baseline mean of 5,017". Pull requests rise by "1.22 pull requests per worker-month (s.e. = 0.29), or 23% of the baseline mean of 5.34". Commits rise 20% (§3.2). For assistants the gains are "12% for lines of code, 9% for commits, and 5% for pull requests — with only the effect on commits being statistically significant" (§1). These are activity measures, not output. ^f3
- **Shipped output does not rise detectably.** For Jira issues resolved per worker-month, "In neither case do we find a statistically significant effect", and "The 95% confidence intervals allow us to rule out effects larger than 12% of the baseline mean for agents and 11% for assistants" (§3.3). The agent point estimate is +0.12 issues (s.e. 0.17) on a baseline of 3.67. Epics "similarly show no significant effect", and predicted issue size shows "no evidence of a compositional shift" (§3.3). The intervals exclude large gains but not small positive ones. ^f4
- **Employment.** "For AI agents, we estimate a precise zero effect on overall employment, ruling out a decline greater than 2.9%; and a noisier zero effect on engineering employment, ruling out a decline greater than 13.8%" (§1). The authors call this "a reasonably short-run estimate" (§3.4). ^f5
- **Code review slows after agent adoption.** Time from pull-request submission to merge rises 3.45 days (s.e. 1.60), "a 49% increase relative to the baseline mean of 7.03 days". The share of pull requests with changes requested "increases by 0.12 (s.e. = 0.01) relative to a baseline mean of 0.13, nearly doubling the rate"; Figure 12A gives the pooled estimate as 11.84 percentage points (s.e. 1.01) on a 13.00% baseline. Review comments per pull request rise by "a 35% increase relative to the baseline mean of 1.66". Pull-request size does not change significantly (§4.1; Appendix Figure 5 as reported there). ^f6
- **Labour moves to review.** With agents, the share of workers doing code review rises by "a 14% increase relative to baseline", and the share writing code does not change (§4.2). ^f7
- **AI review tools do not remove humans from review.** "as of March 2026, nearly 80% of firms had used AI tools in the code review process", but "only 23.3% of all review comments are generated by AI, and only 10.8% of pull requests receive at least one AI-generated comment" (§4.3). ^f8
- **Coding is a minority of engineers' time.** Imputed from the Jellyfish data, engineers spend "only 42% of their time writing code". In a survey of 100 Prolific engineers the figure is 30% (§4.1). ^f9

## Views

- **Chen and Stratton: coding gains do not pass through to output.** "while AI tools substantially raise coding productivity, these gains do not translate into proportional changes in software output or employment" (§1). In their reading, "code review becomes the bottleneck" (§6). Their reasoning combines the review metrics above with a two-stage model: AI raises coding productivity and also changes the bug rate of draft code, which increases the review needed. ^v1
- **The authors: AI review tools are not yet the fix.** "This bottleneck is not simply alleviated through adoption of AI code review tools — even after adoption, humans are still involved in the code review process" (§6). ^v2
- **The authors: advice for managers.** "measuring the returns to AI requires evaluating the entire production process", because "Many managers rely on intermediate productivity metrics, such as lines of code or commits; however, these may not accurately capture the true gains from AI adoption" (§6). "Realizing the benefits of AI adoption requires complementary investments in downstream review capacity, rather than simply increasing code output" (§5.3). ^v3
- **The authors on bias and scope.** They expect any remaining confounders to "produce upward bias", which would lead them to overstate effects (§3.1). On employment, "It is plausible that this null partial equilibrium effect masks a negative general equilibrium effect" (§3.4). ^v4

## Summary

The paper uses Jellyfish engineering-analytics data from 718 client firms that opted into research. It estimates what happened when firms adopted AI coding assistants (GitHub Copilot or Cursor, from 2023) and then AI coding agents (Cursor Agent, Claude Code, Devin and others, from late 2024). Adoption is dated from API seat data and from bot accounts and commit signatures in GitHub. Effects are estimated by comparing earlier and later adopters month by month.

Agents add roughly 20–30% to code activity on top of assistant adoption. Measured output barely moves. Resolved Jira issues and epics show small, insignificant gains, and the confidence interval for agents rules out an output rise above 12%. Overall employment is flat, ruling out a fall of more than 2.9%.

The authors trace the gap to code review. After agent adoption, reviews take about 49% longer, change requests nearly double and reviewers leave 35% more comments. Firms respond by drawing more workers into review. Most firms have tried AI review tools, but AI writes under a quarter of review comments.

A simple model formalises this. Production has a writing stage and a verification stage, and AI raises both the volume and the bug rate of draft code. The model implies that labour shifts toward review, and that relief requires either more review capacity or better code from the AI itself.

This is the largest firm-level, real-world evidence in the library on coding agents. Its message is that more code is not more shipped software, at least as of early 2026. It complements METR's controlled and survey work ([[We are Changing our Developer Productivity Experiment Design]]; [[Measuring the Self-Reported Impact of Early-2026 AI on Technical Worker Productivity]]). It also shows why "AI writes X% of code" claims say little about acceleration.

## Key numbers

- Sample: 718 firms and 725,938 workers, January 2021 to March 2026 (§2.1). It contains 68,281,845 Jira issues, 200,945,700 commits and 49,050,030 pull requests (§2.1).
- Firm-level agent adoption rose from near zero in October 2024 to over 95% of firms by January 2026 (§2.4, Figure 5).
- By month 12 after adoption, about 20% of engineers at the median firm used agents (§2.4).
- Agent effects per worker-month (§3.2): lines of code +1,494 on a baseline of 5,017 (+30%); commits +4.57 on 22.58 (+20%); pull requests +1.22 on 5.34 (+23%).
- Assistant effects (§1, §3.2): lines of code +12% (not significant); commits +9% (significant); pull requests +5% (not significant).
- Agents and resolved issues: +0.12 (s.e. 0.17) on a baseline of 3.67; the 95% interval excludes effects above 12% (§3.3).
- Employment, agents: an overall decline above 2.9% is ruled out; an engineering decline above 13.8% is ruled out (§1).
- Review time: +3.45 days (s.e. 1.60) on 7.03 days (+49%) (§4.1, Figure 11).
- Pull requests with changes requested: +11.84 percentage points (s.e. 1.01) on 13.00% (Figure 12A).
- Comments per pull request: +0.58 (s.e. 0.11) on 1.66 (+35%) (§4.1).
- Share of workers reviewing code: +0.04 on 0.29 (+14%) (§4.2).
- AI in review: nearly 80% of firms; 23.3% of comments; 10.8% of pull requests (§4.3).
- Share of time spent coding: 42% (imputed) or 30% (survey of 100 engineers) (§4.1).

## Methods and limits

- **Observational design.** Adoption timing is not random. Larger firms adopted earlier, and the parallel-trends assumption is checked only with pre-period coefficients. The assistant employment estimate shows "some upward drift" in pre-trends, which the authors acknowledge (§3.4).
- **Selected sample.** The firms are Jellyfish clients that opted in and have data across the whole window. They are firms that pay to measure engineering activity, and they average about 1,650 employees. The results may not generalise to small firms or to firms that do not use such tools.
- **Diluted treatment.** "Adoption" is a firm-level event, but only about 20% of engineers at the median firm used agents a year later. Per-user effects could be larger than the firm averages.
- **Incomplete adoption measurement.** Individual licences and tools not connected to Jellyfish are missed (§2.4).
- **Thin output measure.** Output is counted as Jira issues and epics resolved. Issue size is predicted from GPT-4o labels on a 0.5% sample, scaled up with a text-embedding model. Product quality, revenue and customer value are not measured.
- **Agent effects are incremental** to assistant adoption, with at most about 16 months of post-adoption data (agents from November 2024, data to March 2026). Effects may change as models improve.
- **Small inconsistencies.** The introduction rounds to 700 firms and 700,000 workers, while §2.1 gives 718 firms and 725,938 workers. The introduction's "30-40%" coding time compares with 42% (imputed) and 30% (survey) in §4.1.
- **Status of the paper.** It is a job market paper revised at least once (January to August 2026), so the numbers may change. The data partner reviewed the paper for proprietary information before release.
