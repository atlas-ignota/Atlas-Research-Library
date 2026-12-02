---
type: "source"
kind: "webpage"
title: "Zeabur October 2026 security incident (preliminary report)"
author:
  - "Lin, Yuanlin"
issued: "2026-10-19"
publisher: "Zeabur"
link: "https://zeabur.com/blogs/october-2026-security-incident"
accessed: "2026-11-05"
tier: 2
areas:
  - "AI infrastructure security"
  - "Cyber and infrastructure resilience"
topics: ["Provider credential incidents and residual access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Zeabur October 2026 security incident (preliminary report)

## Provenance
Zeabur's preliminary incident article, identified through the Escher draft. Read the event chronology, certainty definitions and correction of the August assurance on 2026-11-05; raw logs and infrastructure were not inspected.

## Who is behind it
Yuanlin Lin writes for the affected platform operator, Zeabur. The provider has primary operational records and a reputational interest in the account. It calls the investigation ongoing and distinguishes confirmed logs, assessments, unconfirmable events and hypotheses.

## Facts
- Zeabur says the replacement key installed October 15 at 15:40 entered the 16:00 backup and was used at 20:30. Backup access was deleted at 18:51 and affected credentials rotated again at 21:47. Both backup capture and later key use are confirmed, but "whether the attacker downloaded that backup is assessed" (What happened, paragraph following Figure 1). All times UTC; original preliminary account, October 19, 2026. ^f1
- Zeabur disabled the old GCP key at 17:17; the attacker "used this new key at 17:28" to add an SSH key, and Zeabur disabled the new key at 17:31 (Path B: GCP Dedicated Servers). All times October 15 UTC; the new production key had been obtained at 15:05. Original account. ^f2
- The August credential rotation omitted the cluster administrator tokens and AWS keys used in October. Correcting its previous assurance that all internal administrator keys had been rotated, Zeabur states "That statement was incomplete" (Relation to the August incident, Why it still happened). Original correction, October 19, 2026. ^f3

## Views
- Zeabur attributes the incident to plaintext long-lived administrative credentials usable from the public internet and recommends replacing affected secrets (Summary; Why it happened). It also says later key use does not show backups remained downloadable after deletion of backup access. This distinction follows from possible prior acquisition of the replacement credential. ^v1

## Summary
Zeabur reconstructs two intrusion paths that converged inside its internal network and enabled database access. Its timeline shows why rotating one credential or disabling one path can leave another usable. An older GCP key was disabled before a separately acquired production key was used to add SSH access. A newly installed credential also entered a routine backup and was subsequently used, requiring another rotation.

The provider is unusually explicit about evidential status. It calls the new key's capture in a backup and later unauthorized use confirmed, but describes the attacker's downloading that backup as assessed. Therefore the later use cannot by itself establish that backup access still worked after it was deleted. The article also corrects an earlier assurance about the scope of August rotation: credentials used in October had been missed.

This is a preliminary operator investigation, not an independently validated eradication report. It supports a concrete account of incomplete rotation and replacement-secret exposure, while leaving the origin of some credentials and parts of the wider access scope unresolved.

## Key numbers
- October 15 UTC: replacement key 15:40, backup 16:00, backup access deleted 18:51, key used 20:30, affected credentials rotated 21:47 (What happened).
- Old GCP key disabled 17:17; new-key SSH addition 17:28; new key disabled 17:31 (Path B).

## Methods and limits
Provider log-based reconstruction with explicit uncertainty labels; no independent log inspection or post-revocation rejection testing. Different credentials and access paths must not be merged into one revocation clock.
