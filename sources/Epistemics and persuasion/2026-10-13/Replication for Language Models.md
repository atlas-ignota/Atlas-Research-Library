---
type: source
kind: paper
title: "Replication for Language Models: Problems, Principles, and Best Practice for Political Science"
author: ["Barrie, Christopher", "Palmer, Alexis", "Spirling, Arthur"]
issued: 2024-12-17
publisher: "Author-hosted working paper"
link: "https://arthurspirling.org/documents/BarriePalmerSpirling_TrustMeBro.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Replication for Language Models

**Provenance.** Imported from a dot draft. Read the title page, definitions, task/model design, procedure and main results in the [December 17, 2024 working paper](https://arthurspirling.org/documents/BarriePalmerSpirling_TrustMeBro.pdf). Removed an unrelated PNAS DOI; no correct identifier was established for this edition. Printed page numbers are one above zero-based PDF page indices.

**Who is behind it.** Barrie is identified as an NYU sociology assistant professor, Palmer as a Dartmouth Neukom Fellow, and Spirling as a Princeton politics professor on the title page. Their empirical focus is text annotation and research replication. I did not establish a comprehensive funding or conflict statement. The selected tasks and older model set constrain transfer to present models.

## Facts

- The authors report "eight monthly iterations" as of December 17, 2024 (printed p. 22, Section 5). Original rolling-replication study; this is not the nineteen-month edition later cited elsewhere. ^f1
- Crowdworkers "coded only the static" datasets, whereas models also coded monthly samples (printed pp. 21–22, Sections 4.2.4–4.3). As of the 2024 experiment; original methods. There was no crowdworker comparator for the populism task, whose reference labels came from a prior classifier (pp. 18–19). ^f2

## Views

- Barrie, Palmer and Spirling favor locally versioned models, repeated evaluations and explicit trade-offs between accuracy and repeatability. They reason that unstable labels can change subsequent statistical estimates even when headline classification performance looks good (abstract and Sections 5–6). Their model comparison is task-specific; it supplies no universal open-model superiority result. ^v1

## Summary

This working paper treats language-model annotation as a scientific measurement pipeline whose behaviour must be reproducible. It separates accuracy against a reference from stability across repeated runs and dates. The empirical design revisits manifesto ideology, protest events and populist speech using hosted models and a locally installed Llama model.

Static samples provide a check on repeatability with identical inputs; changing monthly samples examine performance on comparable inputs. Crowdworkers provide a repeated human comparison for the static manifesto and protest tasks. Populism instead uses labels from an earlier fine-tuned classifier as its reference, so apparent agreement there is not direct proof of correspondence to a human-validated construct.

The main results show that useful accuracy can coexist with appreciable variation. Locally installed Llama has very low static-task variance, while hosted workflows experience changing outputs and access failures. These results support preserving and inspecting the whole annotation workflow. They do not establish that locally run models are always more accurate.

Version changes and reruns also complicate attribution: Gemini versions changed during the study, and failed October and November OpenAI annotations were rerun in December. Consequently, temporal differences cannot all be assigned to silent model drift. The dated edition must be kept distinct from later extensions when quoting observation duration or model coverage.

## Key numbers

- Eight monthly iterations: printed p. 22; Fact 1.
- Three task families and three model families: Sections 4.1–4.2, pp. 18–20.
- Static and monthly samples of 1,000 rows per data source: Section 4.3, pp. 21–22; human comparison restricted as in Fact 2.

## Methods and limits

Repeated annotation design with reference-label comparisons and downstream statistical analysis. Reference labels differ in provenance and are not uniformly ground truth. Hosted-version changes, rerun timing and selected tasks limit identification of pure drift and contemporary generalization. I did not rerun the data/code.

## Versions of this work

The [2026 McLoughlin et al. comment](https://www.crockettlab.org/s/McLoughlin_et_al-2026-Nature_Reviews_Psychology.pdf) cites a nineteen-month edition at [BPSReplicationPaper](https://tinyurl.com/BPSReplicationPaper). That newer edition was not independently read; it belongs in this record when checked, rather than in a second source note.
