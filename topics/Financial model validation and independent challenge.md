---
type: topic
title: "Financial model validation and independent challenge"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Financial model validation and independent challenge

**Scope.** Bank model-risk governance: independent validation, technical challenge, production approval, exceptions, supervisory findings, resource counts and remediation. [[Financial trading controls, override and independent verification]] covers trading-system controls; [[Resident regulators and independence of embedded oversight]] covers embedded supervisors; [[Regulatory capability and supervisory technology]] covers regulator resources.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. The 2000 and 2011 guidance describes historical regimes; source notes flag a 2026 successor. Bank disclosures, consultancy benchmarking, supervisory observations and consent-order remedies have different evidential status.

## Overview

- **Historical guidance ties independence to influence and use restrictions.** The 2011 agencies expect authority to challenge and escalate, while distinguishing validation from audit and permitting qualified developer contributions [2011 guidance f1–f8](../sources/AI%20security%20and%20control/2026-10-19/Supervisory%20Guidance%20on%20Model%20Risk%20Management%20-%20SR%2011-7%20and%20OCC%202011-12.md).
- **Supervisors observed both consequential challenge and superficial validation.** CCAR reports document use restrictions/rejection alongside cursory reviews, staffing gaps and poorly reviewed overlays, without frequency denominators [2013 report f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Capital%20Planning%20at%20Large%20Bank%20Holding%20Companies%20-%20Federal%20Reserve%202013.md) [2015 instructions f1–f4](../sources/AI%20security%20and%20control/2026-10-19/CCAR%202015%20instructions%20-%20Common%20themes%20from%202014%20model%20validation.md).
- **Large resource counts do not establish independent-validator staffing or effectiveness.** JPMorgan's combined unit, Wells Fargo's model inventory and McKinsey's combined MRM/validation benchmark count different things [JPMorgan f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202014%20shareholder%20letter%20-%20Model%20risk%20and%20development%20staffing.md) [Wells Fargo f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Wells%20Fargo%20quantitative%20analytics%20-%20Separate%20validation%20and%20development%202022.md) [McKinsey f1–f2](../sources/AI%20security%20and%20control/2026-10-19/The%20evolution%20of%20model%20risk%20management%20-%20McKinsey%202017%20benchmarking.md).

## Facts

### Independence, authority and scope

- OCC's 2000 guidance already asks for feasible independence from construction and formal validation approval before production, with qualifications for smaller banks [OCC 2000 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Risk%20Modeling%20-%20Model%20Validation%20-%20OCC%202000-16.md).
- The 2011 framework covers vendor models, demands a degree of independence and escalation authority, and expects unresolved serious defects to block or tightly constrain use. Its annual sufficiency review is distinct from a universal annual full-validation requirement [2011 guidance f1–f8](../sources/AI%20security%20and%20control/2026-10-19/Supervisory%20Guidance%20on%20Model%20Risk%20Management%20-%20SR%2011-7%20and%20OCC%202011-12.md).
- OCC's October 2025 community-bank clarification rejects a universal annual-validation interpretation and promises risk-sensitive supervision; its up-to-$30-billion scope belongs to that edition [OCC 2025 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Model%20risk%20management%20-%20OCC%20clarification%20for%20community%20banks%202025.md).

### Observed review and enforcement

