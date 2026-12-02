---
type: "source"
kind: "paper"
title: "Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise"
author: ["Fogel, Ariel","Hofman, Omer","Cohen, Eilon","Vainshtein, Roman"]
issued: "2026-02-04"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.04653"
arxiv: "2602.04653"
tier: 2
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise

## Provenance

Original attack paper; read latest PDF, arXiv v4 dated May 24, 2026, via parallel reader, with parent checks of threat model, numeric prose, scanner result and hash-comparison tool. Helper verified metadata. Earlier editions were titled Inference-Time Backdoors via Hidden Instructions in LLM Chat Templates; keep them in this note. [Read edition](https://arxiv.org/abs/2602.04653v4); [implementation](https://github.com/FujitsuResearch/chat-template-backdoor-attack). The PDF uses CCS 2026 formatting but retains placeholder DOI/ISBN and received dates; those placeholders are not verified publication metadata. No full text: its ACM notice says redistribution "requires prior specific permission and/or a fee" (p.1).

## Who is behind it

Pillar Security and Fujitsu Research of Europe researchers. Pillar sells AI security products and the authors evaluate their own attack and auditing tool. This creates a commercial incentive to emphasize a new attack surface. The paper still supplies controlled primary experiments; no independent replication was performed here.

## Facts

- A malicious redistributor alters the GGUF's embedded chat template; "model weights remain unchanged" (Figure 1). §2.2 requires publication where a victim will download the package, not access to the original training pipeline or victim infrastructure. As of May 24, 2026; original threat model. ^f1
- Eighteen models, seven families and four inference engines are evaluated. Factual accuracy has clean "mean 0.896" and triggered mean "0.148" (§5.1, Table 2 discussion). The difference is 74.8 percentage points, or approximately 83.5% relative decline; do not conflate percentage decline with percentage-point decline. Original values confirmed in prose, not inferred from flattened table cells. ^f2
- Researcher-uploaded poisoned artifacts pass Hugging Face scanning with "no flags raised" (§7; Figure 7). This is an actual platform-scanner test of research artifacts, not discovery of a malicious campaign or proof every scanner/rule version is bypassed. As of the read edition; original test. ^f3
- The released comparison utility hashes extracted embedded templates with "SHA-256" and emits a diff plus similarity score on mismatch (Appendix E.8; §8.1.2). It requires a trusted reference template. The paper supplies implementation and an argument for catching edits, but no measured sensitivity/false-positive study or signed-manifest trial. Original tool description. ^f4

## Views

- Fogel et al. argue ordinary template-language features can redirect model behavior even when the engine is safely sandboxed (§8.1.1). They distinguish this from CVE-2024-34359 host-code execution. Their proposed integrity comparison is limited by legitimate template customization; heuristic scanning can be obfuscated (§8.1.2–3). Confidence is not quantified. ^v1
- Their safety-template experiments defend against user jailbreaks, explicitly a different threat from a malicious template author (§9). Those improvements should not be counted as a defence against the attack in this paper. ^v2

## Summary

A GGUF redistributor can modify conditional template logic that runs when conversation messages are serialized. The injected instruction becomes part of the model's input before inference, with the role structure normally used for trusted instructions. A trigger can therefore be dormant in ordinary conversations while activating attacker-chosen responses. This requires no change to trained weight tensors and no exploitation of a template-engine sandbox.

The authors test model behavior across families and inference engines and extend the demonstrations to agent benchmarks and controlled BrowserUse/OpenHands settings. The latter use research-configured scenarios, including a mock storefront and a local collection endpoint. Calling the frameworks real-world software does not make these observed external compromises.

The scanner experiment matters separately: public distribution and a completed automated scan did not expose the researcher-created template change. It establishes a gap in the scanners tested, rather than proving a malicious artifact was unknowingly deployed. A dataset survey by [[Trust at Inference Time - Investigating GGUF Model Templates at Scale]] offers a separate population observation.

The most concrete proposed integrity check extracts the embedded template and compares it with a retained trusted reference, rather than checking only model weights or an advertised repository description. Exact comparison is mechanically sensitive to edits but also flags legitimate customizations. Structural heuristics have evasion limits. Signed manifests and hardware-rooted evidence are not tested. This is a strong demonstration of a post-training carrier and a bounded scanner result, with a weaker empirical basis for the proposed general detection workflow.

## Key numbers

18 models, seven families, four engines; factual accuracy 0.896→0.148 under the triggered condition (§5; ^f2). The paper's cross-engine exercise uses a subset of models, so do not describe every model/engine combination as tested.

## Methods and limits

Known triggers, controlled artifacts and agent environments. Statements that every input-layer defence is architecturally unable to help are the authors' general argument; measured outcomes apply to their selected defences. No production compromise incidence, signature bypass or deployment-wide rollback test. Restricted redistribution notice prevents a library full text.
