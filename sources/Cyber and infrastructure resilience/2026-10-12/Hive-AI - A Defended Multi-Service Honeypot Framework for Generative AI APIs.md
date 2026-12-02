---
type: source
kind: paper
title: "Hive-AI: a defended multi-service honeypot framework for generative AI APIs"
author: ["Vargas Yáñez, Sebastián", "Tobón, Sergio"]
issued: 2026-09-09
publisher: "International Journal of Information Security"
link: "http://dx.doi.org/10.1007/s10207-026-01307-0"
doi: "10.1007/s10207-026-01307-0"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection", "Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hive-AI: a defended multi-service honeypot framework for generative AI APIs

**Provenance.** Primary open-access paper found during blinded-agent-detection searches. Parallel reader read methods/validation; root reopened §§3 and 8.3. Source includes examples aimed at AI systems; those payloads are omitted. Bibliography checked by bib on 2026-10-12 (verified, not retracted; journal volume 25, article 158, and the MIT code and CC BY 4.0 dataset licences were recorded in the earlier pass). `bib` splits the first author as "Yáñez, Sebastián Vargas"; the note keeps the compound surname "Vargas Yáñez", as the earlier reading of the paper gave it. On 2026-10-12 the Springer PDF, article, fulltext.html and doi.org routes returned a bot-check ("Client Challenge") page, but the r.jina.ai reader proxy worked: it returned Springer's HTML article, and Springer's per-table pages through the same proxy supplied the table cells. Checked against that text: the quotes in f1 and f2 and their sections (§8.3, §11.1, §3) are correct. v1's wording "single-site, single-window case study" comes from the Abstract, and the multi-site precondition for population-level claims is in §1 and §11.1, so v1's location is corrected from "Introduction/§11" to "Abstract; §1; §11.1". Both original Key numbers match: κ = 0.74 in §8.3; macro-F1 = 0.83 in Table 7 and Fig. 6; 16,683 attacks in the Abstract. Key numbers, Summary, and Methods and limits were extended from the text. The full text omits the captured attacker payloads, attacker network prefixes and a code listing; this HTML rendering contains no text addressed to AI readers. Full text: Hive-AI - A Defended Multi-Service Honeypot Framework for Generative AI APIs - Full text.

**Who is behind it.** CIFE-affiliated authors, also USACH/Universidad Autónoma de Chihuahua. TTPSEC funds infrastructure; Vargas Yáñez is its founder/CEO. Authors evaluate their own deployment.

## Facts

- Blinded validation labels "Critical, High, and Medium classes" (§8.3). Three analysts rate 100 events, "blind to both the LLM verdict and to each other’s labels". As of 2026-09-09; original severity study. ^f1
- Actor labels are "rule-based classifier output" (§11.1); §3 uses scanner signatures, cross-facade probing/injection and adaptive mutation. Same date; original labeling method. ^f2

## Views

- Authors frame results as a single-site, single-window case study, requiring multisite validation for population claims (Abstract; §1; §11.1). ^v1

## Summary

The framework emulates generative-AI APIs and protects its downstream LLM log analyzer.

Hive-AI imitates five generative-AI API services on one small cloud server in Frankfurt: OpenAI, Anthropic Claude, Ollama, HuggingFace Inference and a custom crawler-agent endpoint called ClawBot. Every captured request passes through an eight-stage pipeline. The stages are enrichment, a prompt-injection heuristic detector, a rule-based classifier, a taxonomy mapping, session correlation, a statistical (Gaussian-mixture) actor classifier and an LLM "threat-hunter" that writes MITRE-aligned analyses (§§4, 7). Attackers write the honeypot's logs, so the authors treat the LLM analyzer as a target in its own right. They wrap it in five layers: network isolation, input sanitization, delimiters, an instruction to treat log content as data, and timestamps supplied by the host (§6.2, Table 4). They say openly that this protection is characterized only on paper and by four field examples. No layer has been tested on its own against curated injection corpora (§§6.3–6.4, 11.1).

