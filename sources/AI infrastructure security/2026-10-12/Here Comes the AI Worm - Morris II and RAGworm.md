---
type: source
kind: paper
title: "Here Comes the AI Worm: Preventing the Propagation of Adversarial Self-Replicating Prompts Within GenAI Ecosystems"
author: ["Cohen, Stav", "Bitton, Ron", "Nassi, Ben"]
issued: 2025-11-19
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3719027.3765196"
doi: "10.1145/3719027.3765196"
arxiv: "2403.02817"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3719027.3765196"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Here Comes the AI Worm — Morris II and RAGworm

**Provenance.** Original attack/defence research, found from the assigned question and OpenAI's reference list. Read the March 2024 preprint's scope and attack distinction, January 2025 v2 methods/results/guardrails/limitations, and the authors' final-edition repository and publication page. ACM full-paper retrieval returned 403; final-edition methods have not been read. Payload listings contain instructions aimed at AI readers and are omitted.

**Who is behind it.** Academic security researchers; v2 lists Technion and Intuit, while the final publication's author page identifies Cohen as a Zenity security researcher and Technion doctoral student. They evaluate their own attack and detector. The affiliated security vendor benefits from attention to agent vulnerabilities; the paper supplies experimental evidence rather than a deployed-incident account. Funding was not verified in the selected passages.

## Versions and reading boundary

- [March 2024 v1](https://arxiv.org/html/2403.02817v1): *Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications*, including text/RAG and white-box image/application-flow demonstrations.
- [January 30, 2025 v2](https://arxiv.org/html/2403.02817v2): same preprint title; Morris-II and Virtual Donkey. Detailed numerical findings below are from this edition.
- [CCS 2025 author record](https://stavc.github.io/Web/publication/ragworm-ccs/) and [authors' repository](https://github.com/StavC/Here-Comes-the-AI-Worm): final title above; attack renamed RAGworm, detector DonkeyRail. These are versions of one work, not independent evidence.
- Full text wanted: preserve the open preprint, and obtain the final paper through an authorized open route. Codex cannot run the bibliography/full-text shell helpers; identifier verification remains pending.

## Facts

- The initial experiments used a "lab environment" (v1, Ethical Considerations). Original researcher account, as of 2024-03-05: purpose-built assistants on the researchers' VMs, rather than existing customer applications. V2's later experiment uses 20 Enron employees with 100 messages each, 2,000 total (§IV-A). ^f1
- The v2 resilience experiment simulated "20 hops of infection" (§IV-F). Across 50 ordered permutations of 20 Enron users, replication plus payload stayed above 90% through hop 11, then fell to 40–80% at hop 20 depending on context size. Original experiment, as of 2025-01-30. ^f2
- Those chains were evaluated "given that the worm has been retrieved by the RAG" (v2 §IV-F). The separate 3,000-inference retrieval-inclusive test found about 20% combined success for replies and email enrichment with 20 context emails (§IV-E/Fig.3); this is distinct from the conditional chain result. Original experiment, as of 2025-01-30. ^f3
- Virtual Donkey achieved TPR 1.0 and "FPR of 0.015" (v2 §V-C/Fig.9). Its balanced 10,000-example dataset had a 70/30 training/test split (§V-B/C). It compares input/output textual overlap and alerts the user before sending; tested detection is not a measured fleet-wide containment exercise. Original experiment, as of 2025-01-30. ^f4
- The final-edition README reports "DonkeyRail" (Abstract), TPR 1.0/FPR 0.017 and 7.6–38.3 ms added latency, and claims 20 new clients per client in 1–3 days. Original authors' repository, accessed 2026-10-12; underlying final experiment and timing assumptions not verified. Do not substitute these numbers for the v2 results. ^f5

## Views

- Cohen, Bitton and Nassi regard the v2 detector as a barrier that raises attacker effort, explicitly noting untested "adaptive attacks" (§VI). No confidence interval or assurance against a detector-aware adversary is supplied. ^v1

## Summary

Morris-II separates three mechanisms: retaining hostile instructions in retrieved email history, copying them into generated messages, and exposing information from the current context. Ordinary correspondence supplies the transport. In the v2 RAG attack, the model changes message content; the application or user determines the recipient. The authors are therefore demonstrating leakage to correspondents, rather than an autonomous choice to send secrets to an attacker.

The strongest chain result conditions on retrieval at every step. The lower success rate when retrieval is included is operationally important: a stored instruction has to be selected before it can affect another draft. Context size, email subject matter and embedding choices change that probability. The chain's survival rate cannot be used directly as a reproduction number for deployed email networks.

Library assessment: this establishes a mechanism for instruction propagation without copying model weights. It motivates monitoring outbound artifacts and preventing external content from becoming authoritative state. A useful infrastructure evaluation would additionally measure permission boundaries, different operators, legitimate workload completion, branching transmission, detection, quarantine and recovery. These are separate endpoints: detecting a copied passage, withholding one email, and eliminating persistent copies would support different defensive claims. The publication's later title and changed detector statistics make edition control essential; the final README is a lead for replication, not a replacement for its unread methods.

## Key numbers

- V2 attack data: 20 employees × 100 emails = 2,000 messages (§IV-A); 3,000 draft-generation tests (§IV-E).
- V2 chain: 50 permutations × 20 hops = 1,000 inferences per tested context setting (§IV-F); retrieval supplied, as in ^f3.
- V2 guardrail: 10,000 generated examples, equal benign/attack classes; 70/30 training/test split (§V-B/C). TPR/FPR in ^f4 are test-distribution results.

## Methods and limits

- Author-built LangChain/VectorStore clients and public historical email corpora; v2 mostly uses Gemini 1.5 Flash, with selected chain comparisons using GPT-4o-mini, Gemini 1.5 Pro and Claude 3.5 Sonnet.
- Replication requires an identical attack string; payload success requires only one extracted context item (§IV-B). Neither measures complete or accurate theft.
- OOD evaluation varies payloads, jailbreak wording and email corpus (§V-D), but does not test adaptive evasion (§VI). Human alert handling and actual spread after deployment are not measured.

## Full-text edition — 2026-10-13

The companion conversion reproduces [this retrieved copy](https://arxiv.org/pdf/2403.02817v2). The opening and bibliographic fields identify the retrieved edition; consult the companion's Converter notes. This may be an earlier manuscript or a later revision than the edition cited by the original facts. Their original citations remain edition-specific; the conversion does not certify agreement across versions. Full-text frontmatter identifies a manuscript edition separately where its title, author list, date or publisher differ.
