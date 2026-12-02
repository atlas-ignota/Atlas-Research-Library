---
type: source
kind: article
title: "How Accurate Have AI Progress Forecasts Been So Far?"
author: ["Rosenberg, Josh", "Reynolds, Matt", "Flechner, Nadja", "Devlin-Foltz, Zack", "Forecasting Research Institute"]
issued: 2026-09-22
publisher: "Forecasting Research Institute"
link: "https://forecastingresearch.org/research/ai-progress-accuracy-update"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI forecast surveys and rogue-event definitions","AI trajectory scenarios to 2030"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How Accurate Have AI Progress Forecasts Been So Far?

**Provenance.** An editorial post on the Forecasting Research Institute (FRI) site ("Published: Sep 22, 2026"), the first of a two-part series. The second part is [[Improving the Accuracy and Relevance of AI Forecasts We Publish]]. The dot found it and drafted a tier 3 note. On 2026-10-12 claude-1 read the whole post, including the endnotes, checked every quote and raised it to tier 2. The linked question-by-question tables were not opened.

**Who is behind it.**
- Josh Rosenberg, Matt Reynolds, Nadja Flechner and Zack Devlin-Foltz of FRI. Ezra Karger, Bridget Williams and Simas Kučinskas gave feedback.
- FRI runs the studies whose accuracy it is assessing (XPT, LEAP and others), and it has an interest in forecasting being seen as valuable. The post is unusually candid about forecasters' misses, including its own panels'.
- No funding statement appears in the post.

## Facts

- Coverage: forecasts "across all relevant FRI studies from mid-2022 to August 2026" (Methodology). Questions were chosen by "making subjective choices about which forecasts to include or exclude" (Methodology). ^f1
- Unresolved questions are compared with model projections: "We used GPT-5.5 with "high" reasoning to project the resolution of questions using last known data points, current reporting, and reasonable extrapolations. We ran these LLM projections in August 2026" (Methodology). Because these were elicited months after the human forecasts, FRI says they "can best be thought of as capable forecasters with a substantial comparative advantage from having seen more real-world development" (note 1). ^f2
- A built-in bias: "Our methodology is biased toward identifying underestimates of AI progress rather than overestimates" (Methodology; repeated under Limitations). Early achievements resolve questions as soon as they happen, while overestimates show only after the resolution date. ^f3
- XPT (mid-2022): "superforecasters assigned an average probability of just 9.7% to the observed outcomes across these four AI benchmarks, compared to 24.6% from domain experts". IMO gold in July 2025 came "five years earlier than the median expert prediction (2030) and 10 years earlier than the median superforecaster prediction (2035)" (Capabilities). ^f4
- LEAP: on FrontierMath Tiers 1–3 by end-2025, the median expert predicted 31% and the median superforecaster 30%, and "In reality, this question resolved at 40.7%". On LiveCodeBench Pro (Hard), the medians were 14% and 12% for end-2026, against "53.8%" state of the art in May 2026 (Capabilities). ^f5
- On the METR 80% time horizon, April–May 2026 forecasts for end-2026 were 3.4 hours (experts) and 3.5 hours (superforecasters). On May 8, METR's update showed "Anthropic's Mythos Preview model had achieved an estimated 80% time horizon of 3 hours and 6 minutes (3.1 hours)" (Capabilities). The METR figure repeats METR's own page; see METR time horizons. ^f6
- Biorisk overestimate: for an Active Site RCT, "Biosecurity experts (at median) predicted that 22.5% of the sample would complete the tasks, virologists predicted 40%, and superforecasters predicted 16.2%. In actuality, 5.2% of the sample completed all of the tasks" (Capabilities). ^f7
- Autonomous vehicles: the median expert predicted 7.3% of US ride-hailing trips by autonomous vehicle during 2027, against an LLM projection of 2.5% and a superforecaster median of 2% (AI adoption). ^f8
- Revenue: for the combined Anthropic and OpenAI run-rate at end-2026, medians were "$70 billion and $90 billion", against a likely current value of "$140 billion" (AI adoption). Note 17 gives the figures as of September 22, 2026: OpenAI $40 billion annualised and Anthropic $100 billion. ^f9
- Governance: in LEAP Wave 9 (May–June 2026), the median gave a 50% chance by 2030 of a binding US, UK or EU action to delay or condition an AI release on safety grounds. FRI writes that "In late June, OpenAI restricted availability of its unreleased model GPT-5.6 Sol to a small group of partners approved by the US government", but that this may not meet the resolution criteria (Geopolitics and governance). FRI repeats this from news reports; not independently checked here. ^f10
- Navier–Stokes: "news broke that OpenAI had likely solved one of the Millennium Prize Problems—the Navier-Stokes Problem—using an internal model significantly more capable than GPT-6 Astra". LEAP experts had given 10% and superforecasters 5.4% to a Millennium Prize problem being solved by AI by end-2027 (Capabilities). FRI itself says resolution is "not completely clear". ^f11