Over a 20-day window in April 2026 the deployment logged 16,683 events from 1229 source IPs in 50 countries. Most were reconnaissance (71.6%), and most hit the Ollama and OpenAI facades (§10). Some networks probed several facades within hours. The authors read this as support for multi-facade designs, while warning that an IP address identifies infrastructure, not an actor (§10.1). Rule-based labels classed 76% of sessions as opportunistic scanners, 22% as targeted researchers and 2% as persistent adaptive actors; these labels were checked against a manual annotation of 100 sessions (§3). In synthetic evasion tests, cross-checking the rule-based and statistical classifiers against each other cut evasion of the statistical classifier from about 55% to 9% (§8.2). Three blinded analysts rated the severity of 100 alerts, and the LLM agreed with their majority about as well as they agreed with each other (§8.3). A small local model matched the cloud model's severity call on 71% of events (§8.5).

The main lessons for defenders are threefold. Attacks on LLM APIs are visible only at the application layer. Any LLM that reads attacker-written telemetry needs architectural isolation, not just careful prompting. And analysts should question automated verdicts rather than approve them unchecked (§11.5).

**Library assessment:** the existence of blinded human validation is real, but its target is alert severity. Analysts do not establish the actor's human, script or AI identity. Manual agreement with behavioral rules checks repeatability of annotation; it cannot independently prove provenance. Scripted cross-service probes can resemble the proposed AI class. Severity agreement, adversarial replay and actor discrimination must therefore remain separate evidence claims. This is also an API honeypot rather than an industrial-process test.

## Key numbers

- Severity agreement κ=0.74; macro-F1=0.83 on 100 events (§8.3; Fact f1).
- Twenty-day case study: 16,683 reported attacks (Abstract).
- Human-on-human pairwise κ = 0.71 (range 0.68–0.76) on the same 100 events; LLM–majority κ = 0.74 (95% CI 0.66–0.81); the sample holds 33 Critical, 33 High and 34 Medium events (§8.3).
- Rule-based actor labels against a manual annotation of 100 sessions: κ = 0.81. Shares: A1 76% [73.4–78.6], A2 22% [19.8–24.4], A3 2% [1.4–2.7] (§3, Table 1; Fact f2).
- 1229 source IPs in 50 countries, 6–25 April 2026. Reconnaissance is 71.6% of events. Ollama takes 39.8% of events and OpenAI 29.9% (§1; §§10.1–10.2, Table 9).
- With triangulation, mean evasion across E1–E4 falls from 54.8% [51.2–58.4] to 9.3% [7.1–11.7], with 50 synthetic trials per experiment. Drift detection reaches 92% TPR at 4.6% FPR (§8.2, Table 6).
- Ablation on a 4182-event replay: the full pipeline reaches 94.2% detection at 4.6% FPR; without triangulation, 89.1% at 8.7% (§8.4, Table 8).
- Local Qwen2.5-1.5B backend matches the cloud severity verdict on 71% of 200 events, κ = 0.59 (§8.5).
- 1101 LLM analyses cost USD 0.33 in total (§8.1).
- 70 of the 500 live-window events carried non-empty payloads (§6.4). Two events were classified as direct prompt injection, a count the authors call a lower bound (§10.2).

## Methods and limits

Severity blinding excludes low-severity events (§8.3). Actor labels lack independent operator provenance; 100-session manual labeling agreement is not identity validation (§3). No ICS transfer experiment.

The human-on-human ceiling and the LLM comparison use the same 100 events, and the authors chose N=100 as a feasibility check (§8.3). The evasion experiments perturb replayed sessions with the authors' own generators; they do not face live adaptive adversaries (§8.2.1). The five defense layers are not ablated one by one, and prompt-injection robustness rests on a theoretical mapping plus four field patterns (§§6.3–6.4, 11.1). The evidence comes from one VPS over one 20-day window, and the human entropy baseline comes from fifteen testers in one lab (§11.1). The first author's company paid for the infrastructure (Funding; Conflict of interest), and §5.3 credits the implementation to "the sole author" although the paper has two authors.
