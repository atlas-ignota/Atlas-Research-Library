---
type: topic
title: "AI assistance for security incident response"
areas: ["AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# AI assistance for security incident response

**Scope.** Measured and claimed effects of AI on security triage, investigation and incident-summary work, preserving study designs and clock definitions. Neighbours: [[AI security incident response playbooks and coordination]], [[Detection to verified stop in AI agent incidents]] and [[Prompt injection against security analysis and incident response]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **Kramer and colleagues report mean summary completion of 250 seconds with AI versus 310 seconds in control, p=.208; the clock includes reading unfamiliar tickets, so it does not isolate drafting time.** [Integrating Large Language Models into Security Incident Response f2](../sources/AI%20security%20and%20control/2026-10-17/Integrating%20Large%20Language%20Models%20into%20Security%20Incident%20Response.md)

- **Google’s April 2024 internal post reports 51% summary-drafting time saved with a chart sample of 300; analyst count and randomization are unspecified, and the clock concerns drafting rather than complete incident response.** [Accelerating incident response using generative AI f1](../sources/AI%20security%20and%20control/2026-10-17/Google%20incident-summary%20and%20executive-update%20experiments%202024.md)

- **CrowdStrike's February 2025 claim of more than 40 analyst-hours saved weekly multiplies alert volume by an estimated five-minute triage time; it is a modeled labor saving, not an observed before-and-after timing study.** [CrowdStrike Delivers the Next Breakthrough in AI-Powered Agentic Cybersecurity with Charlotte AI Detection Triage f1](../sources/AI%20security%20and%20control/2026-10-17/CrowdStrike%20Charlotte%20triage%20-%20assumed%20labor%20saving%20and%20agreement%202025.md)

- **CSA's October 2025 Dropzone experiment randomized 148 participants to AI findings or manual GuardDuty/Sentinel investigation of the same two simulated escalations in fixed order; this establishes a controlled task comparison rather than a live SOC workload evaluation.** [Beyond the Hype: A Benchmark Study of AI Agents in the SOC f1](../sources/AI%20security%20and%20control/2026-10-17/CSA%20Dropzone%20AI%20benchmark%20-%20controlled%20security%20investigations%202025.md)

- **Matched live operations evidence.** Bono, Grana and Xu estimate 30.13% lower incident MTTR in month three or later after Security Copilot adoption, relative to matched non-adopters, with p=.0487. Earlier months are not significant; this is an observational association rather than a randomized causal effect [Bono et al. 2024 f3](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20live%20SOC%20productivity%20-%20Bono%20Grana%20Xu%202024.md).

## Facts

### Vendor labor-saving calculations and agreement metrics

- CrowdStrike's February 2025 claim of more than 40 analyst-hours saved weekly multiplies alert volume by an estimated five-minute triage time; it is a modeled labor saving, not an observed before-and-after timing study. [CrowdStrike Delivers the Next Breakthrough in AI-Powered Agentic Cybersecurity with Charlotte AI Detection Triage f1](../sources/AI%20security%20and%20control/2026-10-17/CrowdStrike%20Charlotte%20triage%20-%20assumed%20labor%20saving%20and%20agreement%202025.md)

- St. Luke's associate CISO reports nearly 200 hours saved monthly through autonomous closure of thousands of phishing false positives. Microsoft's September 2025 customer story provides no observation window, alert denominator or hours-calculation method; the figure remains a vendor-mediated customer claim [Microsoft 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/St%20Lukes%20Security%20Copilot%20-%20phishing%20triage%20customer%20record.md).

### Controlled investigation timing and narrow decision endpoints

- CSA's October 2025 Dropzone experiment randomized 148 participants to AI findings or manual GuardDuty/Sentinel investigation of the same two simulated escalations in fixed order; this establishes a controlled task comparison rather than a live SOC workload evaluation. [Beyond the Hype: A Benchmark Study of AI Agents in the SOC f1](../sources/AI%20security%20and%20control/2026-10-17/CSA%20Dropzone%20AI%20benchmark%20-%20controlled%20security%20investigations%202025.md)

- Microsoft's Copilot for Security trials report overall time savings of 25.9% for novices and 23.1% for professionals while holding accuracy or quality constant. These are regression-predicted comparisons reported in January 2024, rather than raw elapsed minutes saved on each task [Edelman et al. 2023 f2](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20randomized%20trials%20-%20novices%20and%20professionals.md).

### Operational claims and experimental comparisons

- Google’s April 2024 internal post reports 51% summary-drafting time saved with a chart sample of 300; analyst count and randomization are unspecified, and the clock concerns drafting rather than complete incident response. [Accelerating incident response using generative AI f1](../sources/AI%20security%20and%20control/2026-10-17/Google%20incident-summary%20and%20executive-update%20experiments%202024.md)

- Forrester’s Google-commissioned study reports interviewee estimates of 50% shorter mean investigation time and 65% shorter response time; four organizations feed a composite, without case counts or baseline minutes. [The Total Economic Impact™ Of Google SecOps f2](../sources/AI%20security%20and%20control/2026-10-17/Google%20SecOps%20Forrester%20TEI%202025%20-%20interview%20timing%20and%20swapped%20labels.md)

- Google’s Human Managed customer case reports triage below one minute and over 60% less manual triage; its prior baseline is often up to 30 minutes, without a case count or observation window. [Human Managed uses Vertex AI and Google SecOps to triage security alerts 97% faster f2](../sources/AI%20security%20and%20control/2026-10-17/Human%20Managed%20Google%20AI%20-%20live%20alert%20triage%20customer%20record.md)

- Kramer and colleagues report mean summary completion of 250 seconds with AI versus 310 seconds in control, p=.208; the clock includes reading unfamiliar tickets, so it does not isolate drafting time. [Integrating Large Language Models into Security Incident Response f2](../sources/AI%20security%20and%20control/2026-10-17/Integrating%20Large%20Language%20Models%20into%20Security%20Incident%20Response.md)

- Bono and colleagues estimate an 18.38% classification-time reduction for true-positive DLP alerts handled through the web portal, with p=.0267. Their March 2025 analysis finds no significant reduction for false positives or API-classified alerts; the result applies to that selected subset [Bono et al. 2025 f4](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20live%20operations%20-%20DLP%20timing%20and%20reopenings%202025.md).
- Bono, Grana and Xu estimate 30.13% lower incident MTTR in month three or later after Security Copilot adoption, relative to matched non-adopters, with p=.0487. Earlier months are not significant; this is an observational association rather than a randomized causal effect [Bono et al. 2024 f3](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20live%20SOC%20productivity%20-%20Bono%20Grana%20Xu%202024.md).
- Google's SEP2 customer story reports one-minute agent enrichment followed by several minutes of human review before remediation authorization. The headline speedup excludes review and action; the undated account supplies neither a measured sample nor an event-mix or timing protocol [Google Cloud n.d. f2](../sources/AI%20security%20and%20control/2026-10-17/SEP2%20Gemini%20agents%20-%20data%20gathering%20and%20human%20review%20times.md).
- Dropzone AI's Zapier case reports average manual alert investigation falling from 10–15 minutes to under two minutes, labeled 85% faster. The undated vendor-hosted customer report gives no measured-case sample, observation window or instrumentation; the claim concerns human investigation work rather than containment time [Dropzone AI n.d. f1](../sources/AI%20security%20and%20control/2026-10-17/Zapier%20Dropzone%20AI%20-%20manual%20alert%20investigation%20customer%20record.md).

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

Controlled tasks, drafting experiments, matched observational live studies, customer testimony and modeled labor savings have different designs. Independently validated response quality, false-action costs and complete detection-to-containment clocks remain limited.

## Sources

- [Generative AI and Security Operations Center Productivity: Evidence from Live Operations](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20live%20SOC%20productivity%20-%20Bono%20Grana%20Xu%202024.md) · tier 1 · paper · 2024
- [Generative AI in Live Operations: Evidence of Productivity Gains in Cybersecurity and Endpoint Management](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20live%20operations%20-%20DLP%20timing%20and%20reopenings%202025.md) · tier 1 · paper · 2025
- [Accelerating incident response using generative AI](../sources/AI%20security%20and%20control/2026-10-17/Google%20incident-summary%20and%20executive-update%20experiments%202024.md) · tier 2 · post · 2024
- [Beyond the Hype: A Benchmark Study of AI Agents in the SOC](../sources/AI%20security%20and%20control/2026-10-17/CSA%20Dropzone%20AI%20benchmark%20-%20controlled%20security%20investigations%202025.md) · tier 2 · report · 2025
- [Integrating Large Language Models into Security Incident Response](../sources/AI%20security%20and%20control/2026-10-17/Integrating%20Large%20Language%20Models%20into%20Security%20Incident%20Response.md) · tier 2 · paper · 2025
- [Randomized Controlled Trials for Microsoft Copilot for Security](../sources/AI%20security%20and%20control/2026-10-17/Security%20Copilot%20randomized%20trials%20-%20novices%20and%20professionals.md) · tier 2 · paper · 2023
- [The Total Economic Impact™ Of Google SecOps](../sources/AI%20security%20and%20control/2026-10-17/Google%20SecOps%20Forrester%20TEI%202025%20-%20interview%20timing%20and%20swapped%20labels.md) · tier 2 · report · 2025
- [CrowdStrike Delivers the Next Breakthrough in AI-Powered Agentic Cybersecurity with Charlotte AI Detection Triage](../sources/AI%20security%20and%20control/2026-10-17/CrowdStrike%20Charlotte%20triage%20-%20assumed%20labor%20saving%20and%20agreement%202025.md) · tier 3 · article · 2025
- [How Zapier Cut Manual Alert Investigation by 85% With Dropzone AI](../sources/AI%20security%20and%20control/2026-10-17/Zapier%20Dropzone%20AI%20-%20manual%20alert%20investigation%20customer%20record.md) · tier 3 · report · undated
- [Human Managed uses Vertex AI and Google SecOps to triage security alerts 97% faster](../sources/AI%20security%20and%20control/2026-10-17/Human%20Managed%20Google%20AI%20-%20live%20alert%20triage%20customer%20record.md) · tier 3 · article · undated
- [SEP2 triages cybersecurity threats 20x faster with Gemini platform](../sources/AI%20security%20and%20control/2026-10-17/SEP2%20Gemini%20agents%20-%20data%20gathering%20and%20human%20review%20times.md) · tier 3 · article · undated
- [St. Luke’s saves nearly 200 hours monthly with AI-powered Security Copilot agents](../sources/AI%20security%20and%20control/2026-10-17/St%20Lukes%20Security%20Copilot%20-%20phishing%20triage%20customer%20record.md) · tier 3 · article · 2025
