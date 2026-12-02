---
type: "source"
kind: "post"
title: "Have it both ways: stay discoverable in search while disallowing AI training"
author: ["Becker, Bryan"]
issued: "2026-09-15"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Have it both ways: stay discoverable in search while disallowing AI training

**Provenance.** Read Cloudflare's September 15, 2026 update after checking whether July 2025 defaults remained current. Current retrieved text includes migration rules and a new-domain configuration table.

**Who is behind it.** Cloudflare develops the controls and negotiates commitments with crawler operators. Its operator assurances are attributed claims, not independently measured training compliance.

## Facts
- New domains are "offered one of two preset configurations" (Recommendations for new domains). The table permits Search, Training and Agent for non-ad-monetized sites; ad-monetized sites permit Search, use Disallow AI Training, and block Agent on pages with ads. Preferences remain changeable. Original September 15, 2026 product design; this supersedes a blanket shorthand for new-domain defaults. ^f1
- Under Disallow AI Training, recognized Accountable mixed-use crawlers may continue for search while a no-training robots preference is published; "Every other training crawler is blocked" (New security setting options). Thus a preference honored by a mixed-use operator is different from an edge refusal. Original design. ^f2
- Accountable status includes both available features and future undertakings: "capabilities available today with time-bound commitments" (Why asking isn't enough). Apple, Google and Microsoft are named. This does not demonstrate all commitments are implemented or honored. Original vendor claim. ^f3

## Views
- Becker argues separating use preferences can preserve search discoverability while protecting content incentives. Neither downstream training exclusion nor open-content effects are evaluated. ^v1

## Summary
The September update changes the meaning and scope of Cloudflare's controls. A new-domain preset now depends on advertising, and legacy settings migrate according to stated rules. Disallow AI Training combines publishing a preference for accountable mixed-use crawlers with blocking other training crawlers. Block can instead refuse mixed-use crawlers entirely, also affecting search.

## Key numbers
- Product update September 15, 2026; no outcome sample retained.

## Methods and limits
Specification and vendor assurances, not a compliance audit. The update should qualify historical descriptions in [[Cloudflare July 2025 - Default AI crawler blocking]], rather than rewrite that announcement.
