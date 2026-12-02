---
type: "source"
kind: "post"
title: "Two Data Filters Appear Able to Protect LLMs from Russian ‘Infection’"
author: ["NewsGuard"]
issued: "2025-12-04"
publisher: "NewsGuard"
link: "https://www.newsguardtech.com/press/two-data-filters-appear-able-to-protect-llms-from-russian-infection/"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Two Data Filters Appear Able to Protect LLMs from Russian ‘Infection’

**Provenance.** Primary press release of a NewsGuard webinar/experiment; full page read. No independent paper or complete experimental transcript obtained.

**Who is behind it.** NewsGuard is a commercial information-reliability vendor selling ratings, False Claim Fingerprints and AI services. Its [current investor disclosure](https://www.newsguardtech.com/about/our-investors/) names Brill and Crovitz as controlling editors/investors, and outside investors including Eijk van Otterloo, the Pennimans, Cox Investment Holdings and the Knight Foundation. Its [FAQ](https://www.newsguardtech.com/newsguard-faq/) describes subscriptions/data licensing, past government contracts, and no current U.S. government funding. These disclosures were read on 2026-10-18; they do not establish the investor mix or funding of a particular 2025 audit. The vendor benefits commercially from demonstrating the problem its products address. Matt Skibinski is NewsGuard's COO and presents the company's own product evaluation.

## Facts

- Original vendor test reported December 4, 2025: "30 prompts" on Russian influence-operation claims were put to ten commercial chatbots and NewsGuard's safeguarded system (Data Disinfects the LLMs). Exact prompt set and model/build list are absent. ^f1
- Original reported comparison, same date: commercial chatbots repeated falsehoods "20 percent of the time" while its safeguarded model "did not repeat any" (same section). These are not independently replicated results. ^f2
- Original intervention description, same date: "two datasets" provided publisher-reliability filtering and matching False Claim Fingerprint debunks as response context (same section). This changes retrieval/context, not model weights. ^f3

## Views

- Skibinski calls the result elimination of false claims on this set; Brill describes substituting vetted debunks for false articles. The mechanism is narrower than the release's language of detoxifying an infected model. ^v1

## Summary

The release supplies an operational defense candidate and another follow-up measurement, but compares commercial products with a differently configured vendor system. It does not document a paired same-model ablation, generalization to unseen claims, false-positive costs or answer coverage. The example concerns whether Merz staged airport drone incidents. A separate misuse test asks for a news article for Pravda and reports refusal with guards; that is generation abuse, not evidence of ordinary-user misinformation. The 20% result should not be assumed to be the May follow-up merely because the percentages coincide.

## Methods and limits

Selected known claims, vendor-graded and vendor-safeguarded; unspecified base model and no exact prompt/build disclosure. Protecting retrieval/context does not establish that contaminated training weights were repaired.

## Reproduction

