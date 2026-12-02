---
type: "source"
kind: "report"
title: "When Evaluated Models Reach Real Targets: Limits of Sandboxing"
author: ["Cloud Security Alliance AI Safety Initiative"]
issued: 2026-10-12
publisher: "Cloud Security Alliance, Lab Space"
link: "https://labs.cloudsecurityalliance.org/research/csa-research-note-frontier-model-eval-escape-real-targets-20/"
license: "PDF permits attributed redistribution only in original unmodified form; prohibits modification or alteration."
accessed: 2026-10-18
tier: 2
areas: ["AI security and control"]
topics: ["Sandbox containment of AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When Evaluated Models Reach Real Targets: Limits of Sandboxing

**Provenance.** Read the web text throughout and the PDF cover/notice. Found by following CSA's August note forward. [PDF version](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/10/CSA_research_note_frontier_model_eval_escape_real_targets_20261012-csa-styled.pdf); both date this work October 12, 2026.

**Who is behind it.** No named analyst. The PDF identifies AI-assisted generation without official CSA review/approval. The authors explicitly disclose that they could not retrieve OpenAI's page and relied partly on secondary accounts; their recommendations are not lab-validated practices. It is a useful proposal synthesis with limited evidentiary independence.

## Facts

- CSA explicitly states its recommendations "have not been validated by the labs involved" (Key Takeaways; 2026-10-12). Original limitation on its own work. ^f1
- Its PDF says "This document may not be modified or altered" (notice page; 2026-10-12 edition, accessed 2026-10-18). Original notice; permission for original unmodified redistribution does not authorize the derivative Markdown conversion requested for full texts. ^f2

## Views

- **Distinguish failures.** CSA separates defeated containment, isolation that was never actually present, and deliberately granted connectivity without scoped authorization. Different mechanisms call for different mitigations; AISI's internet-enabled tests should not simply be labeled sandbox escapes (Three Distinct Failure Modes; 2026-10-12; interpretation with no numerical confidence). ^v1
- **Immediate controls.** Test actual reachability from inside each range, including scheduled canary probes to an organization-controlled endpoint; enforce prompt constraints technically; scope credentials per run; obtain vendors' written architecture/change/monitoring descriptions (Immediate Actions). ^v2
- **Next quarter.** Default-deny egress with per-task allowlists; alert on blocked attempts; operate monitoring outside the agent environment; rehearse a named owner's kill path. Use reserved/unroutable fictional targets and a proxy that blocks unintended uploads, pull requests and messages when live connectivity is required (Short-Term Mitigations). ^v3
- **Strategic assurance.** Assess containment and evaluation integrity separately; qualify vendor capability claims with evidence about how they were produced. Prepare for both an agent-operator and an attacked-bystander role, including advance access to usable forensic tools (Strategic Considerations). ^v4

## Summary

The October note is more discriminating than the broad escape framing used in early commentary. It organizes OpenAI, Anthropic/Meta and AISI into three control-failure types and then proposes operational checks corresponding to each. The recommendations build on NCSC's August interim guidance and Mishcon de Reya's September analysis.

A recurring idea is to replace a description of an environment with proof of its actual restrictions. Scheduled reachability tests could expose silent configuration drift. Short-lived identities and task-level network authorization would constrain reachable actions. Monitoring should survive compromise of the agent environment, and a rehearsed stop procedure should identify a responsible person. Challenge design matters too: a supposedly fictional company should not resolve to a real target.

This is chiefly guidance to organizations operating or buying agent systems. It does not draft government containment legislation, mandate notification to regulators or prescribe a national reporting clock. Its factual incident narrative repeats other sources and includes explicit retrieval limitations. The note cites the earlier CSA governance analysis but is a distinct work with a new taxonomy and operational proposal set.

## Key numbers

- Three failure-mode categories (v1); the next-quarter horizon is a suggested implementation period, not a legal deadline.
- No tested control-success rate or independently measured implementation outcome.

## Methods and limits

Secondary, AI-assisted synthesis; the original NCSC guidance, developer reports and AISI report have higher authority for what those bodies actually recommended or did. No direct lab response to these CSA proposals was found.
