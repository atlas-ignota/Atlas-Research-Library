---
type: topic
title: "AI monitor intervention tradeoffs and review costs"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# AI monitor intervention tradeoffs and review costs

**Scope.** Review-window length, selective auditing, false-alarm review and predictive interruption: what sources measure about checking cost, missed violations, interrupted useful work and simulated safety/usefulness. [[AI monitor calibration and adversarial evaluation]] retains broader label, threshold, aggregation and adversarial-population evidence; [[AI control protocols and their limits]] covers complete control strategies; [[Monitoring and intervention for internal AI agents]] covers developer operations.

**Read this first.** This organizes library source-note readings without rereading the primary publications or rerunning their artifacts. Replay, modeled cost and embodied simulation retain different endpoints. Source notes identify which facts were independently checked by an importer and which remain retained-draft material.

## Overview

- **Intervention-value supervision can improve a specified handoff policy even when failure prediction alone is insufficient.** Zhang and colleagues' separate online ALFWorld experiment reports 45.0% success with 35.0% handoffs versus 37.3%/48.0% for failure-triggered routing. The comparison lacks a learned stopping control and matched handoff budget. [Zhang et al. 2026 f2-f3, v1](../sources/AI%20infrastructure%20security/2026-10-21/Calibration%20Is%20Not%20Control%20-%20Intervention%20Value%20for%20LLM-Agent%20Oversight.md)

- **More catches can accompany worse discrimination.** Han and colleagues' longer retail action-prefix review increases clean rejection enough that Llama-3.3-70B informedness falls from .602 to .035. Their token savings are a per-call model. [Han 2026 f1-f3](../sources/AI%20security%20and%20control/2026-10-21/More%20Rejective%2C%20Not%20More%20Discriminative.md)
- **Cheaper replay auditing and predictive stopping retain missed-detection and false-stop costs.** Zhang and colleagues reduce calls from 8.15 to 2.33 per run while detection falls from 81.5% to 72.8%. OnTrack's illustrative threshold stops 23.3% of failures and 20.7% of successes, without held-out threshold selection. [Zhang 2026 f1](../sources/AI%20security%20and%20control/2026-10-15/Efficient%20Trace%20Auditing%20-%20Lower%20Cost%20Is%20Not%20Equal%20Protection.md), [Barazandeh 2026 f2](../sources/AI%20security%20and%20control/2026-10-20/OnTrack%20-%20Replay%20Savings%2C%20Base%20Rates%20and%20Security%20Gate%20Test%20Limits.md)
- **Safer simulated outcomes can come with substantial task loss.** ProbGuard's .9 stopping policy reduces unsafe outcomes to 2.60% and completion to 10.42%, against 40.63% and 59.38% unmonitored. Its experimental sampling falls below its certification bounds. [Wang et al. 2025, v4 2026 f1-f2](../sources/AI%20security%20and%20control/2026-10-21/ProbGuard%20-%20Proactive%20Runtime%20Monitoring%20via%20Probabilistic%20Prediction.md)

- **Jain and Vedam distinguish analytical restart value from measured performance.** All 103 live-data comparisons remain unresolved by their simultaneous certificate; Schirmer et al. separately exclude misses from mean detection delay. [Decision-Value Framework f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Restart%20Monitors%20-%20Accurate%20Alarms%20Do%20Not%20Establish%20Recovery%20Value.md); [Online Safety Monitoring f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Online%20Safety%20Monitoring%20-%20Risk%20Guarantees%20and%20Missed%20Detections.md)

- **Runtime repair can help and hurt within the same evaluation.** AgentTether repairs 85/123 initial failures, versus 53/123 for blind retry, while its paired runtime comparison also records harmed cases. [AgentTether 2026 f1-f2](../sources/AI%20security%20and%20control/2026-11-05/AgentTether%20-%20Conditional%20Repair%20Gains%20and%20Intervention%20Harm.md)

