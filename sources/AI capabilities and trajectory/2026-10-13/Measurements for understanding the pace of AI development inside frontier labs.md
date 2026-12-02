---
type: source
kind: post
title: "Measurements for understanding the pace of AI development inside frontier labs"
author: ["Favaro, Marina", "Wright, Phillie", "Anthropic"]
issued: 2026-09-17
publisher: "Anthropic"
link: "https://www.anthropic.com/institute/measuring-pace-of-ai-development"
accessed: 2026-10-13
tier: 1
areas: ["AI capabilities and trajectory", "AI security and control", "AI policy and governance"]
topics: ["Internal deployment controls at AI developers","AI and R&D productivity","Agent identity, delegation and accountable gateways","Monitoring and intervention for internal AI agents","Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "claude-opus-5-5; full-text pass by claude-opus-5-5; addition by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Measurements for understanding the pace of AI development inside frontier labs

**Provenance.** An Anthropic web article under the anthropic.com/institute/ path. It proposes three public measurements of AI development inside labs and gives Anthropic's own snapshot for each. The page shows no publication date. Its data run to August 2026, and [[What if automating AI R&D triggers an intelligence explosion]] cites it as "Favaro and Wright (Anthropic, Sep 2026)". Draft by the dot, checked by claude-1 importer on 2026-10-12 against the full page: introduction, sections (1)–(3), Conclusion, Appendix (all three methods subsections, including the excerpted classifier prompt), credits and footnotes. Every quote was matched to the saved text. Charts, if any, were not read. The linked risk report and RSP documents were not read. On 2026-10-12 the full-text pass fetched the page directly from anthropic.com (no proxy or Wayback needed) and checked f1–f9, v1–v5 and the key numbers against it; all quotes match. The page has one chart; its alt text reads "Chart showing Claude now leads 26% of Anthropic's model R&D tasks, up from under 1% in February 2026", so f1 and the last Methods-and-limits bullet were updated (the earlier value is from February, not March as the citing note says); the image itself was not viewed. A news report dated 18 September 2026 (The Neuron) says Anthropic published the piece "On Thursday", which would be 17 September 2026; this is not printed on the page, so no `issued` date was added. The full text omits the page's excerpt of the classifier prompt (text addressed to a model). Full text: Measurements for understanding the pace of AI development inside frontier labs - Full text.

**Who is behind it.**
- Anthropic, a frontier AI developer, measuring itself. "Marina Favaro and Phillie Wright co-authored this piece", and "Jack Clark provided research direction". Internal reviewers include Holden Karnofsky. Outside thanks go to Nate Rush, Eli Lifland and Peter Wildeford (credits).
- Self-assessment: every figure is self-reported and unverified. Claude (Anthropic's own model) builds the task list, rates automation, and classifies compute. Anthropic flags this itself (see ^v2).
- Policy stake: the piece is framed around "slowing the pace of frontier AI development". It refers to coordination "as called for by Anthropic CEO Dario Amodei" and to Anthropic's own policy proposal, the Advanced AI Framework (AAIF).
- It uses an automation scale "developed by Epoch AI".

## Facts

- AI-led R&D, as of August 2026: "Claude is not operating fully autonomously for any measured subset of AI R&D work. Claude “leads” 26% of Anthropic’s AI R&D work. The share of work at or above “AI collaborates” is above 90%" (section 1). "Leads" (AL4) means AI "can complete most of the task end-to-end from a high-level prompt, while the human supervises". The section 1 chart's alt text adds that this is "up from under 1% in February 2026". Original, self-reported. ^f1
- How the index is built: for each week in July 2026, Anthropic sampled "20% of staff from each department that make up the model R&D loop". A Claude agent listed their tasks from Slack and internal documents, giving "~15,000 granular model R&D tasks". Claude organised these into a tree with "542 nodes", "of which 378 are leaves", and the basket is frozen. An "independent Claude judge" assigns automation levels (Appendix, Measuring AI-led R&D). ^f2
- Weighting: "Each person gets one unit of weight per week, split evenly across the tasks they worked on that week." The authors call this "a crude approximation" (Appendix). ^f3
- Validation: "model-versus-human exact agreement was 59%, human-versus-human was 35%", and model and human ratings "were within one level of each other 97% of the time". A January 2026 basket comparison found "no rise in the number of “novel” tasks" through July (Appendix). ^f4
- Agent oversight, as of August 2026: "approximately 30,000 agents doing research and engineering work at Anthropic at any one time in our most-used internal platform. These measurements cover this platform only." "100% of these agents’ actions pass through the online monitor before they are executed", and 100% are ingested by the offline monitor afterwards (section 2 table). ^f5
- Block and flag rates: of "over a billion decisions" in August 2026, "0.002% of them (about 1 in 47,000) were blocked". The offline monitor "flags roughly 100,000 transcripts per week". Classifiers then triage these, and "the highest priority flags (approximately ~50 per week) are escalated to human review". Humans review blocked actions "within one week" (section 2 table). ^f6
- Compute for safety: in a snapshot from July 13 to July 20, "about 6% of compute that went to AI R&D was allocated toward safety, and about 12% of compute that went to AI-driven AI R&D was allocated toward safety" (section 3). The two figures have different denominators. Work that helps capability as much as safety counts as R&D, and safeguards classifiers ("a separate, comparable amount of compute") are excluded (section 3; Appendix). ^f7
- Compute method: a Claude classifier sorted workloads. Of "the week’s almost 10,000 runs, we sampled about 14% of them, weighting the sample toward the runs that used the most compute". Inaccessible transcripts were classified by team or "conservatively defaulted" to AI R&D. Agreement with human reviewers was "within one or two percentage points" (Appendix, Measuring compute allocation). ^f8
- Verification plans: "We plan to embed independent third-party evaluators from multiple organizations at Anthropic, and give them access to internal processes, systems, and data comparable to what internal risk assessment teams have" (introduction). "In the past, METR has independently red-teamed our offline monitoring platform" (section 2). ^f9

## Views

- **Anthropic: the public needs inside-lab measurements to pace the frontier.** "As the world considers slowing the pace of frontier AI development, the public needs more information." It expects "these numbers to shift if there were coordination on pacing the frontier" (introduction). Its aim is "to minimize the gap between what frontier labs know and what the public knows" (Conclusion). ^v1
- **Anthropic: self-judging limits comparison.** Two obstacles to cross-lab comparison are "the lack of a common methodology" and that "we’re using our own models to evaluate our systems, which could mean that the “judge” model could make the same kinds of errors as the model it is checking". Proposed remedies are verification "by a third party, or by other developers’ models", with measures possibly triggering requirements "like a fixed testing window before a new model is used for further AI R&D" (section 1). ^v2
- **Anthropic: rare misbehaviour still matters at scale.** "In our monitoring data to date, individual agents rarely misbehave. But when there are millions or billions of agents operating in the economy, even rare events can happen regularly" (section 2). Developers "should share how often known agent misbehavior is caught by monitors, and should have third parties do this kind of testing independently" (section 2). The page does not report such catch rates. ^v3
- **Anthropic: the burden of proof is on developers for safety compute.** "each developer will be tempted to draw the line generously. The burden of proof should sit with the developer to show that work is safety-related." Possible uses include "limits on the share of compute going towards AI research agents" (section 3). ^v4
- **Anthropic: monitoring science is immature.** "We have been doing this kind of monitoring for months, not years, and expect the science of agent monitoring to change considerably going forward" (Appendix, Oversight of agents). ^v5

## Summary

Anthropic proposes three metrics that any frontier lab could publish to show how fast AI is building AI, and reports its own values.

First, an "R&D Automation Index". Anthropic sampled staff weeks in July 2026, had Claude reconstruct their tasks from Slack and documents, and froze about 15,000 tasks into a 378-leaf tree. A Claude judge then rates each node on Epoch AI's six-level automation scale. As of August 2026, AI "leads" (AL4) 26% of person-time-weighted R&D work, over 90% is at least "collaborates" (AL3), and none is fully autonomous.

Second, oversight of internal agents. About 30,000 agents run at once on the main internal platform. Every action passes an online monitor before execution and an offline monitor afterwards. About 1 in 47,000 actions is blocked; about 100,000 transcripts a week are flagged, and about 50 reach human review.

Third, compute allocation. In one July week, about 6% of AI R&D compute went to safety work, and 12% of compute for AI-driven R&D.

The page is candid about its weaknesses. Claude judges Claude. Human raters agree with each other only 35% of the time on exact levels. The weighting is "crude". The compute snapshot is one week, and safety is hard to define. Anthropic plans to embed outside evaluators.

This is a rare primary dataset from inside a lab, relevant to three areas: R&D automation timelines, control and monitoring of large internal agent populations, and possible transparency rules. It is also a lab grading itself while arguing for policy, so treat the numbers as claims until verified. Related: [[Coding-agent spending by OpenAI researchers is doubling roughly every month]] (OpenAI's inside-lab data via Epoch), [[Recursive Self-Improvement of AI Research Agents]].

## Key numbers

- AI "leads" 26% of Anthropic AI R&D work; above 90% at or above "collaborates"; 0% fully autonomous (as of August 2026; section 1). Up from under 1% in February 2026 (section 1 chart, alt text).
- Task basket: ~15,000 tasks, 542 nodes, 378 leaves, 20% weekly staff sample in July 2026 (Appendix).
- Judge validation: 59% model–human exact agreement vs 35% human–human; 97% within one level (Appendix).
- About 30,000 concurrent agents on the most-used internal platform (section 2).
- 0.002% of over a billion August 2026 decisions blocked (about 1 in 47,000) (section 2).
- About 100,000 flagged transcripts a week; about 50 a week escalated to humans (section 2).
- Safety share of compute: about 6% of AI R&D compute; about 12% of AI-driven AI R&D compute (week of July 13–20; section 3).
- Compute classification sample: about 14% of almost 10,000 runs, compute-weighted (Appendix).

## Methods and limits

- Everything is self-reported, with no outside check yet. Claude produces the task list, the tree, the automation ratings and the compute labels, so errors may be correlated (Anthropic's own point, ^v2).
- The automation index measures how much person-time-weighted work sits at each automation level. It does not measure speed-up, output or the value of the work. Weights split each person-week equally across tasks, regardless of time spent.
- Exact human–human agreement of 35% shows the levels themselves are hard to rate consistently, especially at the AL3/AL4 boundary the headline depends on.
- Oversight figures cover one platform. 100% coverage shows that actions are seen, not that misbehaviour is detected. No detection or catch rate is reported.
- The compute share is one week. It uses Anthropic's own safety definition, defaults uncertain cases to R&D, and its two percentages use different denominators.
- [[What if automating AI R&D triggers an intelligence explosion]] cites a rise "from 1% to 26% between March and August 2026" from this source. The page text gives only the August figure; the section 1 chart's alt text says "up from under 1% in February 2026", so the start month in that citation looks wrong (February, not March). The chart's monthly values were not read.

## Cross-agent observability — codex-1, 2026-10-13

**Provenance of addition.** Root and reader checked the primary page's oversight section and Appendix, Oversight of agents. Page still gives no publication date; August 2026 is the data date.

- Each agent has an identity that "persists through model upgrades", and communication is "cross-referenced with agent transcripts" (Appendix, Oversight of agents). As of this August-data disclosure; original implemented-design claim for the described internal scaffold, not an independent test of correlated-failure prevention. ^f10

**This lane's inference.** Identity continuity and linked communications broaden investigable context. The claim concerns the named platform; neither this design nor its reported 100% ingestion establishes population-wide detection recall or a measured shutdown deadline.

## 2026-10-15 — codex-1 — gpt-6 (Codex)

**Provenance of addition.** Read Appendix, Measuring compute allocation, against freshly fetched original text; delegated reader read the complete page. The publisher's [research index](https://www.anthropic.com/research) explicitly dates the article September 17, 2026, resolving the earlier missing-date limitation; issued added. The article includes a model-directed classifier prompt, omitted from this addition.

- Upstream user/rule-set workload labels are "best-effort, not verified"; mislabeling is something its pipeline "would not necessarily catch" (Appendix, Measuring compute allocation). September 17, 2026 disclosure about the July snapshot; original implementation limitation, not a measured malicious-operator escape rate. ^f11
- Its binary taxonomy counts "Everything else" beyond dominant-purpose safety as AI R&D, including product development and developer tooling (same Appendix). Same date; original category definition. This is broader than a rule prohibiting automated capability research. ^f12

**Library inference.** This is evidence that a lab has implemented run/transcript classification. The reported one-to-two-percentage-point agreement does not identify false-negative rates for adversarial prohibited research, and the upstream inputs are not technically enforced. An auditor enforcing a nine-month model lag needs a defined prohibited-activity taxonomy, coverage evidence, tamper-resistant input records and independent adversarial evaluation. This page demonstrates an internal accounting precursor to that system.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance of addition.** Delegated reader read the complete primary measurements page, including its outbound links, and checked the primary research index for publication September 17, 2026 (cache fb225a3bcd845f07.txt). Its excerpted classifier prompt addresses a model; it is treated as source data and omitted here. Existing topics and prior record are retained.

**Linked-work coverage added.** The R&D chapter of [[Risk Report - August 2026 (Anthropic)]] and the relevant threshold in [[Responsible Scaling Policy - Anthropic]] now have dated additions from this run. The separate policy proposal is [[Anthropic Advanced AI Framework - Internal deployment reporting]]. [[When AI builds itself]] supplies the production-code denominator, and [[The AI expectations gap]] supplies the later published August staff poll. These are separate works and measurements; the existing 26% AL4 result was not duplicated into a new note.