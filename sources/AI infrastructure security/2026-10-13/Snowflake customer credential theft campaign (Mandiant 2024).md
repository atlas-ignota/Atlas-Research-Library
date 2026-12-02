---
type: source
kind: post
title: "UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion"
author: ["Mandiant"]
issued: 2024-06-10
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion

**Provenance.** Original incident-response and threat-intelligence account; introduction, credential-exposure and contractor sections read.

**Who is behind it.** Google-owned incident responder investigating with Snowflake; provider reputational interests and no full victim census.

## Facts

- Observed compromises used "stolen customer credentials" (Introduction). As of April–June 2024; original findings concern customer instances, not a breach of Snowflake enterprise infrastructure. ^f1
- Investigators notified "approximately 165 potentially exposed organizations" (Introduction). As of June 10, 2024; this is a notification count, not 165 verified breaches. ^f2
- Some initial infections occurred on "contractor systems" (Contractor Accounts); credential exposure was identified in at least 79.7% of leveraged accounts (Credential Exposure). As of June 2024; original analysis. ^f3

## Views

- Mandiant recommends MFA, credential rotation and trusted-location restrictions; its causal explanation emphasizes ordinary account hygiene. No control-effect experiment. ^v1

## Scope growth, evidence holders and public clock — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance.** Reread introduction/campaign overview and credential analysis from the original helper-fetched article. Existing topics retained.

- Mandiant first received records in April, notified a victim and investigated its Snowflake instance; broader intelligence led it to contact Snowflake May 22 (Introduction). The June 10 count is "approximately 165 potentially exposed organizations", not 165 confirmed successful breaches. Original responder chronology. ^c2scope20261015-f1
- The work says "every incident Mandiant responded to" in this campaign traced to compromised customer credentials (Introduction). This supports the inspected engagements' mechanism, not a census of every possible Snowflake incident. Original investigation conclusion as of June 10, 2024. ^c2scope20261015-f2

**Comparison.** [[Snowflake 2024 disclosures - Scope growth without a verified platform reversal]] preserves the CISO's earlier vague population and unchanged platform-cause position. May 31 crosspost→June 10 count is ten days, or eleven from the embedded May 30 guidance. New victim intelligence came through Mandiant, affected customers and joint work with Snowflake. No identified evidence here forces a reversal of the platform-breach exclusion, and the original supplies no numerical ceiling that 165 exceeds.

## Machine-identity detection evidence — 2026-10-16, codex-2, gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the original Mandiant introduction, campaign overview, credential/contractor analysis, attacker workflow and outlook through the helper. This account does not separate human and service-account performance.

### Facts

- Discovery began outside the affected customer's routine monitoring: "In April 2024, Mandiant received threat intelligence on database records" subsequently traced to a victim's Snowflake instance; "Mandiant notified the victim" and was engaged to investigate (Introduction). Original responder record as of June 10, 2024. The origin of the intelligence is not identified as a specific customer alert or attacker disclosure. ^c2nhi20261016-f1
- Mandiant contacted Snowflake on May 22 after intelligence revealed a broader campaign; the report counts "approximately 165 potentially exposed organizations" notified jointly (Introduction). Original responder/provider findings as of June 10, 2024. Notification count is not detector recall or a confirmed-breach count. ^c2nhi20261016-f2
- Accounts lacked MFA and valid stolen credentials enabled access; initial access used the web UI, SnowSQL, FROSTBITE and DBeaver (Campaign Overview; Reconnaissance). The account describes "Contractor Accounts" and infostealer infections on contractor laptops. Original investigation as of June 10, 2024; it never supplies a service-account-specific cohort or authentication-type breakdown. ^c2nhi20261016-f3

### Detection measures and limits

| Measure | What this source establishes |
|---|---|
| Discoverer | Third-party responder Mandiant's threat intelligence led to initial victim notification, followed by joint provider investigation. |
| Ground truth | Incident-response engagements plus intelligence and Snowflake analysis; no public labelled complete attempted/benign population. |
| Detection rate / false-alarm rate | Neither reported. Prior credential exposure in at least 79.7% of leveraged accounts is an exposure fraction, not monitoring sensitivity. |
| Time to detection | April intelligence and May 22 campaign escalation are dates, but first malicious-use and first-alert times for a matched account are not supplied. No measured TTD. |
| Identity scope | Valid customer credentials, including contractor-related exposure; automated access tools alone do not establish that compromised accounts were non-human identities. |

**Views.** Mandiant describes missed opportunities to rotate exposed credentials and apply MFA/network allow lists. These are causal/security recommendations, not an evaluation of anomaly detection. ^c2nhi20261016-v1
