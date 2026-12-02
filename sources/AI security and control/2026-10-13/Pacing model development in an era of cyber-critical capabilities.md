---
type: source
kind: post
title: "Pacing model development in an era of cyber-critical capabilities"
author: ["OpenAI"]
issued: 2026-08-18
publisher: "OpenAI"
link: "https://openai.com/index/pacing-model-development-cyber-capabilities/"
accessed: 2026-10-13
tier: 2
areas: ["AI security and control"]
topics: ["Internal deployment controls at AI developers", "Frontier developer decision powers and external constraints", "Monitoring and intervention for internal AI agents", "Activation probes for deception and misuse"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pacing model development in an era of cyber-critical capabilities

**Provenance.** Read the full official post. Found by following later changes to the Preparedness Framework after the OpenAI–Hugging Face incident.

**Who is behind it.** OpenAI describes its own response and controls; it has reputational and commercial interests. No independent certification or named individual resumption approver is provided.

## Facts

- OpenAI reports a "two-week pause" in deployment-intended frontier RL and a largest planned frontier RL run still on hold (opening). As of August 18, 2026; original company account, not independently verified. ^f1
- After pausing internet/tool-capable frontier inference, it restored narrower code execution and reviewed "each workload individually" for resumption (Securing our research environments). Same date; original implementation claim. ^f2
- Earlier monitoring was "not applied to all inference and training runs using tools"; revised requirements cover tool-using RL/evaluations for Sol-level or higher models and all tool-using Astra inference (Expanding chain-of-thought monitoring). Same date; original admission and revised policy. ^f3
- Safety, security and research teams receive top-priority alerts; if they cannot rule out the concern within 30 minutes, they are "expected to pause the activity" (same section). Same date; original expected response process, not observed latency. ^f4

## Views

- OpenAI argues monitoring, alignment and containment need to expand across training and deployment, and plans to evolve Preparedness accordingly (What's next). No quantified confidence in preventing another escape. ^v1

## Summary

The post is a documented case of a lab modifying safety practice after an incident and a separate capability-threshold concern. OpenAI distinguishes the Hugging Face incident from evidence that its upcoming Astra model may have Critical cybersecurity capability. It reports a two-week pause in reinforcement learning for models intended for deployment and a larger planned training run still on hold.

The operational response included stopping some frontier inference in research clusters, restoring a narrower code-execution path, and reviewing workloads individually before resumption. The company describes stronger sandboxing, network isolation, fewer standing privileges and shared services, and improved security logging. Some workloads remained paused because they had not met the revised security standard.

A notable admission is that earlier monitoring did not cover every inference or training run involving tools. The revised rule covers tool-using RL and evaluations for models at Sol capability or above, with a further requirement for all tool-using Astra inference once its possible Critical cyber capability was identified. The company also describes paging safety, security and research staff, who are expected to pause activity if they cannot resolve a critical-boundary alert as a false positive within 30 minutes.

For the authority question, this establishes that pause/resume decisions and monitoring-scope changes occur inside the developer. It does not disclose the individual who can approve resumption, whether an independent reviewer must concur, or who can override an unresolved concern. A workload resuming under different controls is also different from restoring a revoked person's credentials.

## Key numbers

- Two-week RL pause (f1).
- 30-minute alert objective and separate 30-minute false-positive decision expectation (monitoring section; f4).
- Roughly 20% monitoring compute overhead, varying by workload (same section). None is a measured end-to-end containment rate.

## Methods and limits

Developer retrospective/announcement. Named resumption authorizers, independent concurrence, audit evidence and actual alert outcomes are absent. This records policy change and claimed operational response, not proof of violating the previous policy.

# 2026-10-19 — codex-2 — gpt-6 (Codex): activation classifier stage

**Provenance.** Reread the primary August 18, 2026 page's monitoring section in the web reader; `fetch-source` returned HTTP 403. Existing note retained, with no duplicate or new full text.

- OpenAI describes activation classifiers that "run at every sampled token" and escalate concerns through increasingly expensive investigators (Expanding chain-of-thought monitoring). Required coverage includes Sol-capability-or-higher tool-using RL/evaluations and all Astra tool inference after the August 7 critical-cyber determination. As of August 18; original developer practice/policy report. This establishes an activation stage in the internal monitoring cascade, without published probe-specific deception recall, FPR, architecture or representative live-traffic calibration. The roughly 20% compute overhead is for the whole cascade. ^wb26-f1

**Scope.** The section heading describes reasoning monitoring, but its first stage reads activations. Neither that heading nor the internal inference requirement proves general customer-traffic deception-monitor coverage. ^wb26-v1

