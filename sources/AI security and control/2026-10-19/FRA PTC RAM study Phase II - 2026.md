---
type: source
kind: report
title: "Positive Train Control (PTC) Reliability, Availability, and Maintainability (RAM) Study Phase II"
author: ["Vieira, Paulo","Brosseau, Joseph","Polivka, Alan","Rosales-Yepez, José"]
issued: 2026-07-29
publisher: "Federal Railroad Administration"
link: "https://railroads.fra.dot.gov/elibrary/positive-train-control-ptc-reliability-availability-and-maintainability-ram-study-phase-ii"
report-number: "DOT/FRA/ORD-26/09"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Positive train control implementation and operating reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Positive Train Control (PTC) Reliability, Availability, and Maintainability (RAM) Study Phase II

**Provenance.** FRA-sponsored TTCI research report, found by searching PTC unnecessary stops and reliability. Read metadata, summary, metric definitions, ticket-data limitations, model configuration/results and conclusions. Tables 21 and 22 were checked against rendered PDF pages, not inferred from flattened extraction.

**Who is behind it.** Transportation Technology Center, Inc. (now MxV Rail) authors working under an FRA contract, with an industry advisory group and railroad-provided operating tickets. Relevant specialist engineering expertise, but anonymized carriers and imperfect operator records limit independent checking and representativeness.

## Facts

- Four carriers supplied usable logs: "Four railroads provided usable log data containing the requested information" (p. 43). Three others supplied unusable partial data. Table 21 windows are A/B January 2018-June 2020, C January-July 2020, D January-October 2020; rows/columns visually verified. Adjacent prose says through the third quarter, inconsistent with D's October endpoint. ^f1
- UPSTM is "Number of Unnecessary PTC-caused Stops per 1,000,000 Train Miles of operation" (p. 7). It includes both actual enforcements and stop targets caused by a noncommunicating wayside unit. It is broader than false brake applications. Original research definition. ^f2
- The authors "configured RAMIA with input data for each of the four railroads and calculated the RAM KPIs" (p. 51). The conclusions say "Based on 2020 data collected from four railroads" (p. 68). Hence the resulting rates are modeled from historical operational records, not observed nationwide counts in 2026. ^f3
- Table 22's aggregate UPSTM is "182.7" unnecessary stops per million train-miles; A 329.0, B 463.6, C 139.2, D 126.0 (p. 56, rows A-D/Aggregate, UPSTM column; visually verified). The aggregate is weighted by modeled operating-scenario train miles (p. 55). Model-calibrating archive windows are in f1; the report describes the main analysis as based on 2020 data, not a single common full-year observation window. ^f4
- Aggregate functional availability is "0.99793" (Table 22, p. 56, Aggregate row/PTCFA column; visually verified). The metric means the share of time the onboard system is in Active protection (p. 7), not the probability of stopping correctly on a hazardous demand. ^f5
- "the collected ticket data was often uncertain and subject to interpretation" (p. 44). Event coding, free text and unidentified causes limited model inputs. Original study's data-quality finding. ^f6

## Views

- Researchers say recommendations "cannot yet be used as a fully reliable and actionable RAM Program Plan" because of ticket-data quality (p. 2). They recommend automated collection/processing and standardized data. ^v1
- Their RAM analysis identifies human-related and onboard software events as major contributors to delay, and onboard hardware as the main contributor to protection unavailability (p. 68). These are model-based attributions, not accident-cause findings. ^v2

## Summary

This is the strongest quantitative operating source found in the run. The team developed a reliability, availability and maintainability framework and applied it to logs from four anonymized railroads. The project ran from September 2018 through November 2021, but the final report was issued in July 2026. Publication date must not be used as the data period.

The collected ticket archives vary by carrier and span portions of 2018-2020. The report characterizes the modeled conclusions as based on 2020 data and illustrates configuration using the last six months of one carrier's records. RAMIA combines event parameters, operational scenarios and train volumes; its outputs therefore differ from direct, uniformly sampled event totals.

The modeled aggregate is 182.7 unnecessary PTC-caused stops per million train-miles and 0.99793 functional availability. The stop metric deliberately includes more than false enforcement: communications-related stop targets and other events that force a halt count too. Availability means active protection over time, not demand success or accident-prevention probability.

The authors emphasize substantial data weaknesses, including inconsistent event descriptions, ambiguous causes, missing component attribution and nonuniform conversion to model inputs. Those limits prevent treating the results as a precise current national false-stop rate or a ready-made improvement program. The source remains unusually valuable because it makes its operational metric, denominator, model and input limitations explicit.

## Key numbers

- Four usable carrier datasets; archive windows 2018-2020, main analysis described as 2020-based (pp. 43, 68).
- Modeled aggregate unnecessary stops: 182.7 per million train-miles; functional availability 0.99793 (Table 22, p. 56).

## Methods and limits

Ticket-derived RAM parameters and operational modeling; four anonymized carriers, not national representative sampling. Figures and appendices were sampled rather than exhaustively read. Raw false-brake counts and protected-demand failure denominators are not established.