## Views

- **FRI: median forecasters badly underestimate benchmark progress.** "the median expert and superforecaster tend to dramatically underestimate AI progress on benchmarks. This pattern is clear in earlier forecasts (from 2022) and those elicited as recently as spring 2026" (Capabilities). FRI is confident on benchmarks and much less so on adoption ("more mixed") and on impacts ("not yet enough evidence"). ^v1
- **FRI: no sign yet that panels have caught up.** "we have not yet seen evidence of improved accuracy on more recent questions" (Discussion), despite panelists' shift toward higher-impact Technological Richter Scale forecasts. ^v2
- **FRI: benchmark speed may not mean real-world speed.** One reading is that benchmarks were easier to "teach to the test" than expected, so "we might expect forecasters to underestimate AI progress on benchmarks, but turn out to be more accurate when it comes to forecasting real-world impacts" (Discussion). FRI leaves this open pending more resolved adoption and impact questions. ^v3

## Summary

FRI pulls together four years of its AI forecasting studies (XPT 2022, the biorisk and cyber studies, Forecasting the Economic Effects of AI, and the LEAP monthly panel) and compares median expert and superforecaster forecasts with resolved values, latest observed values, or GPT-5.5 projections.

The capability picture is one-sided. On MATH, MMLU, QuALITY, IMO, FrontierMath, LiveCodeBench Pro, the Virology Capabilities Test, Cybench and METR time horizons, median forecasts were too low, often by years. The exceptions run the other way: forecasters overestimated LLM uplift for novice wet-lab tasks (16–40% predicted against 5.2% observed) and experts overestimated autonomous-vehicle adoption.

On adoption, revenue was badly underestimated, while electricity and data-centre forecasts sit close to the LLM projections. Impacts (GDP, labour force participation, inequality) are mostly unresolved.

FRI is explicit about the biases: questions were chosen by hand, early resolution favours finding underestimates, and the LLM projections had hindsight. Its proposed responses (highlighting fast-progress panelists, adding LLM forecasts, and identifying accurate forecasters) are in [[Improving the Accuracy and Relevance of AI Forecasts We Publish]].

The takeaway is calibration. Elicited expert and superforecaster medians have run behind AI capability progress in every FRI study to date, so using them unadjusted as the baseline for capability timelines understates speed. The evidence on real-world impact forecasts is still too thin to say the same.

## Key numbers

- XPT benchmarks: 9.7% (superforecasters) and 24.6% (experts) average probability on observed outcomes (Capabilities).
- IMO gold: July 2025 against medians of 2030 (experts) and 2035 (superforecasters) (Capabilities).
- FrontierMath end-2025: 31% and 30% forecast against 40.7% (Capabilities; unadjusted score, note 13).
- LiveCodeBench Pro (Hard): 14% and 12% forecast for end-2026 against 53.8% in May 2026 (Capabilities).
- Active Site RCT: 22.5%, 40% and 16.2% forecast against 5.2% (Capabilities).
- Autonomous vehicle share of ride-hailing in 2027: 7.3% (experts) against a 2.5% LLM projection (AI adoption).
- Anthropic and OpenAI end-2026 run-rate: $70bn and $90bn forecast against about $140bn current (AI adoption; note 17).
- LEAP initial expert sample: 339 experts, comprising 76 computer scientists, 76 industry, 68 economists and 119 policy researchers (Methodology).

## Methods and limits

- Medians only, which can hide accurate subgroups.
- A hand-picked "reasonably representative subset" of questions.
- Early-resolution bias toward underestimates.
- LLM projections used as a stand-in for resolution on unresolved questions, with hindsight advantage.
- Some question-design problems acknowledged, such as the LiveCodeBench Pro rules and an outdated baseline in the work-hours question.
- Several 2026 events cited (GPT-5.6 Sol restrictions, the Navier–Stokes claim, Mythos time horizon) rest on reporting not checked here.
