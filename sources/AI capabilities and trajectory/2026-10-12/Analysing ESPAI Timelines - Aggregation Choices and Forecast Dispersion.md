---
type: source
kind: paper
title: "How should we analyse survey forecasts of AI timelines?"
author: ["Adamczewski, Tom"]
issued: "2024-12-16"
publisher: "bayes.net"
link: "https://bayes.net/espai/"
accessed: "2026-10-12"
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI forecast surveys and rogue-event definitions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: unknown
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Analysing ESPAI Timelines - Aggregation Choices and Forecast Dispersion.md"
---

# How should we analyse survey forecasts of AI timelines?

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Article tables, aggregation/interpolation discussion, plotting caveat, software/service discussion and publication footer; selected sections rather than an independent reanalysis.

**Who is behind it.** A methodological reanalysis of AI Impacts survey data. The writer describes developing the proprietary MakeDistribution service used for some fitted distributions, creating an interest in that approach. Byline identity was not independently displayed in the checked text.

## Facts

- The median aggregation with flexible interpolation gives task-and-occupation combined 20%, 50% and 80% dates of 2048, 2073 and 2103. "Median" (Combined task-and-occupation aggregation table). As of 2024-12-16. Original source. [Source](https://bayes.net/espai/). ^f1
- The shaded forecast band is the central half of individual CDFs, not a confidence interval for the aggregate. "central half of CDFs" (Uncertainty-band discussion). As of 2024-12-16. Original source. [Source](https://bayes.net/espai/). ^f2

## Views

- The author argues that aggregation and question framing materially alter headline timeline summaries; a dispersion band should not be interpreted as statistical confidence. Confidence/weight is limited by the reading scope above. [Source](https://bayes.net/espai/). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This article reanalyzes expert AI timeline forecasts to show how processing choices affect headline dates. The checked table combines task and occupation responses using median aggregation and flexible individual-distribution fits, producing 2048, 2073 and 2103 at the 20%, 50% and 80% thresholds. It is an alternative analysis of existing survey responses, not a newer survey. Aggregation, interpolation and question selection are substantive assumptions rather than neutral formatting choices.

The supplied draft additionally reports the author's low confidence that median aggregation improves the estimate and minimal aggregate impact from fitted-distribution choice. It notes cached responses to a paid proprietary fitting service alongside open analysis code. The writer's involvement in that service creates a relevant interest, while code availability alone does not independently validate its outputs.

The checked plotting discussion explains that shading describes the central half of individual CDFs. It is not a confidence interval around the aggregate forecast. Between-person disagreement and sampling precision answer different questions. Combining task and occupation framings can discourage selective headline reporting, but the questions differ in instructions and priming, making their treatment as one event contestable. More faithful interpolation does not establish calibration. The importer inspected selected sections without executing the code or reproducing the reanalysis.

## Key numbers

- 2048 / 2073 / 2103: combined task-and-occupation table, median aggregation and flexible interpolation.

## Methods and limits

- Reanalysis of existing survey forecasts; fitted individual CDFs and alternative aggregation. It does not establish forecast calibration or resolve framing effects.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts checked against primary text read in this session.
- Author name comes from the supplied draft; no author byline was visible in the article text checked. Publication footer verifies December 16, 2024.
