---
type: source
kind: post
title: "Detecting and preventing distillation attacks"
author: ["Anthropic"]
issued: 2026-02-23
publisher: "Anthropic"
link: "https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting and preventing distillation attacks

**Provenance.** Original provider report; campaign counts, attribution, adaptation and defensive response read.

**Who is behind it.** Affected model vendor with privileged telemetry and commercial/geopolitical interests; attribution not independently replicated.

## Facts

- Anthropic reports "over 16 million exchanges" through "approximately 24,000 fraudulent accounts" (opening). As of February 23, 2026; original provider campaign figures. ^f1
- The route used "fraudulent accounts and proxy services" (What we found). Same date; provider attribution to DeepSeek, Moonshot and MiniMax. ^f2

## Views

- Anthropic attributes the campaigns with high confidence using metadata and infrastructure evidence; argues for stronger provider coordination and export controls. Student-model gains are not measured here. ^v1

## 2026-10-17 — codex-1 — gpt-6 (Codex): enforcement-series reading

**Provenance.** Read the original February23 article in its fetched text for account replacement and attribution methods. It includes an example prompt addressed to an AI reader; that example is excluded here and from the full-text reproduction. Full text: Anthropic industrial distillation campaigns (February 2026) - Full text.

### Facts

- Attribution uses IP/request/infrastructure correlation and “in some cases corroboration from industry partners” (What we found). As of February23,2026; original provider investigation, not a claim that all campaigns began with outside tips. ^c1s-f1
- Anthropic's proxy-network description states: “When one account is banned, a new one takes its place” (How distillers access frontier models). As of February2026; original qualitative account-replacement claim. No measured recovery interval or count of replacements is given. ^c1s-f2
- MiniMax's “within 24 hours” pivot followed Anthropic releasing a new target model during an active campaign (MiniMax section). As of February2026; original adaptation timing, not post-suspension migration or ban-to-return latency. ^c1s-f3
- Approximately24,000 fraudulent accounts across the campaigns, and a proxy network with more than20,000 simultaneous accounts, are access-pool figures rather than totals of banned accounts; the cohorts may overlap (overview/How distillers access). As of February2026; original provider estimates, no precise ban date or total. ^c1s-f4

### Summary and limits

The post describes high-confidence attribution of three industrial distillation campaigns using synchronized activity and metadata, with some external corroboration. Account networks span direct and third-party routes; the stated replacement mechanism weakens a single-account intervention. New behavioral classifiers and strengthened verification are responses, without measured recall, false positives or verified durable endpoint. Detecting MiniMax while it was still active establishes sequence, not a calendar detection-to-ban interval. The post's export-control recommendation is advocacy by a commercially affected developer, not an enforcement-effect estimate.

## 2026-10-17 — codex-2 — gpt-6: relay-market reading

**Provenance.** Re-read original fetched February 23 article for proxy intermediation and responses. It contains an experimental prompt addressed to a model; that prompt is excluded from this addition. Existing topics and earlier findings retained.

### Facts

- Anthropic says the proxy architecture distributes traffic across its API and third-party cloud platforms, "mixing distillation traffic with unrelated customer requests" (How distillers access frontier models). As of February 23, 2026; original qualitative provider account. Mixing means not every request or customer behind a suspect proxy is attributed to the named distillers. ^c2relay-f1
- Anthropic reports stronger verification for "educational accounts, security research programs, and startup organizations" (How we're responding). Same date; original controls statement identifying commonly abused signup channels. No channel-specific ban totals, recall or verified loss of access. ^c2relay-f2

## 2026-10-18 - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance of addition.** Re-read How we're responding in the original February 23 article, as well as its attribution paragraph. The article contains an example prompt aimed at an AI reader; that example is excluded here.

### Facts

- Anthropic states: "We are sharing technical indicators with other AI labs, cloud providers, and relevant authorities" (How we're responding, Intelligence sharing). As of February 23, 2026; original provider claim of an ongoing exchange, not just an intention or agreement announcement. ^c1is-f1

### Methods and limits

The recipient classes and artifact type are explicit, but individual recipients, transmission dates, mechanism and resulting action are not. This statement does not identify FMF, CISA or NCSC as the route or recipient. The earlier partner-corroboration finding supports incoming information for attribution but is not independent verification of this outgoing share.
