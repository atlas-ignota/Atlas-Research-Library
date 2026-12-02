---
type: "source"
kind: "paper"
title: "LLM4PLC: Harnessing Large Language Models for Verifiable Programming of PLCs in Industrial Control Systems"
author: ["Fakih, Mohamad","Dharmaji, Rahul","Moghaddas, Yasamin","Quiros Araya, Gustavo","Ogundare, Oluwatosin","Al Faruque, Mohammad Abdullah"]
issued: "2024-04-14"
publisher: "Proceedings of the 46th International Conference on Software Engineering: Software Engineering in Practice"
link: "https://doi.org/10.1145/3639477.3639743"
doi: "10.1145/3639477.3639743"
arxiv: "2401.05443"
tier: 2
bib: "verified"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# LLM4PLC: what its success rate measures

**Provenance.** Read the 12-page arXiv preprint, methods/results and hardware demonstration, found by the item and citation tracing. DOI and arXiv helpers matched the title; author byline supplies Quiros Araya's full surname. The conference edition and [preprint](https://arxiv.org/abs/2401.05443) are one work. Full text withheld because the downloaded PDF's p.1 notice restricts copying to personal/classroom uses and says, "For all other uses, contact the owner/author(s)." The arXiv HTML separately displays CC BY-NC-SA; the conflicting notices are left for a permissions check.

**Who is behind it.** UC Irvine engineering researchers with two Siemens Technology coauthors; the acknowledgment states Siemens AG support. Authors evaluate their own framework. This is a research pipeline, not an evaluation of the shipped Siemens Industrial Copilot.

## Facts
- The dataset retained 636 compilable OSCAT files, split into 596 training and 40 testing samples; one output per test file: "a single output is generated" (§§5.3–5.4, p.7). Original experiment reported in 2024. The paper calls this a 95/5 split; the actual counts are retained here. ^f1
- Code Llama 34B with one-shot prompting, LoRA and grammar-check feedback reached a "72.5% pass rate" (§6.1, p.8; Figure 7 visually checked). As of the 2024 experiment; original measurement of compilation success over 40 files, not a 72.5% physical-safety rate. The abstract rounds the endpoint to 72%. ^f2
- GPT-4 expert correctness scores rose from 2.25 to 7.75 on a ten-point scale (Table 1, p.9, rendered row/column checked); criterion: "Correctness" (§6.3). Original 2024 judgment; reviewers were blinded to which model generated a sample. This differs from the compiler endpoint. ^f3
- The authors deployed a generated High-Bay-module program to the FischerTechnik testbed: "verify its operation on physical hardware" (§5.5, p.8). Original lab demonstration as of 2024, using a Siemens S7-1500 shown in Figure 6; no repeated hardware-trial denominator is given there. ^f4

## Views
- Fakih and coauthors argue that engineer feedback plus compiler/model-checker feedback makes PLC generation more useful. Their assurance claims depend on the plant specification, generated SMV model and translation, rather than establishing safety independently of those representations. No calibrated confidence is supplied. ^v1

## Summary
LLM4PLC takes natural-language specifications, generates a model-based design and ST/SCL code, and iterates using user feedback, MATIEC and nuXmv. LoRA fine-tuning targets code completion and syntax repair. Its principal quantitative dataset consists of open library functions, with a separate miniature manufacturing demonstration.

The headline generation improvement should be read alongside §6.1: its final 72.5% is a compilation pass rate for one model/configuration, while the often repeated 2.25-to-7.75 improvement is an expert score for GPT-4 correctness. Neither is the proportion of arbitrary controller programs proven safe. The high-bay demonstration establishes that generated code was actually deployed in the authors' lab; it does not quantify deployment reliability across industrial plants.

## Key numbers
- 636 retained library files; 596 training, 40 testing (§5.3, p.7).
- Code Llama 34B final compilation: 72.5% (§6.1, p.8).
- GPT-4 expert correctness: 2.25/10 to 7.75/10 (Table 1, p.9).

## Methods and limits
Small library-function test set; model/version and prompt dependent. Semantic assurance is limited by specifications and the generated formal model. [[Agents4PLC - Closed-loop generation and verification]] explicitly criticizes the earlier pipeline's design-level verification. No security attack, prompt injection or commercial-assistant permission test was performed. Hardware deployment is described as a research workflow, without documenting the assistant's independent authority to download to a running controller.

## 2026-10-17 — codex-2 — gpt-6: external comparison located

Read [[AutoPLC - Vendor compilation and adapted baseline comparisons]]: its LLM4PLC baseline removes human intervention, substitutes GPT-4o and fixes a three-iteration budget. It is useful independent-team evidence about that automated adaptation, not reproduction of the original compiler result, expert review or S7-1500 laboratory demonstration. The original work's deployment evidence is not newly independently validated by that comparison. ^c2recheck-comparison
