---
type: "source"
kind: "paper"
title: "Right Tool, Wrong Parameters: Defending LLM Agents Against Parameter Poisoning"
author:
  - "Wang, Yao"
  - "Ma, Zehua"
  - "Zhang, Weiming"
  - "Fang, Han"
issued: "2026-11-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.04673"
original: "https://arxiv.org/html/2611.04673v1"
doi: "10.48550/arXiv.2611.04673"
arxiv: "2611.04673"
accessed: "2026-11-05"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas:
  - "AI security and control"
  - "AI infrastructure security"
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Right Tool, Wrong Parameters: Defending LLM Agents Against Parameter Poisoning

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2611.04673v1 [cs.CR] 03 Nov 2026. Source artifacts and independent replication were not audited.

## Who is behind it
The author team evaluates its own AuthorityFlow defense and benchmark; independent artifact execution was outside this import.

## Facts
- AuthorityFlow checks semantic entailment separately from the authority of the source supplying a candidate parameter. Exact excerpt: "supportive yet untrusted" (§3.4 Parameter Authorization Verification). As of 2026-11-05. Original source findings/account. ^f1
- FactAuthBench contains 144 benign–attack pairs. Table 1’s Qwen3.6-27B columns report attack success of 93.06% without defense and 9.03% with AuthorityFlow, benign utility of 90.28% and 82.64%, and attacked-task utility of 27.08% rising to 58.33% with separate purification. Exact excerpt: "144 paired benign–attack cases" (Introduction; Table 1). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Wang, Yao; Ma, Zehua; Zhang, Weiming; Fang, Han: Wang and colleagues identify verifier robustness and inference overhead as practical limitations, and treat automated recovery as future work beyond detecting unauthorized parameter influence. (§6 Limitations). ^v1

## Summary
AuthorityFlow addresses parameter poisoning, where an agent selects the intended tool but obtains an argument from a source that lacks authority for that task. It freezes task-specific authority boundaries, traces prerequisite facts for candidate parameters, and separately checks semantic support and source authorization. FactAuthBench contains 144 paired benign and attack cases. For Qwen 3.6-27 B, Table 1 reports attack success falling from 93.06% without defense to 9.03% with AuthorityFlow, while benign utility falls from 90.28% to 82.64%. Utility under attack is only 27.08%; a separate purification step raises it to 58.33%. Those measures distinguish interception from recovery. Model-based verification, incomplete authority metadata, ambiguous requests and inference overhead remain material limitations, and the experiments do not establish adaptive or deployed-system robustness.

## Key numbers
- FactAuthBench contains 144 benign–attack pairs. Table 1’s Qwen3.6-27B columns report attack success of 93.06% without defense and 9.03% with AuthorityFlow, benign utility of 90.28% and 82.64%, and attacked-task utility of 27.08% rising to 58.33% with separate purification.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.
