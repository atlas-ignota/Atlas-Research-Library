---
type: source
kind: report
title: "None of 54 LLM-Generated PLC Ladders That Passed a Static Check and an Input-Forcing Test Failed a Simulated-Plant Run (109 Without the Pre-Registered Leak Exclusion): A Pre-Registered Comparison of Three Verification Methods in Which the Prediction Was Wrong as Observed"
author: ["Bang, Dong Gul"]
issued: 2026-10-02
publisher: "Zenodo"
link: "https://zenodo.org/doi/10.5281/zenodo.23096367"
doi: "10.5281/zenodo.23096367"
report-number: "WACE TR-2026-04 v1.0"
accessed: 2026-10-17
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# WACE: a conditional zero in an adjacent experiment

**Provenance.** Read design, results, validity limits and disclosures in the [author/company report](https://github.com/waceinc/tech-reports/blob/2d87190de35853ef801bff3387cc30233a7da72e/TR-2026-04.md), found by forward searches for independent PLC evaluations. DOI bib matched; concept DOI 10.5281/zenodo.23096366 identifies other versions. Table 2's Markdown header and All row checked directly. Raw release archives were not downloaded or independently recounted. WACE PLC verification - Full text preserves the report under its explicit CC BY 4.0 grant.

**Who is behind it.** Dong Gul Bang, WACE Inc.; the company's report repository identifies its manufacturing-software product VEXPLOR. This is a vendor-affiliated technical report with a commercial simulation/validation interest, without stated biographical credentials or a named funder. The report says agents wrote code, specifications, tests, analysis and drafts; same-model-family agents performed recounts/reviews. It states, "There is no human reviewer and the report is not peer-reviewed." (§9). Bang accepts responsibility for the design and claims.

## Facts

- The October 1–2, 2026 run covers three simulated cells and 21 ladder tasks, generating 147 units but 146 completion records/verdicts; exact count: "147 generation folders (G1 63, G2 63, G3 r1 21), 146 completion records" (§5.0). Original author experiment; one G3 unit lost its completion record to a harness defect. ^f1
- Table 2's All row reports 130/146 compiled, 110 passed static checking, 109/146 passed static plus input-forcing tests, and 54/146 remained after the leak rule. Header: "Compiled (S1)" (§5.2). Original reported counts, not independently recomputed here. Compilation is weaker than the static and combined endpoints. ^f2
- Among earlier-check passes, the main additional plant-failure count is "Main, leak rule applied: 0 of 54."; the unfiltered count is "Without the rule: 0 of 109." (§5.1). Original conditional simulation result. The preregistered prediction had been at least 10% additional failures (§3); it was not observed in this round. ^f3
- The report records "0 physical comparisons" (§7). Its plant judge uses six criteria, 1/6/4 scenarios in the three cells, no overflow-start case, and assumed physical parameters (§§4,7). Original scope; zero observed additional simulated failures is not a physical-safety estimate. ^f4
- The public record permits checking verdict files, but "re-running the judges needs the private engine and plant model" (§8). Original reproducibility restriction; this library reading did not independently execute the judges. ^f5

## Views

- Bang explicitly rejects concluding that the earlier checks suffice: "The result does not show that a plant-connected run is unnecessary, or that (1) and (2) are sufficient." (Abstract). He limits the zero to the registered criteria/scenarios and acknowledges that timeout defects could have altered the prediction's verdict (§§5.7,7). ^v1

## Summary

This separate team tests whether a simulated plant catches additional defects after static and input-forcing checks. It is useful negative evidence: its predicted extra failures did not occur. It is not a replication of LLM4PLC, Agents4PLC or SemaPLC; it uses different ladder tasks, generators and a private simulator.

The conditional denominator matters. Of 146 judged outputs, 109 pass both earlier checks; a preregistered comment-match rule, implemented after the results, excludes 55, leaving 54. Forty-four retained outputs are Codex-generated. The matching rule does not establish that excluded programs actually leaked answers. The report's three generators cannot be ranked from this run because the local-model route suffered severe request-queue/timeout defects and a lost repair.

Scenario coverage is narrow, and the principal round contains no demonstrated example that passes the first two judges but fails the third. Calibration negatives do not establish sensitivity specifically to that event. Post-hoc bounds under additional repair assumptions can reach 6/60 (10.0%), so the report cannot exclude harness defects changing the prediction's verdict. The report is detailed about these weaknesses, but agent recounts within the same project are not independent research-team replication.

## Key numbers

- 21 tasks; 147 generated, 146 judged (§5.0).
- 130/146 compile; 109/146 pass static plus input-forcing; 54 retained (Table 2).
- Additional simulated failures 0/54, or 0/109 without exclusion (§5.1); zero physical comparisons (§7).

## Methods and limits

Own simulator and specifications; proprietary judge dependencies; no physical validation or independently executed recount in this reading. Only three cells, correlated outputs, bounded criteria, mostly one generator after exclusions, post-result implementation decisions and material harness defects. The zero gives evidence within this experiment and no general safety guarantee.
