---
type: source
kind: post
title: "The Llama 4 herd: The beginning of a new era of natively multimodal AI innovation"
author: ["Meta"]
issued: 2025-04-05
publisher: "Meta AI"
link: "https://ai.meta.com/blog/llama-4-multimodal-intelligence/"
accessed: 2026-10-19
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM political neutrality and refusal evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Llama 4 herd: Meta's political-bias and refusal claims

**Provenance.** Primary Llama 4 release post, located by following leads about developer political-bias testing; header and “Addressing bias in LLMs” section read in helper-fetched text. Wider capability/training sections not reviewed here. This is a pre-EO 14319 disclosure, not a response to that order or M-26-04.

**Who is behind it.** Meta markets and evaluates its own Llama models. The bias section offers topline internal-testing claims without a detailed political evaluation protocol. Its assertions about other labs and causes of bias are vendor judgments.

## Facts

- Meta reports refusal on debated political/social topics fell "from 7% in Llama 3.3 to below 2%" for Llama 4 (Addressing bias in LLMs). As of April 5, 2025 publication; original developer-reported rates. Prompt denominator, evaluation dates and exact Llama 4 variant/configuration are not supplied in that section. ^f1
- It reports the "proportion of unequal response refusals is now less than 1%" on a set of debated topical questions (same section). As of publication; original internal result. This is a refusal-asymmetry endpoint, separate from overall refusal rate and political leaning. ^f2
- Meta says strong political lean occurs "at half of the rate of Llama 3.3" and comparably to Grok (same section). As of publication; original relative claim; no absolute rate, named Grok version, scoring threshold or confidence interval given there. ^f3

## Views

- Meta asserts leading LLMs historically leaned left because of internet training data (Addressing bias in LLMs), without an underlying study linked in the read passage. Its stated goal is to articulate opposing perspectives and avoid favoring viewpoints. Attribute this explanation and aspiration to Meta; they are not independently established by the release post. ^v1

## Summary

Meta's launch post is an early developer disclosure of three political-behavior endpoints: frequency of refusal, unequal refusal across contested positions and strong political leaning. It claims improvement from Llama 3.3 to Llama 4 on all three and compares the latter measure with Grok. These numbers are evidence of what the developer publicly reported, rather than a reproducible political-bias evaluation in the section read.

The distinctions matter. A model can answer more political requests without making its rhetoric more balanced. A low asymmetric-refusal rate also says little about the relative quality, evidence, hedging or persuasive strength of answers it gives to both sides. The post does not state the political test set size, judge, rubric, absolute strong-lean rate, tested Grok version or evaluation dates. Although the wider launch describes Scout and Maverick, this section labels the tested system generically as Llama 4, so its percentages should not be assigned to a specific variant/configuration without further documentation.

This post predates the federal order and therefore cannot establish vendor response to it. It nevertheless provides a useful published developer standard against which later evaluations can be read. Anthropic's subsequent equal-helpfulness evaluation uses another construct, set and grader, so its Llama 4 result is not directly comparable to Meta's refusal percentages. A technical model card or released protocol would be needed to reproduce Meta's claims or relate them to agency requirements.

## Key numbers

- Political/social refusal: 7% for Llama 3.3 to below 2% for Llama 4; unequal refusals below 1%; strong-lean rate halved versus Llama 3.3 (Addressing bias in LLMs).

## Methods and limits

- Read the dated header and relevant political-bias section, not the entire technical release. Sparse internal methodology; no independent replication or federal acceptance record.
