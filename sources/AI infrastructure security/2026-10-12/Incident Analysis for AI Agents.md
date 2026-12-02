---
type: source
kind: paper
title: "Incident Analysis for AI Agents"
author: ["Ezell, Carson","Roberts-Gaal, Xavier","Chan, Alan"]
issued: 2025-08-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.14231"
arxiv: "2508.14231"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident Analysis for AI Agents

**Provenance.** Agent reading subagent read HTML §§3–4.3 and PDF title page; found through agent incident-analysis research. Bibliographic fields verified against arXiv on 2026-10-12 (title, authors, 2025-08-19 date and arXiv ID unchanged; link now the arXiv abs URL as returned). On 2026-10-12 the full-text pass checked f1, f2 and v1 against the 16-page arXiv v1 PDF. The f1 and f2 quotes match; PDF page numbers were added (f1 p. 7, f2 p. 8). v1 was corrected: §3.2 recommends reporting the "exact AI model and system version involved" and non-sensitive runtime details (temperature, random seeds) to aggregate incidents and enable reconstruction, not "to distinguish incident causes", and scaffolding appears there via change logs; pages were added to v1 (§3.2 p. 7; §4.3 pp. 9–10). The Summary, Key numbers and Methods and limits were expanded from the paper. Full text: Incident Analysis for AI Agents - Full text.

**Who is behind it.** Harvard and Centre for the Governance of AI researchers. Systems-safety proposal with public incident illustrations, not a capture benchmark.

## Facts

- Model inputs alone are insufficient under the proposed logging scheme: "complete records of inputs and outputs from both the model and other system components" (§3.1, p. 7). August 2025; original proposed inventory, not measured adoption. ^f1
- Tool-state collection spans "before, during, and after the interaction with the agent" (§3.3, p. 8). Same version; original proposed inventory. ^f2

## Views

- Ezell, Roberts-Gaal and Chan recommend that incident reports give the "exact AI model and system version involved" and "Non-sensitive runtime details (e.g., temperature, random seeds)", and that developers keep change logs that cover "Changes in scaffolding code or other system components", so that incidents can be aggregated and reconstructed (§3.2, p. 7). Confidence unstated; they acknowledge proprietary access and retention obstacles (§4.3, pp. 9–10). ^v1

## Summary

The authors adapt incident-analysis methods to interactions among models, scaffolding and tools. Transcript-only evidence can miss transformations and external state. Library inference: model upgrades or rollback can make reconstruction harder unless versions and contemporaneous tool state were retained.

In more detail, the paper borrows from human-factors methods in safety-critical fields such as aviation (HFACS) and treats an agent incident as the end of a causal chain. It names three kinds of factor. System factors are fixed design and development choices: training and feedback data, learning methods, the system prompt and scaffolding. Contextual factors are features of the deployment: how the task is defined, which tools are available and how they behave, and the quality and security of the information the agent sees. Cognitive errors are observable failures of observation, understanding, decision-making or action execution; the authors say this is an analytic label and does not imply human-like minds. Each kind of factor calls for different information, and Table 1 maps 18 items in three groups to the factors they help test. The groups are activity logs (prompts, external inputs, scaffolding logs, reasoning traces, outputs, metadata), system documentation and access (docs, change logs, artifacts, configuration, model access) and tool information (identity, version, permissions, access requirements, personalization data, state, errors). For each group the paper separates what an incident report should carry by default from what developers and deployers should keep and hand to investigators on request. Developers should by default store complete input and output records for the model and every other component, with timestamps and identifiers. They should keep change logs for each model version and record tool state before, during and after the agent's interaction. Retention periods should be extended in higher-risk settings. A case study of EchoLeak (CVE-2025-32711), a prompt-injection flaw in Microsoft 365 Copilot, shows how little public advisories reveal. A comparison table finds that civil-society incident databases lack causal data, developer-held data is siloed and unaccountable, and regulator-led reporting such as under the EU AI Act is still emerging. Stated limitations include an incomplete factor list, immature science of agent cognition, no secure reporting infrastructure, privacy and legal limits, short or zero data retention and reliance on voluntary adoption.

## Key numbers

- No collection latency, evidence-loss rate or reconstruction accuracy reported.
- Three categories of causal factor and three categories of information (Abstract, p. 1; §3, p. 6); four system-factor categories (§2.1, p. 3) and four cognitive functions (§2.3, p. 5).
- Table 1 maps 18 information items (7 activity-log, 4 system documentation and access, 7 tool-related) to the three factor categories (p. 6).
- Retention example cited: Anthropic stores inputs and outputs "for 30 days by default, for up to two years for detected violations of usage policies" (§3.1, p. 7).

## Methods and limits

Conceptual framework illustrated with EchoLeak; underlying incident report was not reread here. Cognition remains uncertain; logs do not prove internal intent. arXiv preprint (v1, 16 pages); the recommendations are not tested on real incident data, and the EchoLeak analysis uses public information only (§4.1, pp. 8–9). The authors note their factor list is not exhaustive and omits domain-specific causes (§4.3, p. 9; Table 3, p. 12).
