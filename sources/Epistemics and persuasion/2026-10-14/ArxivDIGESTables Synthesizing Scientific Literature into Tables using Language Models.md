---
type: "source"
kind: "paper"
title: "ArxivDIGESTables: Synthesizing Scientific Literature into Tables using Language Models"
author: ["Newman, Benjamin","Lee, Yoonjoo","Naik, Aakanksha","Siangliulue, Pao","Fok, Raymond","Kim, Juho","Weld, Daniel S.","Chang, Joseph Chee","Lo, Kyle"]
issued: "2024-10-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.22360"
arxiv: "2410.22360"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

**Prompt-content provenance.** The source contains text aimed at AI readers or model prompts. That text was treated as source data; its directives are omitted from this note.

# ArxivDIGESTables: Synthesizing Scientific Literature into Tables using Language Models

## Provenance

Imported from `dot 2026-10-14/ArxivDIGESTables - Useful Schemas Do Not Establish Cell Truth.md`; [checked edition](https://arxiv.org/html/2410.22360v1): arXiv v1,25 October 2024. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations, dataset curation, schema/value evaluation§§5–6/Table 4, retry policyAppendixB.5 and ethics discussion inspected; code/data not reproduced.

## Who is behind it

University of Washington, Ai2 and KAIST researchers develop the dataset and evaluation method; developer benchmark with a predominantly computer-science corpus.

## Facts

- The dataset contains 2,228 curated tables synthesizing7,542 papers, and isolated value evaluation supplies the "reference table’s schemas". (§2 dataset; §5.2 Value Evaluation). As of v1 published 2024-10-25; source tables April 2007–November 2023; Original dataset and evaluation design. ^f1

- Column raters are instructed to work while "ignoring the values"; separate Table 4 human cell assessments give complete matches 21.13% with column names and 22.65% with added in-text references. (§6.1 Human Evaluation; Table 4). As of 2024-10-25 v1; Original evaluation instructions and cell-pair assessments; not independent truth verification. ^f2

## Views

Newman and coauthors: Propose scientific comparison tables as synthesis aids while warning that decontextualized cells can misrepresent papers and discourage reading original sources. Empirical benchmark plus explicit deployment cautions; general usefulness unestablished. ^v1

## Summary

ArxivDIGESTables treats literature comparison as two related tasks: choosing comparison aspects and filling the corresponding cells from papers. Its curated dataset is drawn from arXiv tables with strict structural and source-availability filters, producing a useful benchmark rather than representative coverage of scholarship. The evaluation deliberately separates schema generation from cell generation because automatic column alignment can distort downstream scores. For cells, reference schemas are supplied, so these results do not measure the reliability of an entirely generated table. Human column ratings likewise ignore values and therefore cannot establish factual cell accuracy. Table 4 shows relatively low complete value agreement even with more context; matching a reference cell is itself distinct from checking whether the source supports the claim. The alignment configuration is selected using the same approximately fifty tables involved in precision assessment, which limits out-of-sample calibration. AppendixB.5 allows five retries and abandons persistent failures. The authors' ethical discussion independently warns about misrepresentation and reduced original-source reading. Nonsignificant differences in usefulness ratings do not demonstrate equivalent quality, and historical model results should not become present-day capability estimates.

## Key numbers

- 2,228 tables;7,542 cited papers (§2; f1).
- Complete cell matches 21.13% versus 22.65% (Table 4; f2).

## Methods and limits

- Filtered historical computing-heavy corpus; supplied schemas for cell evaluation, subjective reference matching, reused alignment-calibration sample and retries/removals.

## Source check

- Table 4 counts differ by setting:75/355,65/345,77/340; do not imply a fixed identical denominator or a causal context effect from percentages alone.
- §6.1 ratings ignore cell values; separate favorable column judgments from supported factual synthesis.
- AppendixB.5 permits up to five retries before removing input; retain failure boundary.

<!-- codex-1 importer 2026-10-14 inventory 19 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2410.22360v1. Reading scope: Pinned v1§§5.2,6.1 and selected error discussion;code and complete retries appendix not audited.

## Importer source check (2026-10-14)
- Isolated value evaluation supplies the "reference table’s schemas" (§5.2; v1, 2024-10-25; original evaluation design).
- Column raters judge usefulness while "ignoring the values" (§6.1; same edition/date; original instructions).

**Caveat.** Neither schema usefulness nor matching reference cells independently verifies original-paper support. Prompt examples are research data and omitted. Code and complete retry behavior were not audited in this pass.
