---
type: source
kind: post
title: "The impact of the Salesloft Drift breach on Cloudflare and our customers"
author: ["Zaman, Sourov","Strubhart, Craig","Bourzikas, Grant"]
issued: 2025-09-02
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/response-to-salesloft-drift-incident"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Compromised incident-response channels and identity trust","Attacks on AI infrastructure and model weights","AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The impact of the Salesloft Drift breach on Cloudflare and our customers

**Provenance.** Victim's original investigation account; stolen support fields, token search and response boundaries read.

**Who is behind it.** Cloud provider reporting its own supplier-mediated breach; reputational interests, no full public forensic dataset.

## Facts

- Attackers could "successfully exfiltrate the text fields of support cases" through stolen Drift OAuth access (The Salesloft Drift breach). August 12–17, 2025; original victim findings. ^f1
- Cloudflare found "104 Cloudflare API tokens" (opening summary), rotated them and identified no suspicious use. As of September 2, 2025; original analysis; core services/infrastructure unaffected. ^f2

## Views

- Cloudflare recommends avoiding secrets in support tickets and limiting integrations; proposed controls are not an efficacy trial. ^v1

## Customer reconstruction and first-public-notice date — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance.** Reread original chronology, particularly August 17/20/23. Existing topics retained.

- Cloudflare says Salesloft "published a notice on their website" August 20 before Cloudflare was individually notified August 23 (August 20/23 timeline). Original victim record as of September 2, 2025. ^c2scope20261015-f1
- After the attacker deleted its exfiltration job, Cloudflare reconstructed the attack from "residual logs" (August 17 timeline). This is customer-side reconstruction, rather than untested acceptance of the supplier's report. ^c2scope20261015-f2

**Limit.** Its evidence verifies access to its own Salesforce case text. It does not independently establish the full Salesloft victim count or the August 28 Workspace expansion.

## Machine-identity detection evidence — 2026-10-16, codex-2, gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the original Cloudflare report's breach description, complete dated attack/response chronology and recommendations using the helper. First-party victim account; all its times are UTC.

### Facts

- Cloudflare explicitly identifies its discovery channel: "Our response to this incident began when Salesforce and Salesloft notified us of unusual Drift-related activity" (August 23 timeline). Original victim record as of September 2, 2025. This credits supplier/provider notification; the text does not establish a preceding Cloudflare automated alert. ^c2nhi20261016-f1
- The reconstructed first successful access was August 12 at 22:14 using "a stolen credential used by the Salesloft integration" (August 12 timeline); final bulk exfiltration began August 17 at 11:11:56 and took "just over three minutes" (August 17). Original retrospective log reconstruction, as of September 2, 2025. ^c2nhi20261016-f2
- Despite API-job deletion, "our team was able to reconstruct the attack from residual logs" (August 17). This is retrospective evidence recovery, not timely detection during the roughly three-minute export. Original victim findings, as of September 2, 2025. ^c2nhi20261016-f3
- The August 20 vendor revocation preceded notification: "Cloudflare had not yet been notified, and we had no indication that this vendor action might relate to our environment" (August 20). Original victim account as of September 2, 2025. ^c2nhi20261016-f4

### Detection measures and limits

| Measure | What this source establishes |
|---|---|
| Discoverer | Cloudflare became aware through Salesforce/Salesloft August 23 notification. The initial campaign discoverer and their first alert time are not identified here. |
| Ground truth | Cloudflare's post-notification reconstruction of its own tenant, including integration authentication, API queries, bulk job and residual logs. No public labelled detector test. |
| Detection rate / false-alarm rate | Neither reported. One reconstructed victim is not a recall denominator. |
| Time to awareness | August 12→23 is 11 calendar days from first successful access to notification; August 17→23 is six calendar days after final export. These are date differences, not measured alert latency; notification time-of-day is absent. |

**Views.** Cloudflare interprets API-limit reconnaissance as preparation to avoid detection and recommends monitoring large exports/unfamiliar logins. The source supplies no test that such monitoring would catch this activity. ^c2nhi20261016-v1

**Limit.** The 104 rotated Cloudflare API tokens are credentials found in stolen case text, with no suspicious usage identified; they are not 104 detected misuse episodes or evidence of a perfect negative detection rate.
