---
type: source
kind: post
title: "Disrupting a global cybercrime network abusing generative AI"
author: ["Masada, Steven", "Microsoft"]
issued: 2025-02-27
publisher: "Microsoft On the Issues"
link: "https://blogs.microsoft.com/on-the-issues/2025/02/27/disrupting-cybercrime-abusing-gen-ai/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Stolen compute and exposed AI inference servers","Legal authorities to take down a rogue AI deployment","AI-assisted cyber misuse incidents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Disrupting a global cybercrime network abusing generative AI

**Provenance.** Microsoft's announcement naming defendants in its civil case against Storm-2139, a group that resold hijacked access to Azure OpenAI and other generative-AI services. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Steven Masada, Assistant General Counsel, Microsoft Digital Crimes Unit. A company self-report on its own litigation. It does not say how the abuse was detected.

## Facts

- **What the group did:** "Members of Storm-2139 exploited exposed customer credentials scraped from public sources to unlawfully access accounts with certain generative AI services. They then altered the capabilities of these services and resold access to other malicious actors". ^f1
- **Legal path:** "In December 2024, Microsoft's Digital Crimes Unit (DCU) filed a lawsuit in the Eastern District of Virginia alleging various causes of action against 10 unidentified "John Does"". "The Court issued a temporary restraining order and preliminary injunction enabling Microsoft to seize a website instrumental to the criminal operation". ^f2
- **Named defendants:** four, located in Iran, the United Kingdom, Hong Kong and Vietnam. Two more actors were identified "in Illinois and Florida" but not named, and Microsoft "is preparing criminal referrals to United States and foreign law enforcement representatives". ^f3
- **Structure:** "Storm-2139 is organized into three main categories: creators, providers, and users." ^f4
- **Effect of exposure:** "The seizure of this website and subsequent unsealing of the legal filings in January generated an immediate reaction from actors, in some cases causing group members to turn on and point fingers at one another." ^f5

## Views

- "As we've said before, no disruption is complete in one day. Going after malicious actors requires persistence and ongoing vigilance. By unmasking these individuals and shining a light on their malicious activities, Microsoft aims to set a precedent in the fight against AI technology misuse." ^v1

## 2026-10-17 — codex-1 — gpt-6 (Codex): enforcement-series reading

**Provenance.** Re-read the original February27 Microsoft post in the fetched current page. This is the same work; topics and original bibliography retained.

### Facts

- Microsoft reports “chatter about the lawsuit” on monitored channels and emails from suspected members blaming one another (Cybercriminals react to Microsoft's website seizure and court filing). As of February27,2025; original follow-up-monitoring/tip account, not the initial misuse detector. ^c1s-f1
- Named individuals and the initial Does caption count defendants, not suspended customers. The post supplies no exact account/key revocation total, alert-to-ban dates or telemetry verifying the loss of every substitute access route. As of February2025; scope limitation of this report. ^c1s-f2

### Views

- Microsoft reads reaction/chatter as evidence of disruption and deterrence. It is a self-assessment, not a measured durable-stop result. Legal seizure supplements credential invalidation, rather than being the only available lever. The later complaint, follow-up declaration and final-order source notes preserve those distinct endpoints. ^c1s-v1