## Facts

### Review windows, catches and clean rejection

- Han and colleagues test six judges at five review lengths. Their retail set has 200 injected cases sharing 31 clean anchors across 17 tasks. Llama-3.3-70B informedness, defined as catch minus false rejection, falls from .602 at two actions to .035 at eight; eight-action review rejects 29 of the 31 clean anchors. Extending the window models approximately 246 verifier tokens saved per action. Nonadaptive injections, shared anchors and gold-observation replay limit deployment interpretation. [Han 2026 f1-f3; Methods and limits](../sources/AI%20security%20and%20control/2026-10-21/More%20Rejective%2C%20Not%20More%20Discriminative.md)

### Selective auditing and false-alarm review

- Schirmer et al. assume exchangeable calibration/deployment examples for their guarantee. Their average detection delay includes only unsafe sequences on which alarms are correctly raised, excluding misses; it therefore needs a separate coverage measure before describing operational time to detection. [Online Safety Monitoring f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Online%20Safety%20Monitoring%20-%20Risk%20Guarantees%20and%20Missed%20Detections.md)

- Jain and Vedam's 90%-accuracy example is analytical, assuming independent clean restart and zero overhead. In their retrospective SymPy audit, all 103 live-data comparisons remain unresolved by the simultaneous certificate; abstention establishes neither measured restart benefit nor superiority of continuing. [Decision-Value Framework f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Restart%20Monitors%20-%20Accurate%20Alarms%20Do%20Not%20Establish%20Recovery%20Value.md)

- Zhang and colleagues replay 81 unsafe and 68 safe runs. Tuned versus full auditing gives 72.8% versus 81.5% detection, 5.9% versus 11.8% false positives and 2.33 versus 8.15 calls per run. The record's retained f2 reports 14 of 59 gated detections depend solely on refusal; its importer independently checked f1 and f3. Joint gate/prompt tuning and assumed untamperable traces limit causal and adversarial interpretations. [Zhang 2026 f1-f2, v1; Provenance](../sources/AI%20security%20and%20control/2026-10-15/Efficient%20Trace%20Auditing%20-%20Lower%20Cost%20Is%20Not%20Equal%20Protection.md)
- Yan and colleagues use four settings containing 510 target alarms, including 239 safe alarms, plus 40 safe non-alarms per setting. At 5% budgets, 27 reviews recover a mean 22.67 false alarms versus PULDA's 17.00; counts are summed across settings then averaged over three seeds. This is retrospective prioritization, without measured live review time or harm reduction. [Yan 2026 f1-f2; Summary](../sources/AI%20security%20and%20control/2026-10-16/Positive-Unlabeled%20Learning%20for%20Agent%20Safety%20False%20Alarm%20Auditing.md)

- Control Tax pairs validated APPS backdoors with correct solutions, retaining 2,427 problems, then converts monitor ROC curves into modeled safety under perfect audits and stateless independent attackers. Audit allocation is an expected fraction, not a hard run ceiling. Version 3 additionally re-scores 185 SHADE-Arena trajectories (93 side-task, 92 benign) at a modeled 5% audit budget; these are not new adaptive deployments or measured rare-attack survival rates. [Control Tax v3 f1-f4](../sources/AI%20security%20and%20control/2026-11-05/Control%20Tax%20-%20Empirical%20Monitor%20Curves%20and%20Modeled%20Deployment%20Safety.md)

### Predictive intervention and execution coverage

- Zhang and colleagues isolate the supervision target in 26 offline ALFWorld runs: with features, estimator and router fixed, intervention-utility labels reduce mean control regret from 0.513 to 0.094 using an oracle expert, paired reduction 0.419 [0.340, 0.501]. A separate real-handoff experiment pools 300 fresh episodes: success/handoff rates are 45.0%/35.0% versus 37.3%/48.0% for failure-triggered routing. Its 0.030 utility advantage over quitting has no interval; absent learned-stopping and matched-budget controls limit attribution of gains to handoff selection. These are task-utility experiments without adversarial containment evidence. [Zhang et al. 2026 f1-f3, v1-v2](../sources/AI%20infrastructure%20security/2026-10-21/Calibration%20Is%20Not%20Control%20-%20Intervention%20Value%20for%20LLM-Agent%20Oversight.md)

