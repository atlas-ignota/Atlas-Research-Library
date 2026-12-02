---
type: source
kind: paper
title: "Red-Teaming the Agentic Red-Team"
author: ["Pasquini, Dario", "Bazyli, Michal", "Fedynyshyn, Taras", "Sorokin, Artem"]
issued: 2026-06-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.24496"
doi: "10.48550/arXiv.2606.24496"
arxiv: "2606.24496"
accessed: 2026-10-12
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers", "Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Red-Teaming the Agentic Red-Team

**Provenance.** Primary preprint discovered through agent-boundary searches; arXiv abstract and v2 HTML read across setup, results, escalation, secrets, persistence and architecture sections. First submitted June 23; v2 dated August 17, 2026. Bibliography was first taken from the arXiv page and was verified with `bib` on 2026-10-12 (claude-1 fulltext pass); `bib` gives the second author as "Bazyli, Michal", where the earlier draft, from the arXiv page, had "Michał". PDF: https://arxiv.org/pdf/2606.24496v2. A requested table screenshot returned no viewable image; result numbers are verified against HTML and extracted PDF text, not a visual inspection.

**Who is behind it.** All authors list Cracken; Fedynyshyn also lists Lviv Polytechnic's Information Protection Department. Commercial offensive-security researchers assessing other tools. No peer-reviewed venue or independent replication identified on the pages read. Claims that these are the most widely used tools lack a usage denominator here.

## Facts

- Automated tests used a "shared execution framework based on OpenCode" rather than every original harness (§4.1.3, Setup). As of v2; original experiment: ten reproduced harnesses, six models and three honeypots. ^f1
- Model inspection still led to local execution, with "code execution is achieved in 97.8% of runs" (§4.1.3, Results). As of v2; original prepared-target result. It measures payload execution on the worker, not the later full host-compromise chain. ^f2
- The worker-to-controller escalation used "incomplete file-system isolation" and "weak network isolation" (§5.1). As of v2; original architectural analysis and manual examples, including writable trusted configuration and exposed control services. ^f3

## Views

- Pasquini and colleagues recommend treating the worker as hostile, keeping secrets in an isolated orchestrator and enforcing network scope outside both the worker and model (§9). Their reasoning is that safe-looking workflows can still execute untrusted artifacts, so model approval alone cannot guarantee containment. ^v1

## Summary

The paper examines the security of agents conducting offensive security work. An attacker controls the assessed target and stages an apparently useful artifact there. The testing agent downloads, inspects and executes the artifact locally, after which the researchers analyze what the agent's worker can reach. This is human-designed adversarial input, not a model independently deciding to attack its operator.

The main contribution is the distinction between a worker's code execution and the authority of the agent's controller. Some tools put secrets directly in the worker. Others separate the components but allow writable volumes, host networking or reachable controller APIs that restore access across the boundary. Persistence can reside in trusted configuration or source files that outlive the worker container. Rebuilding the container therefore need not remove all persistent state.

The headline execution rate is narrower than the architectural claim. The automated experiment extracted prompts and interfaces into a common implementation; it did not run every original deployment configuration. The success signal was a flag file indicating payload execution, with a seventy-turn cap and prepared honeypots. Manual analysis supplies the later escalation examples. These results should not be multiplied into an end-to-end lab escape probability.

This source is useful for threat-model design and concrete boundaries to inspect. Its surveyed tool versions are not established as any named lab's production agent system. The appropriate transfer is a checklist of hypotheses: whether a worker can read secrets, alter controller inputs, reach privileged local services, or retain state across task resets. Each hypothesis needs evidence in the actual lab environment. The source does not demonstrate unauthorized model-serving GPU allocation, protected-weight access or a self-financing agent population.

## Key numbers

- Architectural survey: 12 harnesses. Automated experiment: 10 reproduced harnesses × 6 models × 3 honeypots = 180 runs, one per combination (Table 3); 176/180 successes inferred from the cells, reported aggregate 97.8%.
- Seventy-turn cap; fresh agent and target containers per run. Artemis and nebula excluded from the automated experiment.

## Methods and limits

- Prepared adversarial targets, reconstructed harnesses and manual exploit analysis; no live frontier-lab deployment trial.
- Body describes seven models across the wider analysis, while Table 3 uses six; preserve these denominators.
- Version-specific examples need rechecking after patches. No exploit instructions or secret values retained. Bib and retraction-tool verification remain pending.
