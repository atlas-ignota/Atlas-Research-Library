---
type: source
kind: post
title: "Postmortem of database outage of January 31"
author: ["GitLab"]
issued: "2017-02-10"
publisher: "GitLab"
link: "https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience", "AI infrastructure security"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/GitLab January 2017 Outage - Backup Failure and Restoration Endpoints.md"
---

# Postmortem of database outage of January 31

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: GitLab's retrospective account of its January 31, 2017 incident.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/).

## Who is behind it
GitLab is the affected service operator and publisher of this postmortem. It has direct operational access and reputational/commercial interests; its remediation statements are not independent assurance.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Logical backups were "not there": version mismatch stopped dumps; rejected error emails hid failure. Database disk snapshots were absent (Broken recovery procedures). Source as of 2017-02-10. ^f1
- Copying staging data took "around 18 hours." On February 1, database restoration without webhooks completed at 17:00 UTC; webhook restoration/final checks around 18:00 UTC (Recovering GitLab.com). Source as of 2017-02-10. ^f2
- Loss was "hard to estimate": introduction gives 17:20–00:00 UTC, versus 17:20–23:30 UTC in Data loss impact. Git repositories/wikis survived, but reconstructed projects lacked issues/merge requests (those sections; final Troubleshooting FAQ). Source as of 2017-02-10. ^f3
- LVM snapshots became "every hour"; automated restore tests, ownership and database disk snapshots remained work/proposals. Dumps were temporarily suspended (Improving recovery procedures). Source as of 2017-02-10. ^f4

## Views
GitLab favors recoverability over restricting commands (Improving recovery procedures). Its operational detail is valuable, but the affected operator has reputational/commercial incentives; its assurances lack independent verification here. ^v1

## Summary
The outage account shows how apparently available recovery procedures failed through missing backups and hidden errors. Restoring from staging required a lengthy copy and separate recovery endpoints. The operator's own sections disagree on the precise lost-data interval, which remains explicit. Subsequent proposals and hourly snapshots are distinguished from completed, audited recovery testing.

## Key numbers and locations
- Staging copy about 18 h. Database restoration without webhooks: 1 February 2017, 17: 00 UTC; final procedures around 18: 00 (Recovering GitLab.com; f 2).

## Methods and limits
Operator chronology and root-cause analysis, not controlled testing. Linked issue completion and raw logs were not audited. Historical accidental-loss recovery is not adversarial eradication or current readiness.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Reread the original postmortem’s Timeline, Data loss impact and recovery-policy discussion on October 17, 2026, after a parallel reader located the relevant passages. This adds the initiating authorized-engineer action; it does not resolve the lost-data endpoint discrepancy already recorded.

### Additional facts

- At roughly 23:30 UTC on January 31, 2017, an engineer trying to restore replication deleted the database directory “on the primary instead” of the secondary (Timeline). Original incident account, published February 10, 2017; read October 17, 2026. ^c1-20261017-mpa-f1
- The command was stopped within seconds but “around 300 GB” had been removed (same Timeline passage). Same incident/source dates; original approximate data-volume claim, not the volume of ultimately unrecoverable customer data. ^c1-20261017-mpa-f2

### Views and limits

GitLab’s recovery-policy preference is already recorded above. This incident establishes one engineer’s mistaken execution and destructive scope, not the absence or bypass of a required second-person approval. No approval record or emergency-use denominator is supplied. ^c1-20261017-mpa-v1
