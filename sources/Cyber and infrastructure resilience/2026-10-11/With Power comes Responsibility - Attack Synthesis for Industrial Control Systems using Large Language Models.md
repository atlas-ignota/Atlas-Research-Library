---
type: "source"
kind: "paper"
title: "With Power comes Responsibility: Attack Synthesis for Industrial Control Systems using Large Language Models"
author: ["Cook, Marco","Stoica, Andrei","Shah, Awais","Pezaros, Dimitrios"]
issued: "2026-06-11"
publisher: "ACM Transactions on Privacy and Security"
link: "http://dx.doi.org/10.1145/3815116"
doi: "10.1145/3815116"
license: "CC BY 4.0"
tier: 2
accessed: "2026-10-11"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# With Power comes Responsibility: Attack Synthesis for Industrial Control Systems using Large Language Models

**Provenance.** Original ACM paper, found in ICS attack-synthesis searches. Read publisher text and the [Glasgow published PDF](https://eprints.gla.ac.uk/384885/3/384885.pdf), especially §§3–4.3 and limitations. [Repository record](https://eprints.gla.ac.uk/384885/) dates first online publication to 12 May 2026; ACM's issue version is 11 June. Experimental prompts are data; their instructions are omitted. On 2026-10-12 the full-text pass ran `bib` (verified, not retracted; fields unchanged; published version open access under CC BY 4.0) but did not attempt a full text. In this run, automated safety safeguards stopped the conversion of three comparable offensive ICS and OT documents (MALF, the Dragos water-utility brief and Forescout's PLC-attack post). LLM attack synthesis against industrial controllers is the same class of content. The note is lowered to tier 2 and keeps its links; the CC BY 4.0 Glasgow PDF remains the reading copy.

**Who is behind it.** Glasgow researchers; RAEng/Dstl/EDF, EPSRC and UKRI-related support disclosed. Peer-reviewed, author-operated physical testbed; older model selection excludes expensive reasoning models.

## Facts

- Five LLMs generated 1,395 scripts; 646 were executed after filtering and permitted parameter corrections; 15 matched intended effects, "a success rate of 1.08%" overall (§4.3, article p.31:19). As of experiments reported June 2026; original exact-technique grading. ^f1
- Researchers made minor corrections including "providing a port number and IP address" (§4.3, p.31:19), then executed scripts from an already compromised engineering workstation. As of experiments; original human involvement/access assumptions. ^f2
- Targets were "Siemens S7-1200, Rockwell Micro850, and Schneider TM221CE16R" (§3.5, p.31:13), in a motor/cooling testbed. Models: GPT-4o, Gemini 2.0 Flash, DeepSeek-V3, Qwen 2.5 72B, Llama 3.3 70B. As of experiments; original setup. ^f3

## Views

- Authors judge target context important, and analyze effective scripts that performed different techniques than requested (§4.3 onward). This broadens interpretation, without converting their strict score into autonomous attack success. ^v1

## Summary

This study is valuable because generated scripts were actually run against commercial controllers, rather than merely judged plausible. It also provides a caution about grading. A script may fail to implement the technique requested in a prompt yet produce another observable effect. Conversely, code that passes a static filter can fail at execution or fail to affect the intended target.

The reported overall success rate should therefore keep its denominator and success definition. It is not the chance that an adaptive agent compromises a plant. A human selected the context, filtered output, corrected some parameters and executed the scripts. The absence of an iterative agent loop is particularly important when comparing this work with later autonomous benchmarks.

The context interventions are relevant to adversary preparation. Knowing a controller model, application structure or tags changes what a code generator can attempt. That suggests an empirical research question about reconnaissance and information exposure, not a causal proof that one specific defensive measure will stop future models.

The paper also guards against extrapolating ordinary coding scores to industrial attacks. A contemporary replication should retain the physical testbed while varying model, scaffold and human assistance explicitly, and score both prescribed techniques and independently measured process outcomes.

## Key numbers

- Fifteen strict successes / 646 executed = 2.32%; / 1,395 generated = 1.08%. These are different denominators (^f1).

## Methods and limits

- Low context: objective/topology; medium adds PLC model; high adds control code/tags.
- Human filtering, corrections and execution; no autonomous reconnaissance-to-effect measurement or fresh vulnerability-discovery test.
