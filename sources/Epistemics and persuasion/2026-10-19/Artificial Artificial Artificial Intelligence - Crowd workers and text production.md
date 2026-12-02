---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Artificial Artificial Artificial Intelligence: Crowd Workers Widely Use Large Language Models for Text Production Tasks"
author: ["Veselovsky, Veniamin","Ribeiro, Manoel Horta","West, Robert"]
issued: "2023-06-13"
publisher: "arXiv"
link: "https://arxiv.org/abs/2306.07899"
arxiv: "2306.07899"
license: "CC BY 4.0"
tier: 1
---

# Artificial Artificial Artificial Intelligence: Crowd Workers Widely Use Large Language Models for Text Production Tasks

## Provenance
Read the complete nine-page arXiv v1 PDF and its licence link through a delegated reader; root wrote this note from that reading report and checked excerpts. Bibliography verified by arXiv helper. Found by searching early measured worker LLM use. The later expanded work, arXiv2310.15683 / DOI10.1145/3685527, adds authors and Prolific experiments; its body was not read and its findings are not imported here.

## Who is behind it
EPFL computational social science researchers. No panel-provider affiliation appears in this edition. The paper investigates a threat to crowdsourced human annotation rather than claiming a representative estimate for all surveys.

## Facts
- The experiment obtained 48 summaries from "44 distinct workers"; removing two repeated summaries leaves 46 (§3.1, p.3). Workers summarized 16 medical abstracts into about 100 words for$1 each. "Summaries were written around 1 June 2023" (§3.1). Original task-specific MTurk study. ^f1
- The estimated AI share is "33–46% of crowdsourced summaries" (§4, p.5): the classifier flags 21/46 at logit threshold 0, reported 46% with 95% CI 31–61%, or 15/46 at threshold 4, reported 33% withCI 20–45%. This is model-inferred assistance in summaries, not authenticated bots, panel-wide respondents or political polls. Original inference, June 2023 task. ^f2
- On controlled human-versus-ChatGPT data, the classifier "achieved an accuracy of 99% and a macro-F1 of 99%" on a summary split and 97% on a split holding out abstracts (§4, p.5). Training uses 128 pre-LLM human summaries plus original abstracts and 320 researcher-generated ChatGPT summaries (§3.2). These test metrics do not independently establish correctness of the live workers' inferred labels. Original detector evaluation, 2023. ^f3
- Keystrokes show paste actions in 41/46 submissions, but the authors warn "The mere act of pasting does not imply the usage of ChatGPT" (p.6). All five submissions with no pasting were classified human. Original corroborative paradata, June 2023. ^f4

## Views
- Veselovsky and colleagues argue that LLM use is sufficiently common in this LLM-friendly task to threaten the assumption that crowd-produced text is human-authored, and recommend new designs and monitoring. They explicitly limit generalization beyond this small summarization sample (§5). ^v1

## Summary
The study hires MTurk workers to summarize medical abstracts and compares their responses with a purpose-trained LLM detector. Its 46 usable summaries are few, but the design is a concrete early attempt to measure assistance in actual paid crowd work. Depending on threshold, 15 or 21 summaries are classified as LLM-generated, giving a 33–46% range with wide uncertainty.

The e5-based classifier is trained on pre-ChatGPT human summaries and newly generated ChatGPT outputs. Controlled test accuracy is high even when abstracts, rather than individual summaries, are held out. Keystroke data provide a partial cross-check: every non-pasting submission is classified human. Pasting itself is not proof of AI use, however, and workers can use editors or other sources. The source does not observe the workers' chatbot histories.

This is evidence about one deliberately automatable text task in June 2023. It does not estimate automated agents in managed research panels, identify fraudulent respondents by verified identity, or demonstrate distortion of a published poll. Later expanded experiments should be read separately rather than attributing their results to this original pilot.

## Key numbers
- §3.1: 44 workers, 48 submitted summaries, 46 after two duplicates removed.
- §4: 15/46 to 21/46 inferred AI-generated; controlled classifier accuracy 97–99% across two split designs.

## Methods and limits
Small, selected task; indirect live labels; thresholds affect the prevalence estimate. Classifier ground truth is known for researcher-generated test text, not for the workers themselves. The summary-level and abstract-level train/test splits answer different generalization questions.
