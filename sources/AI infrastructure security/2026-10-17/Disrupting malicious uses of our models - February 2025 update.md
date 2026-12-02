---
type: source
kind: report
title: "Disrupting malicious uses of our models: an update, February 2025"
author: ["Nimmo, Ben","Zhang, Albert","Richard, Matthew","Hartley, Nathaniel"]
issued: 2025-02-21
publisher: "OpenAI"
link: "https://cdn.openai.com/threat-intelligence-reports/disrupting-malicious-uses-of-our-models-february-2025-update.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Disrupting malicious uses of our models: an update, February 2025

**Provenance.** Original 35-page report, read in its fetched PDF extraction. The [February 21 release](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai/) supplies the exact publication date and named authors. Full text: Disrupting malicious uses of our models - February 2025 update - Full text.

**Who is behind it.** OpenAI investigators with direct account/prompt access and an institutional incentive to demonstrate effective enforcement. Meta and an unnamed trusted industry partner supply some leads or corroboration. Attributions to countries and operational success remain qualified; no independent account-level audit is supplied.

## Facts

- The DPRK-associated cyber accounts were found “following a tip from a trusted industry partner” (p. 27); the task-scam investigation followed “a tip from Meta” (p. 32). As of February 2025; original provider investigations with external initial leads. No exact ban counts or dates are given for either. ^f1
- The Iranian nexus involved “five ChatGPT accounts” (p. 23). Four generated content for STORM-2035; the fifth for that operation and IUVM. As of February 2025; original account observation, linked to public actor attributions. Earlier disruptions of both operations were reported in2024; individual operator identity continuity is not established. ^f2
- Deceptive-employment investigations banned “dozens of accounts” (p. 13). As of February 2025; original approximate ban count, not an exact total or a count of successful hires. ^f3
- Ghana's operation was disrupted “In November” (p. 7), and the accounts were banned before the election (p. 29). Its identified websites/social accounts last posted December 8, 2024 (p. 30). As of February 2025; original dates and distinct downstream endpoint. No first-use or alert date establishes a detection interval. ^f4
- Peer Review code “most frequently named Meta’s llama3.1:8b deployed via Ollama” (p. 9); Qwen and DeepSeek were also referenced (p. 10). OpenAI lacked visibility into deployment. As of February 2025; original prompt/code observation, not verified migration after suspension. ^f5
- Romance-baiting accounts were banned before findings were shared with peers; Meta then identified a newly stood-up Cambodia compound (p. 6). As of February 2025; original claimed investigative sequence, not evidence Meta initiated this particular case. Source wording: “After banning the accounts from our services, we shared our investigative findings with industry peers.” ^f6

## Views

- OpenAI argues cross-workflow visibility and upstream/downstream sharing provide complementary defenses (pp. 5–7). Its argument is plausible from prompt leakage but not quantified as detection coverage or durable prevention. ^v1

## Summary

Eight case groupings are examined: Peer Review, deceptive employment, Sponsored Discontent, romance baiting, the Iranian influence nexus, DPRK-associated cyber activity, Ghana-election influence and a task scam. Except for the five-account Iranian nexus and approximate dozens in employment, account totals are undisclosed. The initial detection mechanism is specified for the DPRK cyber and task-scam cases; other cases describe investigation and matching without identifying an initiating alert. Sponsored Discontent and Iranian cases show continued activity around previously reported networks, with identity linkage qualified.

The report is especially useful for avoiding false migration claims. A surveillance tool apparently used a local non-OpenAI model while ChatGPT assisted development, but the report cannot verify deployment or a post-ban switch. Ghana supplies an explicit ban month and a different, later final-publication date; neither proves continued ChatGPT use after suspension.

## Key numbers

- Five Iranian-nexus accounts; dozens for employment; no report-wide banned-account total (f2–f3).
- November disruption and December 8 final downstream posts are separate endpoints (f4).

## Methods and limits

Selected provider cases, prompt/completion analysis, external tips and public-content matching. No per-case alert/ban timestamp pairs, false positives, recall, validated operator cessation or systematic new-account follow-up. Actor resemblance is weaker than verified individual continuity.
