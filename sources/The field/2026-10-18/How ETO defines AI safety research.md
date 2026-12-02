---
type: source
kind: post
title: "How we define \"AI safety research\" in our tools"
author: ["Emerging Technology Observatory"]
issued: 2023-06-20
publisher: "Emerging Technology Observatory, Georgetown CSET"
link: "https://eto.tech/blog/how-we-define-ai-safety-tools/"
accessed: 2026-10-18
tier: 2
areas: ["The field"]
topics: ["AI safety field size and research-output measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How we define "AI safety research" in our tools

**Provenance.** Original methodological explainer linked from ETO's Almanac. Read the complete authored text through fetch-source, including embedded definitions and inclusion/exclusion rules.

**Who is behind it.** ETO and CSET staff developed both the scope and classifier. Their goal is a reproducible broad research category; no single field-wide standard is claimed. Subject-matter experts helped refine annotations. No article-specific funding statement found.

## Facts

- The definition centers on systems performing intended functions with "minimal adverse side effects" when deployed in real-world conditions (Definition). It concerns real-world behavior relative to intended function, rather than a researcher's motivation to reduce existential risk. Original rule, published June 20, 2023. ^f1
- Included topics ordinarily cover robustness, explainability, reward specification, alignment, unwanted bias, monitoring/control, deployment testing and specific fairness implementations (Rules of thumb). The main subject must be "directly and proximately related" to safe deployment; a token impact statement is insufficient (Focused on). Same definition/version. ^f2
- The definition ordinarily excludes research agendas, bibliometric studies, abstract normative ethics and using AI to solve independent safety problems such as "cyber intrusion detection" (Rules of thumb). Most privacy-preserving ML does not qualify; public-policy research is less likely to qualify where it addresses incentives rather than direct system development/deployment. Original exclusions, same version. ^f3

## Views

- ETO says its definition is broad by design and its numbers should be read as estimates; narrower users may be describing a different body of research (caveats before Definition). No claim that the category equals the full-time alignment community is made. ^v1

## Summary

ETO operationalizes safety through the subject of research, not the author's professional identity or risk motivation. The scope includes near-term deployment properties such as bias and explainability alongside alignment, robustness and control. Conversely, some work central to catastrophic-risk strategy—research agendas, normative arguments, surveys and indirect policy work—can be excluded.

The classifier emulates staff applying this definition to article metadata. That makes the counts systematic without making their boundaries uniquely correct. The category is neither a narrow existential-risk workforce measure nor simply all work using AI for safety. For security comparisons, the distinction is especially useful: research protecting AI systems may enter through robustness and adversarial inputs, whereas AI-based intrusion detection for an independent cybersecurity problem is ordinarily excluded. A count of papers in this category should be presented with these inclusion rules whenever compared with McAleese, programme field-size claims or security-provider employment.

## Key numbers

No workforce total is given. Labeling functions were selected with at least 74% precision on the development set (Developing a model); this is not the final classifier's overall accuracy. Validation details are in [[Merged Academic Corpus - AI safety classifier documentation]].

## Methods and limits

Iterative human annotation, weak supervision and classifier application to English-language AI articles. Scope ambiguity persists even with consistent annotation; category breadth and practical metadata limits matter separately from classifier error.
