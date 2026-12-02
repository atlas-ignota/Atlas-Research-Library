---
type: "source"
kind: "report"
title: "ブラックスタート機能のあるべき姿の検討状況について"
author: ["調整力及び需給バランス評価等に関する委員会 事務局"]
issued: "2023-05-29"
publisher: "電力広域的運営推進機関 (OCCTO)"
link: "https://www.occto.or.jp/assets/iinkai/chouseiryoku/2023/files/chousei_86_03.pdf"
report-number: "第86回調整力及び需給バランス評価等に関する委員会 資料3"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ブラックスタート機能のあるべき姿の検討状況について

## Provenance
Official OCCTO committee paper found through Japanese searches for restoration-time targets and post-Hokkaido black-start policy. English gloss: On progress reviewing the desired form of black-start capability. Read extracted text, particularly pp.14–21; no exact hours inferred from image-only regional bars. No identifier shown.

## Who is behind it
OCCTO committee secretariat, reporting planning work with general transmission/distribution operators. Prospective engineering/model analysis, not independent energized testing or evidence of actual blackout recovery. Operator capability assumptions are central.

## Facts

- It repeats the earlier estimate that supply can be secured in each area within roughly two days: “概ね2日間以内に供給力が確保できる見込み” (p.14). As of May 2023, repeating the 2021 committee study; the preceding clause explicitly assumes no equipment damage/trouble and operations proceeding as expected. This is an idealized model result, not a uniform adopted deadline. ^f1
- The exact denominator is “負荷送電率[%]=負荷送電量[MW]÷停電前需要[MW]” (p.15): load transmission ratio equals transmitted load divided by pre-blackout demand. Original 2023 definition for modeled 50%/80%/completion curves, not annual-average or peak-demand targets. ^f2
- The source explains that intermediate restoration times change with assumptions such as blackout onset: “途中過程の時間はブラックアウト発生時刻などの試算条件を変更することで変わる” (p.16). Original modeling sensitivity statement, 2023; the scenario maximizing completion time need not maximize time to an intermediate load share (p.15 footnote). ^f3
- For damaged thermal capacity, “ブラックアウト復旧が長時間化することになる” and “ブラックスタート電源の地点や量によっても改善されない” (p.21). English paraphrase: recovery can take longer, and additional/differently located black-start sources do not necessarily fix the missing supply. Original 2023 scenario-analysis conclusion, not a measured disaster deadline. ^f4

## Views

- The committee treats generation damage and restoration pathways as distinct constraints and warns against solving all delay risks through black-start quantity alone (p.21). Engineering judgment from scenarios, without a stated empirical confidence interval. ^v1

## Summary
The paper extends Japanese black-start planning beyond a single ideal completion estimate. It reports regional restoration curves at intermediate demand shares and examines disaster scenarios, then discusses how black-start resources and stored water/energy should be secured. Its recalled roughly two-day recovery result assumes healthy equipment and expected restoration operations. The number should therefore be recorded as modeled supply recovery, not a Japanese two-day obligation.

Its intermediate-share denominator is pre-blackout demand. This differs from a fraction of forecast annual average demand or the percentage of customer connections restored. The paper also warns that a scenario chosen to maximize total completion time can give misleading intermediate milestones: another onset time or condition may produce slower recovery to fifty or eighty percent. Exact regional hourly values were not recoverable from the extracted bar charts and are not recorded here.

Disaster cases expose a further limit. A viable restart route can exist while damaged thermal generation prevents enough supply from returning. More black-start plant cannot necessarily remove that bottleneck. This makes the source useful for assessing what assumptions would have to accompany a cyber-survivability restoration target, without treating its earthquake scenarios as actual restoration tests or guaranteed completion times.

## Key numbers
Approximately two days under ideal conditions, repeated from 2021 (p.14); modeled 50% and 80% use pre-blackout demand (p.15). No exact regional chart hours retained.

## Methods and limits
OCCTO/TSO scenario modeling, not observations or binding time requirements. Read [original 2021 committee paper](https://www.occto.or.jp/assets/iinkai/chouseiryoku/2021/files/chousei_67_01r.pdf) as supporting context: it defines completion as supply exceeding the load curve without later peak-driven planned outages (pp.19–22). It assumes healthy equipment and remote switching. No detailed regional graph value was visually validated in this run.