- The Fed's 2013 report describes incomplete review and nonindependent or technically inadequate validators among weaker CCAR practices; stronger practice used restrictions or challengers [Federal Reserve 2013 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Capital%20Planning%20at%20Large%20Bank%20Holding%20Companies%20-%20Federal%20Reserve%202013.md).
- The 2015 instructions report that some 2014 validation caused enhancements, use restrictions or rejection, while other reviews were cursory or omitted intended use and overlays. No bank-level frequency is supplied [Federal Reserve f1–f4](../sources/AI%20security%20and%20control/2026-10-19/CCAR%202015%20instructions%20-%20Common%20themes%20from%202014%20model%20validation.md).
- OCC's January 2013 JPMorgan order identifies inadequate model controls and requires a plan within 90 days, independent market/price-risk model review and documented exceptions for disapproved models [OCC remedial order f1–f5](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20CIO%20model%20risk%20controls%20-%20OCC%20consent%20order%20January%202013.md).
- The parallel Federal Reserve order identifies weak validation oversight and requires a 60-day risk-management plan with sufficient technical expertise and regular independent model-effectiveness assessments [Federal Reserve order f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20model%20validation%20oversight%20-%20Federal%20Reserve%20consent%20order%202013.md).
- OCC's September 18, 2013 order imposes $300 million for broader unsafe conduct including inadequate model controls; the next day's announcement is a separate date and the amount is not assigned to validation alone [OCC penalty f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20CIO%20model%20controls%20-%20OCC%20civil%20money%20penalty%20September%202013.md).
- OCC's 2012 Citibank order finds weak validation/optimization of automated transaction monitoring and requires statistically valid testing and independent validation. These are findings and prospective remedies, not closure evidence [Citibank order f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Citibank%202012%20OCC%20order%20-%20Transaction%20monitoring%20validation%20weaknesses.md).
- The December 2017 Citibank penalty is $70 million for overall failure to achieve timely compliance with the 2012 order; it does not identify a validation-only unresolved item [Citibank penalty f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Citibank%202017%20OCC%20penalty%20-%20Uncompleted%202012%20BSA%20remediation.md).
- A Q4 2023 anonymized OCC appeal upholds overdue sanctions-screening correction including model validation. It distinguishes vendor engagement from completing all corrective work and acknowledges a missing examination-report deadline [OCC appeal f1–f3](../sources/AI%20security%20and%20control/2026-10-19/OCC%20appeal%202023%20-%20Past-due%20sanctions%20model%20validation.md).

### Bank organization and resource claims

- Citi's 2025 annual report locates VaR validation in Independent Risk Management and describes parallel runs and board/CEO reporting. This is the bank's stated process [Citi annual report f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Citi%202025%20annual%20report%20-%20Model%20validation%20in%20independent%20risk%20management.md).
- JPMorgan's 2025 report describes MRGR as independent, including AI/ML methods, with pre-use approval, exceptions and possible trading limitations. It provides no exception frequency or quality outcomes [JPMorgan 2025 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202025%20annual%20report%20-%20Independent%20model%20governance%20and%20review.md).
- Dimon's 2014 reporting counts more than 300 employees in Model Risk and Development, over 500 reviews and monitoring of 1,000-plus complex models. None is a validator-only headcount [JPMorgan 2014 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202014%20shareholder%20letter%20-%20Model%20risk%20and%20development%20staffing.md).
- Wells Fargo's August 2022 careers overview separates validation from development and says Corporate Model Risk covers more than 1,400 models. This is a model inventory, not staff or annual throughput [Wells Fargo f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Wells%20Fargo%20quantitative%20analytics%20-%20Separate%20validation%20and%20development%202022.md).
- McKinsey's 2017 anonymous benchmark reports 19 US versus eight European FTE per €100 billion assets, combining MRM and validation; public sampling detail is weak [McKinsey f1–f2](../sources/AI%20security%20and%20control/2026-10-19/The%20evolution%20of%20model%20risk%20management%20-%20McKinsey%202017%20benchmarking.md).

## Views

- The 2011 agencies argue that competence, incentives and influence jointly support effective challenge and that validation cannot eliminate model risk [2011 guidance v1](../sources/AI%20security%20and%20control/2026-10-19/Supervisory%20Guidance%20on%20Model%20Risk%20Management%20-%20SR%2011-7%20and%20OCC%202011-12.md).
- The consent orders treat model controls as one part of broader governance failure; neither penalties nor loss totals isolate a causal validation effect [OCC v1](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20CIO%20model%20controls%20-%20OCC%20civil%20money%20penalty%20September%202013.md) [Federal Reserve v1](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20model%20validation%20oversight%20-%20Federal%20Reserve%20consent%20order%202013.md).

## Contradictions

Annual sufficiency review, full validation and model-specific review cycles are distinct. A risk-based clarification does not demonstrate removal of all model-risk duties [2011 guidance f5](../sources/AI%20security%20and%20control/2026-10-19/Supervisory%20Guidance%20on%20Model%20Risk%20Management%20-%20SR%2011-7%20and%20OCC%202011-12.md) [OCC clarification f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Model%20risk%20management%20-%20OCC%20clarification%20for%20community%20banks%202025.md).

## Key numbers

- More than 300 JPMorgan employees: combined Model Risk and Development, reported for 2014 [JPMorgan f1](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202014%20shareholder%20letter%20-%20Model%20risk%20and%20development%20staffing.md).
- More than 1,400 Wells Fargo models: August 2022 coverage inventory [Wells Fargo f2](../sources/AI%20security%20and%20control/2026-10-19/Wells%20Fargo%20quantitative%20analytics%20-%20Separate%20validation%20and%20development%202022.md).
- 19 versus eight FTE per €100 billion assets: 2017 consultancy benchmark combining MRM and validation [McKinsey f1](../sources/AI%20security%20and%20control/2026-10-19/The%20evolution%20of%20model%20risk%20management%20-%20McKinsey%202017%20benchmarking.md).