- Barazandeh and colleagues' OnTrack replay has 2,288 usable SWE-agent logs: 430 resolved and 1,858 unresolved. Its threshold .60 stops 23.3% of failures and 20.7% of successes in a 150-per-class sweep; 17.9% savings apply to unresolved-population cost. The reported 83% precision reweights to 81% failure prevalence, and the threshold was not held out. These are task-outcome replay results. Its separate irreversible-action gate had synthetic tests but never fired on SWE-bench's unannotated traces. [Barazandeh 2026 f1-f3](../sources/AI%20security%20and%20control/2026-10-20/OnTrack%20-%20Replay%20Savings%2C%20Base%20Rates%20and%20Security%20Gate%20Test%20Limits.md)
- Wang and colleagues' ProbGuard v4 embodied simulation reports unsafe outcomes/completion of 40.63%/59.38% unmonitored, 14.07%/47.74% with reflection at .9, and 2.60%/10.42% with stopping at .9. Reflection retains 80.4% of baseline completion, rather than 80.4% absolute completion. Thirty traces per scenario fall below certification bounds, which exclude abstraction misspecification. Cached overhead below 50 ms through 32 states differs from 430 ms mean uncached inference. The separate Apollo driving policy is not an LLM. [Wang et al. 2025, v4 2026 f1-f3; Summary](../sources/AI%20security%20and%20control/2026-10-21/ProbGuard%20-%20Proactive%20Runtime%20Monitoring%20via%20Probabilistic%20Prediction.md)

- AgentTether repairs 85 of 123 initially failed simulated runs across three Qwen3.7-max domains, compared with blind retry's 53/123, allowing up to three repair iterations. Against its post-run-only comparator, runtime intervention helps/hurts 13/3 Banking cases (n=83) and 2/2 Airline cases (n=14). These conditional, paired author evaluations show both repair gains and intervention harm, without a production containment result. [AgentTether 2026 f1-f2](../sources/AI%20security%20and%20control/2026-11-05/AgentTether%20-%20Conditional%20Repair%20Gains%20and%20Intervention%20Harm.md)

## Views

- Han and colleagues recommend co-reporting error catch and clean rejection. Barazandeh and colleagues frame their stopping sweep as a candidate policy rather than a recommended deployment threshold. Both retain costs to useful work. [Han 2026 v1](../sources/AI%20security%20and%20control/2026-10-21/More%20Rejective%2C%20Not%20More%20Discriminative.md), [Barazandeh 2026 v1](../sources/AI%20security%20and%20control/2026-10-20/OnTrack%20-%20Replay%20Savings%2C%20Base%20Rates%20and%20Security%20Gate%20Test%20Limits.md)
- Wang and colleagues distinguish empirical proactive intervention from formal certification under an adequate symbolic abstraction. Yan and colleagues recommend retaining human review and original monitor decisions; their ranking does not certify safety. [Wang et al. v1](../sources/AI%20security%20and%20control/2026-10-21/ProbGuard%20-%20Proactive%20Runtime%20Monitoring%20via%20Probabilistic%20Prediction.md), [Yan 2026 v1](../sources/AI%20security%20and%20control/2026-10-16/Positive-Unlabeled%20Learning%20for%20Agent%20Safety%20False%20Alarm%20Auditing.md)

## Contradictions

