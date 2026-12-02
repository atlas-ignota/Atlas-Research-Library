---
type: "source"
kind: "post"
title: "Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators"
author: ["Hanley, Mike"]
issued: "2022-04-15"
publisher: "The GitHub Blog"
link: "https://github.blog/news-insights/company-news/security-alert-stolen-oauth-user-tokens/"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security alert: Attack campaign involving stolen OAuth user tokens issued to two third-party integrators

**Provenance.** Original GitHub security disclosure, updated April 18/22/27, found from its May npm follow-up. Read the complete article body through fetch-source. Same incident as [[npm security update Attack campaign using stolen OAuth tokens]], with an earlier, distinct disclosure of discovery mechanics.

**Who is behind it.** Mike Hanley reports for GitHub, both the identity/repository platform operator and owner of victim npm. First-party access to logs, but reputational incentives; no public raw event corpus or independent sensitivity audit.

## Facts

- The initial discovery was "on April 12 when GitHub Security identified unauthorized access to our npm production infrastructure using a compromised AWS API key" (Impact to GitHub.com and npm). As of April 15, 2022; original operator/victim finding. The exact first alert, first AWS-use time and whether the initial trigger was automated are not published. ^f1
- Investigators inferred the AWS key came from private npm repositories downloaded with stolen third-party OAuth authority; they discovered "the broader theft of third-party OAuth tokens" on "the evening of April 13" (same section). As of April 15, 2022; original investigation/inference, not direct proof of the original token-theft mechanism. ^f2
- GitHub's platform-wide retrospective sequence was API authentication, organization listing, selected repository listing and cloning (April 27 update). The notification claim covers "each affected user for whom we were able to detect abuse" (same update). As of April 27, 2022; original provider analysis, conditional on observable evidence. ^f3
- GitHub reported repository-content notifications completed by April 18 at 21:30 UTC, repository-listing notifications April 22 at 19:33 UTC, and final expected notifications in progress April 27 at 17:00 UTC (dated updates). Original provider chronology, as of those dates. These are disclosure milestones, not times when each abuse was first detected. ^f4

## Views

- GitHub has "high confidence" the stolen Heroku/Travis-CI OAuth tokens were abused across dozens of organizations, and interprets selective listing/cloning as targeted attacks (original disclosure; April 27 update). It recommends log review and pruning integrations; no efficacy trial supports a general detection probability. ^v1

## Summary

This first-party incident report describes a successful discovery of non-human credential abuse, but the discovered activity was a downstream AWS-key intrusion. Investigators then traced back to stolen third-party OAuth tokens used to download repositories. The report therefore supplies a detector's discovery boundary: the presence of OAuth/audit records enabled later campaign reconstruction, while the source does not establish that OAuth behavioural monitoring originally caught it.

The operator used its platform-wide records to enumerate suspicious authentication, organization listing, selective repository listing and cloning. Notifications expanded in stages for content theft and metadata listing. The wording remains limited to activity GitHub could identify, so the notified population cannot establish recall. Likewise, the next day's broader-campaign recognition says something about investigation speed without dating the original credential theft or first malicious token call.

## Detection measures

| Measure | Result and ground truth |
|---|---|
| Detector/discoverer | GitHub Security, victim/owner of npm and provider of the repository platform; exact initial alert mechanism unspecified. |
| Ground truth | First-party retrospective investigation, not an exhaustive labelled population of valid/abusive requests. |
| Detection rate / false-alarm rate | Neither published. Dozens of victim organizations is an impact description, not a sensitivity denominator. |
| Time to detection | April 12 discovery date only; first malicious AWS/OAuth-use timestamps absent. April 13 evening broader recognition is an investigation milestone. |

## Methods and limits

One disclosed campaign; no attack-injection test, attack-attempt denominator, benign request denominator, or known false-negative census. The later May report revises initial uncertainty about stolen npm artifacts and is linked above. Human-delegated OAuth tokens are machine-usable authority, but this is not a service-account-only cohort.