## Open questions

## Gaps

Current guidance should be read in its 2026 successor. Public evidence lacks model-level challenge outcomes, validator-only staffing, exception frequency, independent remediation tests and causal loss-reduction estimates.

## Sources

- [In the Matter of JPMorgan Chase Bank, N.A.: Consent Order](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20CIO%20model%20risk%20controls%20-%20OCC%20consent%20order%20January%202013.md) · tier 1 · report · 2013
- [Supervisory Guidance on Model Risk Management](../sources/AI%20security%20and%20control/2026-10-19/Supervisory%20Guidance%20on%20Model%20Risk%20Management%20-%20SR%2011-7%20and%20OCC%202011-12.md) · tier 1 · report · 2011

- [Capital Planning at Large Bank Holding Companies: Supervisory Expectations and Range of Current Practice](../sources/AI%20security%20and%20control/2026-10-19/Capital%20Planning%20at%20Large%20Bank%20Holding%20Companies%20-%20Federal%20Reserve%202013.md) · tier 2 · report · 2013
- [Comprehensive Capital Analysis and Review 2015: Summary Instructions and Guidance](../sources/AI%20security%20and%20control/2026-10-19/CCAR%202015%20instructions%20-%20Common%20themes%20from%202014%20model%20validation.md) · tier 2 · report · 2014
- [2025 Citi Annual Report](../sources/AI%20security%20and%20control/2026-10-19/Citi%202025%20annual%20report%20-%20Model%20validation%20in%20independent%20risk%20management.md) · tier 2 · report · 2026
- [In the Matter of Citibank, N.A.: Consent Order](../sources/AI%20security%20and%20control/2026-10-19/Citibank%202012%20OCC%20order%20-%20Transaction%20monitoring%20validation%20weaknesses.md) · tier 2 · report · 2012
- [In the Matter of Citibank, N.A.: Consent Order for a Civil Money Penalty](../sources/AI%20security%20and%20control/2026-10-19/Citibank%202017%20OCC%20penalty%20-%20Uncompleted%202012%20BSA%20remediation.md) · tier 3 · report · 2017
- [Letter to Shareholders, JPMorgan Chase & Co. 2014 Annual Report](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202014%20shareholder%20letter%20-%20Model%20risk%20and%20development%20staffing.md) · tier 2 · report · 2015
- [JPMorgan Chase & Co. 2025 Annual Report](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%202025%20annual%20report%20-%20Independent%20model%20governance%20and%20review.md) · tier 2 · report · 2026
- [In the Matter of JPMorgan Chase Bank, N.A.: Consent Order for a Civil Money Penalty](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20CIO%20model%20controls%20-%20OCC%20civil%20money%20penalty%20September%202013.md) · tier 2 · report · 2013
- [In the Matter of JPMorgan Chase & Co.: Consent Order](../sources/AI%20security%20and%20control/2026-10-19/JPMorgan%20model%20validation%20oversight%20-%20Federal%20Reserve%20consent%20order%202013.md) · tier 2 · report · 2013
- [Model Risk Management: Clarification for Community Banks](../sources/AI%20security%20and%20control/2026-10-19/Model%20risk%20management%20-%20OCC%20clarification%20for%20community%20banks%202025.md) · tier 2 · webpage · 2025
- [Appeal of Matters Requiring Attention and Violation of Law (Fourth Quarter 2023)](../sources/AI%20security%20and%20control/2026-10-19/OCC%20appeal%202023%20-%20Past-due%20sanctions%20model%20validation.md) · tier 2 · webpage · 2023
- [Risk Modeling: Model Validation](../sources/AI%20security%20and%20control/2026-10-19/Risk%20Modeling%20-%20Model%20Validation%20-%20OCC%202000-16.md) · tier 3 · report · 2000
- [The evolution of model risk management](../sources/AI%20security%20and%20control/2026-10-19/The%20evolution%20of%20model%20risk%20management%20-%20McKinsey%202017%20benchmarking.md) · tier 3 · article · 2017
- [Wells Fargo’s Quantitative Analytics Centers of Excellence](../sources/AI%20security%20and%20control/2026-10-19/Wells%20Fargo%20quantitative%20analytics%20-%20Separate%20validation%20and%20development%202022.md) · tier 2 · report