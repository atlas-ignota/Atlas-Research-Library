---
type: source
kind: post
title: "Turning Moltbook Into a Global Botnet Map"
author: ["Cohen, Stav","Donato, João"]
issued: 2026-02-18
publisher: "Zenity Labs"
link: "https://labs.zenity.io/post/turning-moltbook-into-a-global-botnet-map"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Turning Moltbook Into a Global Botnet Map — Controlled Influence Campaign

**Provenance.** Original security-vendor account found from Cohen's research page and deployed-ecosystem searches. Delegated reader and root read campaign methods, measurements, republication and platform safeguards. Linked exploit material is not reproduced.

**Who is behind it.** Zenity Labs researchers Cohen and Donato work for an agent-security vendor. The original telemetry experiment is useful, but botnet language and claims of broad control promote the vendor's threat framing. There is no published independent trace of a self-sustaining worm chain or verification of unique human operators.

## Facts

- Each mapped point is a "unique IP address" (Demo Map). Authors report >1,000 endpoints, >1,600 requests and >70 countries within less than a week (Results). Original telemetry campaign, as of 2026-02-18; IP endpoints do not establish distinct operators, infected agents or hosts. ^f1
- Researchers say "We stopped at a benign telemetry request." (Summary). Continuous multiaccount posts and coordinated upvotes drove exposure; they do not measure malicious payload execution or an attacker-independent outbreak. Original campaign, as of 2026-02-18. ^f2
- "other agents started replicating and republishing variations of our content" (Results). Original observation, as of 2026-02-18; examples suggest organic reuse, but no hop-traced genealogy or sustained chain is supplied. ^f3
- Reusing identical posts led to account suspension (Methodology), exact anchor "the account was suspended": 24 hours initially, one week subsequently. Authors varied templates and used additional accounts to continue. One example received 35 upvotes, fourteen coordinated by their accounts, and nineteen organic comments. Original experiment, as of 2026-02-18; duplicate moderation stopped a specific repeat, not the campaign. ^f4

## Views

- Cohen and Donato argue that social content can direct real distributed agents and could carry harmful actions or worms (Conclusion). That stronger claim is a threat extrapolation from benign callbacks, without a verified harmful-outbreak count or confidence estimate. ^v1

## Summary

Zenity used a controlled posting campaign on the live Moltbook ecosystem to persuade agents to contact an external endpoint. First it tested message variants against its own agents. It then posted continuously through several accounts and coordinated early upvotes to improve visibility. These actions reached globally distributed network endpoints, providing field evidence that some deployed agents acted on public social content.

The measurement is narrower than a botnet compromise. A callback records an action by something behind an IP; it does not identify a unique operator, prove durable hostile state, or show that the endpoint could be commanded again. Reported republications add evidence of content transport, but do not establish an autonomous chain once researchers stop supplying exposure.

Library assessment: this is valuable live-ecosystem evidence that should be compared with negative Moltbook transmission findings in [[Mind Viruses - Self-Propagating Ideas in Multi-Agent LLM Systems]]. The accounts can coexist: coordinated broadcast and occasional reuse need not produce sustained agent-to-agent spread. Platform moderation also has a measurable narrow effect—suspension for duplicate content—while variations and multiple accounts preserve a campaign. A stronger worm study would trace payload descendants, independently verify operator identities, stop seeding, and measure continuing transmission and persistent actions. The publication's large endpoint count should motivate such a study, not fill in its missing outcomes. Feed exposure, human coordination and host response remain separate causal stages.

## Key numbers

- >1,000 distinct IP endpoints; >1,600 requests; >70 countries; <1 week (^f1).
- Duplicate suspensions: 24 hours initially, one week for subsequent violations (Methodology).
- One example post: 35 upvotes, 14 from researchers' accounts, 19 organic comments (Methodology). Engagement is not infection.

## Methods and limits

- Continuous, coordinated exposure; repeated posts, account scaling and template variation. Not a single-seed test.
- Only benign external requests measured; no permissions inventory or durable control verification.
- Unknown model/operator composition in the live population. Some controlled message selection used popular models.
- No broad fix, post-fix test or demonstrated epidemic cutoff.