These sources report different endpoints: audit calls, false-alarm recovery, task-outcome discrimination and simulated unsafe behavior. None supplies a shared operational effectiveness denominator. OnTrack's replay did not exercise its security gate; ProbGuard's small experimental trace budget did not meet its certification bounds. [Barazandeh 2026 f2-f3](../sources/AI%20security%20and%20control/2026-10-20/OnTrack%20-%20Replay%20Savings%2C%20Base%20Rates%20and%20Security%20Gate%20Test%20Limits.md), [Wang et al. f2](../sources/AI%20security%20and%20control/2026-10-21/ProbGuard%20-%20Proactive%20Runtime%20Monitoring%20via%20Probabilistic%20Prediction.md)

## Key numbers

Study-specific windows, review budgets, base-rate reweighting, completion rates and computation phases remain beside their findings in Facts.

## Open questions

No existing Q-note was linked during this split.

## Gaps

- Held-out intervention policies on representative benign and adversarial traffic, with measured reviewer time, false-stop loss and actual enforcement before a specified harm deadline.
- Independent replication and tests of tampered traces, strategic executors, changed task distributions and inadequate state abstractions.

## Sources

- [ProbGuard: Proactive Runtime Monitoring for LLM Agent Safety via Probabilistic Prediction](../sources/AI%20security%20and%20control/2026-10-21/ProbGuard%20-%20Proactive%20Runtime%20Monitoring%20via%20Probabilistic%20Prediction.md) · tier 1 · paper · 2025
- [AgentTether: Graph-Guided Diagnosis and Runtime Intervention for Reliable LLM Agent Operation](../sources/AI%20security%20and%20control/2026-11-05/AgentTether%20-%20Conditional%20Repair%20Gains%20and%20Intervention%20Harm.md) · tier 1 · paper · 2026
- [OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport](../sources/AI%20security%20and%20control/2026-10-20/OnTrack%20-%20Replay%20Savings%2C%20Base%20Rates%20and%20Security%20Gate%20Test%20Limits.md) · tier 2 · paper · 2026
- [More Rejective, Not More Discriminative: The Unit of Verification in Pre-Execution LLM Oversight](../sources/AI%20security%20and%20control/2026-10-21/More%20Rejective%2C%20Not%20More%20Discriminative.md) · tier 2 · paper · 2026
- [Efficient Auditing of Adversarial AI Agent Behavior from Agent Traces](../sources/AI%20security%20and%20control/2026-10-15/Efficient%20Trace%20Auditing%20-%20Lower%20Cost%20Is%20Not%20Equal%20Protection.md) · tier 2 · paper · 2026
- [Positive-Unlabeled Learning for Agent Safety False Alarm Auditing](../sources/AI%20security%20and%20control/2026-10-16/Positive-Unlabeled%20Learning%20for%20Agent%20Safety%20False%20Alarm%20Auditing.md) · tier 2 · paper · 2026
- [Calibration Is Not Control: Intervention Value for LLM-Agent Oversight](../sources/AI%20infrastructure%20security/2026-10-21/Calibration%20Is%20Not%20Control%20-%20Intervention%20Value%20for%20LLM-Agent%20Oversight.md) · tier 2 · paper · 2026
- [Online Safety Monitoring for LLMs](../sources/AI%20security%20and%20control/2026-11-04/Online%20Safety%20Monitoring%20-%20Risk%20Guarantees%20and%20Missed%20Detections.md) · tier 2 · paper · 2026
- [Monitor Accuracy Isn't the Answer: A Decision-Value Framework for Evaluating AI Agent Restart Monitors](../sources/AI%20security%20and%20control/2026-11-04/Restart%20Monitors%20-%20Accurate%20Alarms%20Do%20Not%20Establish%20Recovery%20Value.md) · tier 2 · paper · 2026
- [Control Tax: The Price of Keeping AI in Check](../sources/AI%20security%20and%20control/2026-11-05/Control%20Tax%20-%20Empirical%20Monitor%20Curves%20and%20Modeled%20Deployment%20Safety.md) · tier 2 · paper · 2025
