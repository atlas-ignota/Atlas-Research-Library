---
type: source
kind: report
title: "Counting the cost: Cyber exposure decoded"
author: ["Maynard, Trevor", "Ng, George", "Lloyd's", "Cyence"]
issued: 2017
publisher: "Lloyd's"
link: "https://assets.lloyds.com/assets/pdf-emerging-risk-report-2017-counting-the-cost/1/pdf-emerging-risk-report-2017-counting-the-cost.pdf"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Catastrophic cyber insurance exclusions and public backstops"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Counting the cost: Cyber exposure decoded

**Provenance.** Read the original report's authorship/disclaimer, executive summary, methods context and cloud-scenario pp. 28–31. Table 4 (p. 29) and Table 6 (p. 31) were checked visually against rendered PDF pages, including column headers. Found through Lloyd's systemic-risk catalogue. Full-text unavailable: plain "All rights reserved" and no reuse licence; p. 2 states "© Lloyd’s 2017 All rights reserved".

**Who is behind it.** Lloyd's insurance marketplace and Cyence, a commercial cyber-risk modelling company. Trevor Maynard is an actuary and Lloyd's innovation lead; George Ng is Cyence co-founder/CTO with economics and cybersecurity research experience (p. 2). Insurer workshops and expert review inform assumptions. Both organizations have interests in cyber-risk modelling and insurance-market growth.

## Facts
- The cloud-outage model concerns companies "in the US, Canada, the United Kingdom and Europe" (p. 29, Primary effects). As of the 2017 scenario; not an unrestricted worldwide loss census, despite broader global language in the report. ^f1
- The All industries row gives ground-up cloud losses "$4.60bn" / "$53.05bn" for Large/Extreme columns (Table 4, p. 29). Their 95% intervals are $1.60–10.85bn / $15.62–121.41bn. As of 2017; original simulated contingent-BI income/extra-expense losses, not GDP or insurer payouts. Table alignment visually verified. ^f2
- The insured-loss columns give "$620m" / "$8.14bn" (Table 6, p. 31), with 95% intervals $259m–1.34bn / $2.13–18.42bn. As of 2017; original modelled insured contingent-BI income losses under assumed penetration, terms and sublimits. Visually verified, not realised claims. ^f3
- Table 4's duration row is "12-18 hours" / "2.5-3 days" (p. 29), whereas Box 4 describes individual-client outage from 55 hours to 5 days 19 hours (p. 28). As of scenario; these are different stated duration descriptions, not one cleanly reconciled endpoint. ^f4
- Headline figures are "mean values of simulated loss year severities" and omit property damage, bodily injury and indirect customer/reputation loss (p. 7, footnote b). As of report; original modelling scope, not all social costs. ^f5

## Views
- Lloyd's/Cyence recommend treating cyber aggregation analogously to other catastrophe classes and improving data/capital modelling (p. 7, Conclusion). Their comparison to hurricane-scale losses is an interpretation of constructed scenarios, not evidence of comparable event frequency. ^v1

## Summary
The report constructs two cyber accumulation mechanisms: cloud-service disruption from malicious hypervisor changes, and a mass software vulnerability. The cloud narrative assumes malicious code reaches multiple provider versions, causes repeated crashes and requires diagnosis, patching and staged restoration. Its economic calculation uses Cyence's stochastic exposure model and assumptions about business dependencies. All-industry large/extreme cloud losses are $4.60bn/$53.05bn; insured contingent-BI estimates are much smaller at $620m/$8.14bn.

Those differences depend on modelled market penetration, policy limits and retentions, and variable supplier-interruption sublimits. The report explicitly notes that this area of cover is not standardized. These are direct interruption/expense measures, not the five-year GDP metrics used in some other Lloyd's scenarios. The report excludes significant possible physical, bodily, reputational and customer losses.

A key limitation is that the duration row in the quantified table differs from the longer client-level restoration narrative. Preserve both descriptions rather than assigning the $53.05bn outcome to an invented common outage time. The uncertainty bands are wide and reflect incomplete exposure information.

## Key numbers
- Large/Extreme cloud ground-up losses $4.60bn/$53.05bn; insured losses $620m/$8.14bn, Tables 4/6. f2–f3.
- Table durations 12–18h / 2.5–3d; narrative client outages 55h–5d19h. f4.

## Methods and limits
Stochastic modelling, exposure data, expert consultation and assumed insurance terms; no observed disaster. Only the relevant cloud scenario and report framing were read in detail; the mass-vulnerability scenario was not separately audited. Local table renders are in the lane's downloads working directory named in the log.
