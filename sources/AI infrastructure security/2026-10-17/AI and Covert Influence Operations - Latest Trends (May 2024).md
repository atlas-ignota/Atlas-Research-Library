---
type: source
kind: report
title: "AI and Covert Influence Operations: Latest Trends"
author: ["OpenAI"]
issued: 2024-05-30
publisher: "OpenAI"
link: "https://cdn.openai.com/threat-intelligence-reports/threat-intel-report-may-2024.pdf"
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

# AI and Covert Influence Operations: Latest Trends

**Provenance.** Original May 2024 report, fetched from OpenAI's CDN and read for investigation, enforcement and recurrence details. The [May 30 release](https://openai.com/index/disrupting-deceptive-uses-of-ai-by-covert-influence-operations/) is another presentation of this work, not another case dataset. Full text: AI and Covert Influence Operations - Latest Trends (May 2024) - Full text.

**Who is behind it.** OpenAI's own intelligence investigators describe their account investigations and public-content matching. The provider sees prompts but lacks complete visibility into distribution or audience effects. It benefits from demonstrating both useful AI-assisted defense and limited harm; no independent enforcement audit is included.

## Facts

- The report covers disruptions during “the last three months” (p. 6), not a measured three-month detection delay. Five operations are described: Bad Grammar, Doppelganger, Spamouflage, IUVM and Zero Zeno. As of May 2024; original provider observations. ^f1
- Ban units vary: Doppelganger involved “four clusters of accounts” (p. 17); Spamouflage and IUVM involved small unspecified numbers (pp. 23,28); Bad Grammar and Zero Zeno unspecified networks/clusters (pp. 13,31). As of May 2024; original account enforcement, no report-wide account total. ^f2
- Some Doppelganger access used a Russia/Czech-linked intermediary; OpenAI says “We’ve disabled this service’s API access” (p. 19). As of May 2024; original claim about the intermediary endpoint, without an exact date or subsequent access test. ^f3
- Zero Zeno acquired replacement social-media accounts: “when those accounts were disabled, the operation acquired new ones” (p. 32). As of May 2024; repeats DFRLab research, not proof of replacement OpenAI accounts. The report links [DFRLab](https://dfrlab.org/); this pass did not separately read its original investigation. ^f4
- OpenAI says tooling reduced “some workflows from hours or days to a few minutes” (p. 9). As of May 2024; self-reported analytical-step speedup, not attack-to-detection or detection-to-ban latency. ^f5

## Views

- OpenAI judges all five campaigns at or below Breakout Scale category 2 and says generated volume did not produce meaningful authentic reach (pp. 6–10). This is an audience-impact assessment, not verified operator cessation. ^v1

## Summary

The report establishes the recurring actor–behavior–content structure of OpenAI's influence reporting. Bad Grammar used Telegram, Doppelganger used multiple teams and distribution channels, Spamouflage combined generated and apparently human-written posts, IUVM produced web articles, and Israel-based STOIC operated the Zero Zeno campaign. For every case, account termination is asserted but exact banned-account numbers and timestamps are absent.

The report describes model-assisted analysis, industry sharing and existing open-source threat research as complementary defenses. It does not identify the initiating signal for each case, so the use of internal analysis tools cannot establish that an automated classifier discovered the operations. Its replacement-account observation concerns downstream social media. Later library reports should be used to establish OpenAI-account recidivism separately.

## Key numbers

- Five operations; four Doppelganger clusters; no exact total of suspended OpenAI accounts (f1–f2).
- Minutes rather than hours/days concerns selected analysis workflows only (f5).

## Methods and limits

Provider prompt/completion review and open-source matching; cases selected for publication. No complete observation windows, per-case initial detector, exact suspension dates, detection rate, false positives or post-ban monitoring interval. Public posts predating discovery do not establish continuous model use.

## 2026-10-19 — codex-2 — gpt-6 (Codex): audience reach

**Provenance.** Re-read the original OpenAI PDF, pp. 22–28, for the Epistemics and persuasion reach question. The later standalone [Doppelganger](https://openai.com/index/disrupting-malicious-uses-of-ai-doppelganger/) and [Spamouflage](https://openai.com/index/disrupting-malicious-uses-of-ai-spamouflage/) web case studies reproduce this same investigation; they are not independent datasets. Existing topics and first-area placement retained.

### Facts

- For identified Doppelganger content, typical 9GAG posts received 5–10 upvotes, mainly from operation-linked accounts, and 15–200 downvotes; OpenAI writes "typical posts received 5-10 upvotes" (p. 22). As of May 2024, original provider public-content matching. Negative reactions show some exposure but not positive persuasion; the observed-post denominator and authenticity method are not fully disclosed. ^c2reach-f1
- On X, OpenAI observed typical posts with "around 1,000 shares, zero replies and zero likes" (p. 22). As of May 2024; original observation. The extreme discrepancy led OpenAI to suspect inauthentic amplification. Shares are not 1,000 authentic people or successful belief change. ^c2reach-f2
- In a Spamouflage thread criticizing Cai Xia, "All ten comments on the original post came from accounts" using the operation's generated content (p. 25, caption). As of April 2024; original matching. This is an example of coordinated comments manufacturing apparent consensus, not ten independent endorsements. ^c2reach-f3
- OpenAI reports that in some observed Spamouflage cases "the only views of their posts came from our investigative team" (p. 28). As of May 2024; original bounded observation, not a zero-audience claim for the entire historical network. ^c2reach-f4

### Views and measurement limits

- OpenAI assigns the activity related to its models in Doppelganger Category 2 (p. 23) and the observed Spamouflage activity Category 2 (p. 28): multiple platforms without substantial authentic breakout. It does not give that rating to every historical operation under those labels. Both are provider assessments based on prompt/completion review plus public posting, with no controlled comparison of AI's incremental effect or measured vote/belief outcome. ^c2reach-v1

