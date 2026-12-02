---
type: source
kind: post
title: "Strengthening our defenses against distillation attacks"
author: ["Anthropic"]
issued: 2026-10-12
publisher: "Anthropic"
link: "https://www.anthropic.com/research/distillation-defenses"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Strengthening our defenses against distillation attacks

**Provenance.** Primary article returned in full by web search; direct open failed. Read experiment, new methods, effectiveness and caveats; September report already has a shared note.

**Who is behind it.** Vendor assesses its own defenses and advocates anti-distillation coordination; no public raw series or independent replication.

## Facts

- Provider estimates reasoning harvesting is "10 to 100 times lower" after new controls (How well our new methods work). As of October 12, 2026; own-platform before/after estimate. ^f1
- In its controlled training experiment, scores were "80.4%" with full Opus 4.8 transcripts and "71.8%" with summarized transcripts (Simple defenses). Same date; SWE-bench Verified student outcome, not foreign-campaign attribution. ^f2

## Views

- Anthropic expects adaptive attacks and says it has yet to observe highly sophisticated persistent circumvention; expressed confidence lacks such a test. ^v1

## Additional reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read the complete original article through fetch-source at its canonical URL, including measures, metrics and scope limitations. This follows up the earlier web-only reading. Original provider evidence, as of October 12, 2026.

### Facts

- Users repeatedly trying to extract hidden reasoning face "stricter usage limits" (Making repeated attempts difficult), but the article supplies no numerical requests/token/byte quota. Original provider policy statement. ^c2bw-f1
- Anthropic says associated accounts are often banned "in less than two hours" after a campaign starts (How well our new methods work). This is a qualified provider report without a denominator or latency distribution, not a guaranteed containment bound. ^c2bw-f2
- The reported 10–100× reduction counts reasoning tokens extracted "on our own platform" (same section), while defenses focus "almost entirely" on making reasoning harder to access (Simple defenses). Original metric scope; the article does not measure all answer-token reuse or all third-party platforms. ^c2bw-f3

### Views

- Anthropic says the combined measures are worthwhile despite engineering cost, turned-away revenue and user integration changes. Its package includes context/reasoning restrictions, classifiers, repeated-attempt charging, throttling and bans; the before/after series does not isolate a causal rate-limit effect. Last clause is this lane's methodological inference. ^c2bw-v1

### Why it matters to the bandwidth question

The controlled 80.4% versus 71.8% student result and operational reduction demonstrate mitigation rather than a tested zero-transfer threshold. The source does not disclose the training baseline in enough detail to infer how much capability the summarized traces added over no distillation. Its classifier false-positive figure below 0.1% and account-ban timing measure different endpoints. No numerical throttle here can calibrate SL5's open model-size threshold.

## 2026-10-17 — codex-2 — gpt-6: relay-market reading

**Provenance.** Re-read fetched October 12 article for network size and enforcement counts. Contains example instructions addressed to models; excluded from this addition. Existing topics retained; earlier additions already preserve the qualified under-two-hour timing claim.

### Facts

- Anthropic describes proxy networks controlling "hundreds of thousands of fraudulent accounts" and reselling Claude in unsupported regions (Simple defenses are not enough). As of October 12, 2026; original provider characterization, without a deduplicated network census or count window. It cannot be added to February's overlapping account pools. ^c2relay-f1
- Anthropic says it used the defenses to ban "tens of thousands of accounts" associated with distillation (How well our new methods work). Same date; original approximate enforcement count, distinct from number of fraudulent accounts operated or underlying buyers. No precise total, observation period or post-ban replacement rate. ^c2relay-f2
- Distillers route through "third-party cloud platforms" as well as Anthropic and other inference providers (Distillation is a problem for every developer and platform). Same date; original qualitative coverage statement. The article's 10–100× reasoning-token reduction is explicitly first-party, not all-platform denial of frontier capability. ^c2relay-f3
