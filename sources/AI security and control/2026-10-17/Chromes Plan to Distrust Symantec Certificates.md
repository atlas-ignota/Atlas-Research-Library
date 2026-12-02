---
type: "source"
kind: "webpage"
title: "Chrome's Plan to Distrust Symantec Certificates"
author: ["O’Brien, Devon","Sleevi, Ryan","Whalley, Andrew"]
issued: "2017-09-11"
publisher: "Google Security Blog"
link: "https://security.googleblog.com/2017/09/chromes-plan-to-distrust-symantec.html"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Chrome's Plan to Distrust Symantec Certificates

**Provenance.** Chrome's consolidated distrust/transition plan, updated 2018-01-31. The helper's extracted text omitted the article; read the actual body recovered from the downloaded HTML template. Also read the [2017-07-27 final-proposal crosspost](https://www.mail-archive.com/dev-security-policy@lists.mozilla.org/msg07426.html), including Darin Fisher's proposal and Gervase Markham's explanation, plus [Chrome 70 Stable release announcement](https://chromereleases.googleblog.com/2018/10/stable-channel-update-for-desktop.html).

**Who is behind it.** Chrome Security authors speak for the browser deciding trust. They attribute the incident record to public investigations and distinguish the 2017 issue from Symantec's 2015 test-certificate episode. This is institutional reasoning and a rollout plan, not an independent effectiveness study.

## Facts

- The plan identifies the trigger: "On January 19, 2017, a public posting" drew attention to questionable issuance (background). Original root-programme account repeating [[Misissued Suspicious Symantec Certificates - Ayer January 2017]]. ^f1
- Chrome 66 would remove trust for old Symantec certificates "issued prior to June 1, 2016" (Information for Site Operators). The announced Stable date was approximately April 17, 2018; schedule, not execution evidence. Original plan, 2017-09-11, updated 2018-01-31. ^f2
- The transition required new issuance under "DigiCert infrastructure" by December 1, 2017; Chrome 70 would end trust in the old infrastructure, with independently operated/audited subordinate exceptions (same section). Original plan; does not independently establish migration completion. ^f3
- The planned Chrome 70 week was October 23, 2018, whereas the official Stable announcement is dated "Tuesday, October 16, 2018" (companion Chrome Releases record). Plan and release differed by a week. ^f4

## Views

- Chrome says delegated issuance without adequate oversight, known deficiencies and repeated problems caused it to "lose confidence in the trustworthiness of Symantec’s infrastructure" (background). This is the root programme's cumulative judgment, not Symantec's concession. ^v1

## Summary

Chrome planned a graduated withdrawal of trust with certificate-age cohorts, developer warnings and time for subscribers to migrate. Certificates from the managed replacement infrastructure would remain usable, while trust in the old infrastructure would end. Following the proposal, Symantec selected DigiCert and announced its intended PKI-business sale instead of building its own replacement infrastructure.

The document is especially useful for clock discipline. January's outside report, the final proposal in July, the broader September announcement, the December issuance transition, and 2018 browser releases are different events. The July crosspost says Google and Mozilla agreed the final old-infrastructure endpoint, while Mozilla's earlier-cohort deadline was still being settled. The October release record corrects the blog's estimated Stable date. None of these is the first historical Symantec incident; the plan expressly cites earlier failures.

## Key numbers

- Public 2017 trigger: January 19; final proposal: July 27; broad announcement: September 11.
- Replacement issuance target: 2017-12-01; Chrome 70 Stable release: 2018-10-16.

## Methods and limits

Primary plan plus companion decision/release records. It does not count all incidents or isolate auditors' contribution. A browser release date does not measure installation of that release across all clients.
