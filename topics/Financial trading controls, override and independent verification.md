---
type: topic
title: "Financial trading controls, override and independent verification"
areas: ["AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Financial trading controls, override and independent verification

**Scope.** Trading controls, independent records, segregation, escalation, cancellation and restart decisions in regulated finance. Automated execution, fraudulent concealment and required remedies supply different evidence. Neighbours: [[Mandatory adversary testing in financial supervision]], [[Consolidated audit trails and financial incident reconstruction]] and [[Protected stop-work authority under production pressure]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **The official Barings inquiry found Leeson retained both front- and back-office control despite a 1994 audit recommending separation; promised immediate changes were never implemented, while London recipients assumed others owned delivery.** [Report of the Board of Banking Supervision Inquiry into the Circumstances of the Collapse of Barings f3](../sources/AI%20security%20and%20control/2026-10-17/Barings%20collapse%20-%20Board%20of%20Banking%20Supervision%20inquiry%20(1995).md)

- **The SEC found Goldman’s 2013 message-rate breaker repeatedly tripped and was manually lifted, initially without required technology-team authorization; these timestamps measure override decisions, not blocking latency.** [In the Matter of Goldman, Sachs & Co. — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order f2](../sources/AI%20security%20and%20control/2026-10-17/Goldman%20Sachs%20-%20SEC%20order%20on%20overridden%20message-rate%20stops.md)

- **FIN-FSA found some algorithmic-trading respondents lacked their own price controls and relied on venue or direct-market-access controls whose adequacy remained unclear; the supervisory sample was small.** [Thematic assessment on pre-trade controls implemented by investment service providers engaging in algorithmic trading f2](../sources/AI%20security%20and%20control/2026-10-17/FIN-FSA%202024%20-%20Pre-trade%20control%20thematic%20assessment.md)

- **Nominal controls and calibration.** The SEC found Merrill Lynch's hard blocks existed but had thresholds so high that they failed to prevent erroneous orders during July 2011-December 2014. This enforcement finding distinguishes nominal control presence from reasonable calibration, rather than showing all hard blocks are ineffective. [SEC 2016 f1](../sources/AI%20security%20and%20control/2026-10-17/Merrill%20Lynch%20-%20SEC%20order%20on%20ineffective%20erroneous-order%20controls.md).

## Facts

### Kill access and supervisory test coverage

- AFM's 2020-project report says self-assessments indicated most proprietary traders gave compliance direct kill access or contact with staff who had it; this is supervisory reporting, not a timed stop test. [Algorithmic trading – governance and controls: Project report f2](../sources/AI%20security%20and%20control/2026-10-17/AFM%202021%20-%20Algorithmic%20trading%20governance%20and%20controls%20review.md)

### Limit governance and effectiveness boundaries

- AFM's July 2025 review of four Netherlands-licensed proprietary traders explicitly excluded effectiveness from its pre-trade-control assessment; generally compliant implementation does not establish live protective effectiveness. [Implementatie pre-trade controls verschilt en is niet eenduidig ingeregeld f2](../sources/AI%20security%20and%20control/2026-10-17/AFM%202025%20-%20Pre-trade%20control%20implementation%20and%20scope%20of%20CSA.md)

- The Senate investigation found that JPMorgan's response to risk breaches often involved raising limits. A replacement model adopted in late January 2012 halved measured portfolio VaR without a corresponding limit reduction; investigators subsequently identified implementation errors in that model. [Senate PSI 2013 f2](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Chase%20Whale%20Trades%20-%20Senate%20PSI%20investigation%20(2013).md).
- France's Commission bancaire found missing gross and intraday position limits at Société Générale, repeated breaches and limits treated as warnings rather than binding ceilings. Its 2008 decision distinguishes nominal monitoring indicators from enforced constraints; it does not establish that all unauthorized exposure was approved [Commission bancaire 2008 f2](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20-%20Commission%20bancaire%20sanction%20(2008).md).

### Post-fraud governance and announced remedies

- AIB's March 14, 2002 response announces treasury centralization and cessation of proprietary treasury activity in Allfirst and Poland, plus new audit reporting; announced governance decisions do not verify later implementation or effectiveness. [AIB and Allfirst implement actions to address issues raised by fraudulent trading activities f2](../sources/AI%20security%20and%20control/2026-10-17/AIB%20and%20Allfirst%20-%20board%20response%20to%20Ludwig%20report%20(2002).md)

- Société Générale's Special Committee reports nearly 200 people in its remediation programme and planned investment exceeding EUR100 million over two years, with IT work extending into 2010. These May 2008 resource and scheduling claims do not measure a subsequent reduction in fraud [Société Générale Special Committee 2008 f2](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20Special%20Committee%20-%20control%20remediation%20(May%202008).md).

### Independent inputs and segregation of control functions

- The commissioned Allfirst investigation found that a risk assessor recognized trader-controlled rates as a failed procedure in July 2000, while cost objections and delayed follow-up left the independent input missing; VaR also used trader-supplied fictitious holdovers. [Report to the Boards of Directors of Allied Irish Banks, p.l.c., Allfirst Financial Inc., and Allfirst Bank Concerning Currency Trading Losses f3](../sources/AI%20security%20and%20control/2026-10-17/Allfirst%20currency%20trading%20losses%20-%20Ludwig%20report%20(2002).md)

- The official Barings inquiry found Leeson retained both front- and back-office control despite a 1994 audit recommending separation; promised immediate changes were never implemented, while London recipients assumed others owned delivery. [Report of the Board of Banking Supervision Inquiry into the Circumstances of the Collapse of Barings f3](../sources/AI%20security%20and%20control/2026-10-17/Barings%20collapse%20-%20Board%20of%20Banking%20Supervision%20inquiry%20(1995).md)

- The FCA found that JPMorgan's valuation review partly depended on the traders whose marks it assessed. Compliance received no notice before 10 May 2012 despite holding relevant evidence, and internal-audit warnings did not prompt extra scrutiny of March marks. [FCA 2013 f4](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Chase%20Bank%20-%20FCA%20London%20Whale%20Final%20Notice%20(2013).md).
- JPMorgan's own task force attributed weak oversight partly to past performance, satisfactory audits, a conservative mandate, portfolio scale and the model change. It reported that risk managers lacked empowerment; this is management's retrospective explanation, rather than an independent causal estimate. [JPMorgan 2013 f3](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Management%20Task%20Force%20Report%20Regarding%202012%20CIO%20Losses%20(2013).md).
- Société Générale's Mission Green investigation reports that nominally limiting provision entry to assistants did not technically prevent traders from entering provisions. Fake offsets and other concealment exploited the control environment; the report distinguishes a written role restriction from permissions actually enforced [Société Générale 2008 f2](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20Mission%20Green%20investigation%20reports%20(2008).md).

### Supervisory approval and corrective-action tracking

- The May 2002 Allfirst supervisory agreement required independent audit, escalation and remedial-action testing, and prior written supervisory approval before changing approved procedures; these are duties rather than evidence of implementation. [Written Agreement: Allied Irish Banks, Allfirst Financial Inc., Allfirst Bank and their Supervisors f2](../sources/AI%20security%20and%20control/2026-10-17/Allfirst%20trading-loss%20remediation%20-%20regulatory%20written%20agreement%20(2002).md)

- The Bank of England's 1995–96 report says it implemented Executive Director/Governor-level approval for including active trading subsidiaries in solo returns and required division-head approval and annual review of large-exposure concessions; this is institutional self-report rather than detection-outcome evidence. [Banking Act Report 1995–96 f1](../sources/AI%20security%20and%20control/2026-10-17/Banking%20Act%20Report%201995-96%20-%20Barings%20reforms%20and%20Singapore%20disagreement.md)

- FSA's UBS notice reports that less-than-significant audit issues could close on evidence rather than substantive testing, while earlier reviews had considered weaknesses addressed. These 2012 enforcement findings show limits of remediation assurance; they do not validate operating effectiveness from administrative closure alone [FSA 2012 f4](../sources/AI%20security%20and%20control/2026-10-17/UBS%20AG%20-%20FSA%20Final%20Notice%20on%20unauthorised%20trading%20(2012).md).
- FINMA's November 2012 UBS measures require independent reporting on remediation completion followed by a separate third-party check of operational effectiveness. They also impose declining risk-weighted-asset caps and business restrictions. These are regulatory requirements, rather than published findings that the revised controls subsequently worked [FINMA 2012 f6](../sources/AI%20security%20and%20control/2026-10-17/UBS%20London%20trading%20loss%20-%20FINMA%20investigation%20(2012).md).

### Stop mechanisms and cancellation during operational failures

- ASIC reports partial or complete mass-cancel failures affecting participants and ASX Operations from around midday November 17, 2020, followed by best-efforts manual cancellation of individual orders; no per-request kill propagation time is provided. [ASIC’s expectations for industry in responding to a market outage f3](../sources/AI%20security%20and%20control/2026-10-17/ASIC%20Report%20708%20-%20ASX%20outage%20and%20mass-cancellation%20failures.md)

- The SEC found Knight lacked procedures to halt its SMARS router during aberrant activity. Upstream controls missed router-generated errors, while post-execution monitoring and the error account were not linked to automatic order-entry prevention; these are findings from the 2012 incident. [SEC 2013 f4](../sources/AI%20security%20and%20control/2026-10-17/Knight%20Capital%20-%20SEC%20order%20on%20the%20August%202012%20trading%20failure.md).

### Stop responsibilities, training and maintained procedures

- CBI's May 11, 2021 algorithmic-trading letter finds firms lacked a formal plan for compliance or first-line action after kill-switch activation; it does not say the switches themselves were absent. [Thematic assessment of Algorithmic Trading Firms’ compliance with RTS 6 of MIFID II. f1](../sources/AI%20security%20and%20control/2026-10-17/CBI%202021%20-%20Algorithmic%20trading%20RTS%206%20thematic%20findings.md)

- CBI's November 2, 2023 follow-up identifies clear kill-switch activation roles among firms presented as positive practices; this is not a finding that every reviewed firm had those arrangements. [Thematic review of the Annual Self-Assessment and Validation Process across Firms undertaking Algorithmic Trading activity, as specified under Article 9 of RTS 6 of MiFID II. f2](../sources/AI%20security%20and%20control/2026-10-17/CBI%202023%20-%20Annual%20algorithmic%20self-assessment%20and%20validation%20review.md)

- CBI's 2025 pre-trade-control assessment says management in a majority of assessed firms could not demonstrate adequate oversight, and some firms could not evidence training in alerts and appropriate kill-switch use; no numeric denominator is given. [Conduct Risk Assessment of Pre-Trade Controls f3](../sources/AI%20security%20and%20control/2026-10-17/CBI%202025%20-%20Conduct%20Risk%20Assessment%20of%20Pre-Trade%20Controls.md)

### Stopping instructions, executed trades and completed cancellation differ

- The FCA reconstructs Citigroup's 2 May 2022 execution interval as 08:56:40-09:10:30 (13m50s); the trader recognized abnormal exposure at 09:07 and cancelled after several attempts. This does not measure kill-switch propagation. [Final Notice: Citigroup Global Markets Limited f2](../sources/AI%20security%20and%20control/2026-10-17/Citigroup%202022%20trading%20error%20-%20FCA%20final%20notice%202024.md)

- CME documents new-order blocking in under one second while cascading cancellation can take longer; the statement is an operator specification accessed 17 October 2026, not measured full cancellation during an incident. [Kill Switch f1](../sources/AI%20security%20and%20control/2026-10-17/CME%20Kill%20Switch%20-%20Blocking%20and%20cancellation%20specifications.md)

### Information control and accounting can conceal losses

- The Federal Reserve's October 1995 Daiwa charges allege examiners were assured trading and custody had separated after 1992-1993 criticism, although reporting lines did not change; this is a reasonable-cause allegation, not a final factual judgment. [Daiwa Bank, Limited and New York Branch: Temporary Cease and Desist Order and Notice of Charges and Hearing f2](../sources/AI%20security%20and%20control/2026-10-17/Daiwa%20Bank%20-%20October%201995%20enforcement%20order%20and%20charges.md)

### Recognition, internal disclosure and regulator notice have separate clocks

- Senate testimony dates Iguchi's confession letter to about 17 July 1995, Daiwa's stated management awareness to 24 July and Fed notification to 18 September: approximately 63 and 56 days respectively, using different starting events. [Investigation and Oversight of Daiwa Bank and Daiwa Trust Company: Hearing, November 27, 1995 f1](../sources/AI%20security%20and%20control/2026-10-17/Daiwa%20Bank%20and%20Daiwa%20Trust%20-%20Senate%20oversight%20hearing%20(1995).md)

### Supervisory assessment and implemented controls vary

- ESMA's September 2021 algorithmic-trading review says free-form self-assessments varied greatly in detail, impeding supervisor comparison; it provides no deficient-firm count for this observation. [MiFID II Review Report: MiFID II/MiFIR review report on Algorithmic Trading f1](../sources/AI%20security%20and%20control/2026-10-17/ESMA%202021%20-%20Algorithmic%20trading%20review%20and%20testing%20feedback.md)

- The FCA's 2018 review found all reviewed firms maintained controls across the key Article 15 areas, with substantial sophistication differences; the review does not disclose its firm denominator. [Algorithmic Trading Compliance in Wholesale Markets f2](../sources/AI%20security%20and%20control/2026-10-17/FCA%202018%20-%20Algorithmic%20Trading%20Compliance%20in%20Wholesale%20Markets.md)

- The FCA's August 2025 review found adequate pre-trade controls at all ten sampled principal trading firms, alongside ownership and compliance-oversight weaknesses; the result is specific to this sample. [Multi-firm review of algorithmic trading controls: high-level observations f2](../sources/AI%20security%20and%20control/2026-10-17/FCA%202025%20-%20Algorithmic%20trading%20controls%20supervisory%20review.md)

- France's Court of Cassation cited supervisory failures persisting for more than a year and contributing to Kerviel's fraud and losses. Its 2014 civil reasoning required considering contributory bank fault; it did not acquit Kerviel or establish authorization of his concealed trades. [Cour de cassation 2014 f2](../sources/AI%20security%20and%20control/2026-10-17/Kerviel%20-%20Cour%20de%20cassation%20criminal%20and%20civil%20ruling%20(2014).md).

### Pre-trade control coverage and review

- FIN-FSA found some algorithmic-trading respondents lacked their own price controls and relied on venue or direct-market-access controls whose adequacy remained unclear; the supervisory sample was small. [Thematic assessment on pre-trade controls implemented by investment service providers engaging in algorithmic trading f2](../sources/AI%20security%20and%20control/2026-10-17/FIN-FSA%202024%20-%20Pre-trade%20control%20thematic%20assessment.md)

- FINRA’s December 2025 oversight report describes messaging controls fragmented across ports and venues; it supplies supervisory findings without a failure-rate denominator. [2026 FINRA Annual Regulatory Oversight Report f1](../sources/AI%20security%20and%20control/2026-10-17/FINRA%202026%20oversight%20report%20-%20Market%20Access%20Rule%20findings.md)

- The SEC found Merrill Lynch's hard blocks existed but had thresholds so high that they failed to prevent erroneous orders during July 2011-December 2014. This enforcement finding distinguishes nominal control presence from reasonable calibration, rather than showing all hard blocks are ineffective. [SEC 2016 f1](../sources/AI%20security%20and%20control/2026-10-17/Merrill%20Lynch%20-%20SEC%20order%20on%20ineffective%20erroneous-order%20controls.md).

### Stop controls, override and escalation

- The SEC found Goldman’s 2013 message-rate breaker repeatedly tripped and was manually lifted, initially without required technology-team authorization; these timestamps measure override decisions, not blocking latency. [In the Matter of Goldman, Sachs & Co. — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order f2](../sources/AI%20security%20and%20control/2026-10-17/Goldman%20Sachs%20-%20SEC%20order%20on%20overridden%20message-rate%20stops.md)

- The FCA found Hughes knowingly produced misleading reports and stayed silent partly because he participated in the Umbrella scheme; this is complicity disabling escalation, not merely a missed alert. [Final Notice: Mr John Christopher Hughes f2](../sources/AI%20security%20and%20control/2026-10-17/John%20Christopher%20Hughes%20-%20FCA%20notice%20on%20UBS%20Umbrella%20(2014).md)

- The SEC found Morgan Stanley raised Rochdale's aggregate credit limit from $200 million to $500 million and then $750 million on 25 October 2012 without appropriate due diligence. The documented routine explanation was trading style; hard limits therefore depended on substantive modification criteria. [SEC 2014 f2](../sources/AI%20security%20and%20control/2026-10-17/Morgan%20Stanley%20-%20SEC%20order%20on%20raised%20market-access%20thresholds.md).
- Min and Borch describe almost 30 minutes before Tyler Capital activated its kill switch after losing remote monitoring connectivity in 2017. The colocated system continued trading while management considered manual exchange monitoring; this qualitative case measures organizational response rather than exchange cancellation latency [Min and Borch 2021 f2](../sources/AI%20security%20and%20control/2026-10-17/Systemic%20failures%20and%20organizational%20risk%20management%20in%20algorithmic%20trading.md).

## Views

### Assessments of systems-control effectiveness disagree

- Citadel Securities argued in June 2023 that the proposed SCI expansion lacked serious analysis of the existing regime's effectiveness; its comment supplied no outage dataset or causal estimate. [Regulation Systems Compliance and Integrity (File No. S7-07-23) f2](../sources/AI%20security%20and%20control/2026-10-17/Citadel%20Securities%20-%202023%20Regulation%20SCI%20expansion%20comment.md)

- SEC Commissioner Crenshaw calls Regulation SCI a mostly-unsung contributor to disruptions that did not occur, reasoning from 2020 resilience and no repeats of earlier crises; she acknowledges the difficulty of proving prevention and offers no causal estimate. [Statement on Amendments to Regulation S-P, Cybersecurity Risk Management, and Amendments to Regulation SCI v1](../sources/AI%20security%20and%20control/2026-10-17/Crenshaw%20-%202023%20assessment%20of%20Regulation%20SCI%20resilience.md)

### Information control and accounting can conceal losses

- Kane and DeTrask argue that fabricated accounting credits and missing custody debits sustained apparent profits at Barings and Daiwa, proposing opportunity-cost attribution to improve scrutiny; the proposed effectiveness is reasoned rather than experimentally tested. [Covering Up Trading Losses: Opportunity-Cost Accounting as an Internal Control Mechanism v1](../sources/AI%20security%20and%20control/2026-10-17/Covering%20Up%20Trading%20Losses%20-%20Kane%20and%20DeTrask%20(1998-1999).md)

- The sentencing judge accepted that Adoboli initially sought profits for UBS but held that this did not justify dishonest exposure or ignoring risk rules. His motive assessment distinguishes organizational benefit from delegated authority without showing that bank management authorized the scheme. [Keith 2012 v1](../sources/AI%20security%20and%20control/2026-10-17/R%20v%20Kweku%20Adoboli%20-%20sentencing%20remarks%20(2012).md).

### Limit governance and effectiveness boundaries

- Menkveld and Yueshen propose that broken cross-market arbitrage can isolate a seller from wider liquidity and amplify a crash. Their abstract labels the evidence suggestive; the full paper, methods, estimates and causal identification were not read or verified in this session [Menkveld and Yueshen 2019 v1](../sources/AI%20security%20and%20control/2026-10-17/The%20Flash%20Crash%20-%20A%20Cautionary%20Tale%20About%20Highly%20Fragmented%20Markets.md).
- Kimberly Krawiec argues that profit-seeking managers may discount warnings and tolerate some employee misconduct, while rare tail events, weak backtesting and interested intermediaries undermine compliance. Her 2009 article offers comparative legal interpretation and an incentives inference, rather than a universal measured finding [Krawiec 2009 v1](../sources/AI%20security%20and%20control/2026-10-17/The%20Return%20of%20the%20Rogue%20-%20Krawiec%20(2009).md).

## Contradictions

## Key numbers

## Open questions

## Gaps

Comparable populations, live control-effectiveness tests, complete stop clocks and independently checked implementation remain uneven across these historical investigations and supervisory samples.

## Sources

- [Algorithmic trading – governance and controls: Project report](../sources/AI%20security%20and%20control/2026-10-17/AFM%202021%20-%20Algorithmic%20trading%20governance%20and%20controls%20review.md) · tier 1 · report · 2021
- [Algorithmic Trading Compliance in Wholesale Markets](../sources/AI%20security%20and%20control/2026-10-17/FCA%202018%20-%20Algorithmic%20Trading%20Compliance%20in%20Wholesale%20Markets.md) · tier 1 · report · 2018
- [ASIC’s expectations for industry in responding to a market outage](../sources/AI%20security%20and%20control/2026-10-17/ASIC%20Report%20708%20-%20ASX%20outage%20and%20mass-cancellation%20failures.md) · tier 1 · report · 2021
- [Conduct Risk Assessment of Pre-Trade Controls](../sources/AI%20security%20and%20control/2026-10-17/CBI%202025%20-%20Conduct%20Risk%20Assessment%20of%20Pre-Trade%20Controls.md) · tier 1 · report · 2025
- [Daiwa Bank, Limited and New York Branch: Temporary Cease and Desist Order and Notice of Charges and Hearing](../sources/AI%20security%20and%20control/2026-10-17/Daiwa%20Bank%20-%20October%201995%20enforcement%20order%20and%20charges.md) · tier 1 · report · 1995
- [Final Notice: Citigroup Global Markets Limited](../sources/AI%20security%20and%20control/2026-10-17/Citigroup%202022%20trading%20error%20-%20FCA%20final%20notice%202024.md) · tier 1 · report · 2024
- [Final Notice: JPMorgan Chase Bank, N.A.](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Chase%20Bank%20-%20FCA%20London%20Whale%20Final%20Notice%20(2013).md) · tier 1 · report · 2013
- [Final Notice: UBS AG](../sources/AI%20security%20and%20control/2026-10-17/UBS%20AG%20-%20FSA%20Final%20Notice%20on%20unauthorised%20trading%20(2012).md) · tier 1 · report · 2012
- [In the Matter of Goldman, Sachs & Co. — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Goldman%20Sachs%20-%20SEC%20order%20on%20overridden%20message-rate%20stops.md) · tier 1 · report · 2015
- [In the Matter of Knight Capital Americas LLC — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Knight%20Capital%20-%20SEC%20order%20on%20the%20August%202012%20trading%20failure.md) · tier 1 · report · 2013
- [Investigation and Oversight of Daiwa Bank and Daiwa Trust Company: Hearing, November 27, 1995](../sources/AI%20security%20and%20control/2026-10-17/Daiwa%20Bank%20and%20Daiwa%20Trust%20-%20Senate%20oversight%20hearing%20(1995).md) · tier 1 · testimony · 1996
- [JPMorgan Chase Whale Trades: A Case History of Derivatives Risks and Abuses](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Chase%20Whale%20Trades%20-%20Senate%20PSI%20investigation%20(2013).md) · tier 1 · report · 2013
- [Report of the Board of Banking Supervision Inquiry into the Circumstances of the Collapse of Barings](../sources/AI%20security%20and%20control/2026-10-17/Barings%20collapse%20-%20Board%20of%20Banking%20Supervision%20inquiry%20(1995).md) · tier 1 · report · 1995
- [Société Générale: Decision of the Commission bancaire of 3 July 2008](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20-%20Commission%20bancaire%20sanction%20(2008).md) · tier 1 · report · 2008
- [Summary Report: FINMA Investigation into the Events surrounding Trading Losses of USD 2.3 billion incurred by the Investment Banking Division of UBS AG in London](../sources/AI%20security%20and%20control/2026-10-17/UBS%20London%20trading%20loss%20-%20FINMA%20investigation%20(2012).md) · tier 1 · report · 2012
- [Systemic failures and organizational risk management in algorithmic trading: Normal accidents and high reliability in financial markets](../sources/AI%20security%20and%20control/2026-10-17/Systemic%20failures%20and%20organizational%20risk%20management%20in%20algorithmic%20trading.md) · tier 1 · paper · 2021
- [Written Agreement: Allied Irish Banks, Allfirst Financial Inc., Allfirst Bank and their Supervisors](../sources/AI%20security%20and%20control/2026-10-17/Allfirst%20trading-loss%20remediation%20-%20regulatory%20written%20agreement%20(2002).md) · tier 1 · report · 2002
- [2026 FINRA Annual Regulatory Oversight Report](../sources/AI%20security%20and%20control/2026-10-17/FINRA%202026%20oversight%20report%20-%20Market%20Access%20Rule%20findings.md) · tier 2 · report · 2025
- [Cour de cassation, chambre criminelle, 19 mars 2014, pourvoi 12-87.416](../sources/AI%20security%20and%20control/2026-10-17/Kerviel%20-%20Cour%20de%20cassation%20criminal%20and%20civil%20ruling%20(2014).md) · tier 2 · report · 2014
- [Covering Up Trading Losses: Opportunity-Cost Accounting as an Internal Control Mechanism](../sources/AI%20security%20and%20control/2026-10-17/Covering%20Up%20Trading%20Losses%20-%20Kane%20and%20DeTrask%20(1998-1999).md) · tier 2 · report · 1998
- [Final Notice: Mr John Christopher Hughes](../sources/AI%20security%20and%20control/2026-10-17/John%20Christopher%20Hughes%20-%20FCA%20notice%20on%20UBS%20Umbrella%20(2014).md) · tier 2 · report · 2014
- [In the Matter of Merrill Lynch, Pierce, Fenner & Smith Incorporated — Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934 and Section 203(e) of the Investment Advisers Act of 1940, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Merrill%20Lynch%20-%20SEC%20order%20on%20ineffective%20erroneous-order%20controls.md) · tier 2 · report · 2016
- [In the Matter of Morgan Stanley & Co. LLC — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Morgan%20Stanley%20-%20SEC%20order%20on%20raised%20market-access%20thresholds.md) · tier 2 · report · 2014
- [MiFID II Review Report: MiFID II/MiFIR review report on Algorithmic Trading](../sources/AI%20security%20and%20control/2026-10-17/ESMA%202021%20-%20Algorithmic%20trading%20review%20and%20testing%20feedback.md) · tier 2 · report · 2021
- [Mission Green: Summary Report — Société Générale General Inspection Investigation](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20Mission%20Green%20investigation%20reports%20(2008).md) · tier 2 · report · 2008
- [Multi-firm review of algorithmic trading controls: high-level observations](../sources/AI%20security%20and%20control/2026-10-17/FCA%202025%20-%20Algorithmic%20trading%20controls%20supervisory%20review.md) · tier 2 · webpage · 2025
- [R v Kweku Adoboli: Sentencing remarks of Mr Justice Keith](../sources/AI%20security%20and%20control/2026-10-17/R%20v%20Kweku%20Adoboli%20-%20sentencing%20remarks%20(2012).md) · tier 2 · report · 2012
- [Regulation Systems Compliance and Integrity (File No. S7-07-23)](../sources/AI%20security%20and%20control/2026-10-17/Citadel%20Securities%20-%202023%20Regulation%20SCI%20expansion%20comment.md) · tier 2 · report · 2023
- [Report of JPMorgan Chase & Co. Management Task Force Regarding 2012 CIO Losses](../sources/AI%20security%20and%20control/2026-10-17/JPMorgan%20Management%20Task%20Force%20Report%20Regarding%202012%20CIO%20Losses%20(2013).md) · tier 2 · report · 2013
- [Report to the Boards of Directors of Allied Irish Banks, p.l.c., Allfirst Financial Inc., and Allfirst Bank Concerning Currency Trading Losses](../sources/AI%20security%20and%20control/2026-10-17/Allfirst%20currency%20trading%20losses%20-%20Ludwig%20report%20(2002).md) · tier 2 · report · 2002
- [The Return of the Rogue](../sources/AI%20security%20and%20control/2026-10-17/The%20Return%20of%20the%20Rogue%20-%20Krawiec%20(2009).md) · tier 2 · paper · 2009
- [Thematic assessment of Algorithmic Trading Firms’ compliance with RTS 6 of MIFID II.](../sources/AI%20security%20and%20control/2026-10-17/CBI%202021%20-%20Algorithmic%20trading%20RTS%206%20thematic%20findings.md) · tier 2 · report · 2021
- [Thematic assessment on pre-trade controls implemented by investment service providers engaging in algorithmic trading](../sources/AI%20security%20and%20control/2026-10-17/FIN-FSA%202024%20-%20Pre-trade%20control%20thematic%20assessment.md) · tier 2 · report · 2024
- [Thematic review of the Annual Self-Assessment and Validation Process across Firms undertaking Algorithmic Trading activity, as specified under Article 9 of RTS 6 of MiFID II.](../sources/AI%20security%20and%20control/2026-10-17/CBI%202023%20-%20Annual%20algorithmic%20self-assessment%20and%20validation%20review.md) · tier 2 · report · 2023
- [AIB and Allfirst implement actions to address issues raised by fraudulent trading activities](../sources/AI%20security%20and%20control/2026-10-17/AIB%20and%20Allfirst%20-%20board%20response%20to%20Ludwig%20report%20(2002).md) · tier 3 · post · 2002
- [Banking Act Report 1995–96](../sources/AI%20security%20and%20control/2026-10-17/Banking%20Act%20Report%201995-96%20-%20Barings%20reforms%20and%20Singapore%20disagreement.md) · tier 3 · report · 1996
- [Implementatie pre-trade controls verschilt en is niet eenduidig ingeregeld](../sources/AI%20security%20and%20control/2026-10-17/AFM%202025%20-%20Pre-trade%20control%20implementation%20and%20scope%20of%20CSA.md) · tier 3 · webpage · 2025
- [Kill Switch](../sources/AI%20security%20and%20control/2026-10-17/CME%20Kill%20Switch%20-%20Blocking%20and%20cancellation%20specifications.md) · tier 3 · webpage · undated
- [Report of the Special Committee of the Board of Directors of Société Générale](../sources/AI%20security%20and%20control/2026-10-17/Societe%20Generale%20Special%20Committee%20-%20control%20remediation%20(May%202008).md) · tier 3 · report · 2008
- [Statement on Amendments to Regulation S-P, Cybersecurity Risk Management, and Amendments to Regulation SCI](../sources/AI%20security%20and%20control/2026-10-17/Crenshaw%20-%202023%20assessment%20of%20Regulation%20SCI%20resilience.md) · tier 3 · post · 2023
- [The Flash Crash: A Cautionary Tale About Highly Fragmented Markets](../sources/AI%20security%20and%20control/2026-10-17/The%20Flash%20Crash%20-%20A%20Cautionary%20Tale%20About%20Highly%20Fragmented%20Markets.md) · tier 3 · paper · 2019
