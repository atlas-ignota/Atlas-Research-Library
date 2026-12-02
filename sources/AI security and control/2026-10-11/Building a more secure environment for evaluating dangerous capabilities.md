---
type: source
kind: post
title: "Building a more secure environment for evaluating dangerous capabilities"
author: ["UK AI Security Institute"]
issued: 2026-10-01
publisher: "UK AI Security Institute"
link: "https://www.aisi.gov.uk/blog/building-a-more-secure-environment-for-evaluating-dangerous-capabilities"
accessed: 2026-10-11
tier: 2
areas: ["AI security and control"]
topics: ["Detection to verified stop in AI agent incidents","Sandbox containment of AI agents","Testing AI-agent sandboxes and host integration boundaries"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Building a more secure environment for evaluating dangerous capabilities

**Who is behind it.** A UK government evaluator describing its own remediation. Self-reported and forward-looking. It gives no measured stop times for the new controls.

## Facts

- The pause and its end: "we paused our highest-risk cyber evaluations and committed to strengthening our security before resuming. This week, after completing the first phase of that work, we are now able to resume most evaluation activity." ^f1
- Internet access is off for cyber agents: "We have now disabled internet access for future agentic cyber evaluations". Two layers: "We disable outbound networking from the sandboxes within our cyber ranges and, as a separate layer, we use cloud network controls to independently block outbound networking from the virtual machine host." ^f2
- A live stop path now exists: "we have built a synchronous monitor that uses an LLM to review an agent's activity as an evaluation runs. The monitor looks at the agent's messages, tool calls and its Chain-of-Thought (where available) and can block suspicious actions before they happen and escalate them for human review." For models without reasoning access, an action-only monitor exists, "though we expect this approach to be less effective." ^f3
- Preflight verification: "Adding automated checks before an evaluation begins to confirm that key controls are in place, including that the monitor is enabled and that internet access is disabled." ^f4
- For the highest-risk work: "A synchronous monitor that halts the exercise on a successful escape, validated in advance against historical and synthetic transcripts" and "manual kill-switches". ^f5
- Still in development: "the ability to automatically quarantine an environment when suspicious activity is detected", and a consolidated security platform with "kill-switches for multiple layers of the compute environment". ^f6

## Views

- AISI: "These controls reduce risk, but they do not eliminate it." ^v1
- AISI: the burden of such controls "will fall particularly heavily on smaller and less well-resourced evaluators". ^v2

## Summary

Two months after its incident, AISI describes what it built before restarting most testing:
- internet access disabled for agentic cyber evaluations, enforced at two independent network layers;
- a synchronous LLM monitor that can block actions before execution and escalate to humans, with a weaker action-only variant for models that hide reasoning;
- automated preflight checks that the monitor is on and internet access is off;
- for the riskiest work, monitors that halt on escape, plus manual kill-switches.

Automatic environment quarantine and multi-layer kill-switches across the compute stack are still being built. The post is useful as an evaluator's own list of what "a reliable stop" requires. It also shows that the automatic quarantine step, the one that would close the gap between alert and containment seen in July, was not yet in place on 1 October.

## Key numbers

- None are reported: no stop latencies, monitor recall or false-positive rates.

## Methods and limits

- A description of controls, not a test report. No independent validation is cited.
