---
type: "source"
kind: "post"
title: "More details about the October 4 outage"
author: ["Santosh Janardhan"]
issued: "2021-10-05"
publisher: "Facebook Engineering"
link: "https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
reviewed-url: "https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/"
---

# More details about the October 4 outage

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full English post read; byline verified in the official Spanish edition.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/>).

## Who is behind it
Facebook’s first-party engineering account by Santosh Janardhan: operational knowledge with reputational incentives.

## Facts
- The account reports primary and "out-of-band" access down, alongside DNS-dependent internal-tool failures; engineers went onsite (paras. 11–13). As of 2026-10-15 reading; original source account. ^c2i1209-24-f1
- Physical/system security required "extra time" to activate secure access before restoring the backbone (paras. 12–13). As of 2026-10-15 reading; original source account. ^c2i1209-24-f2
- Prior drills covered service, data-center or regional failures, never total backbone loss. Controlled service restart proceeded "without any further systemwide failures" (paras. 15–16). As of 2026-10-15 reading; original source account. ^c2i1209-24-f3

## Views
Janardhan judges stronger routine security worth slower recovery (para. 18), and credits earlier exercises with supporting restart. These are informed operational judgments, not quantified net-benefit or causal estimates. ^c2i1209-24-v1

## Methods and limits
Next-day operator retrospective, without raw telemetry, drill counts or delay decomposition. The out-of-band label does not establish independent failure domains; the precise dependency causing its failure is not specified. Restoring backbone connectivity preceded managed service restart. Proposed broader exercises were not yet demonstrated. No independent audit or adversarial-recovery test.

## Summary

Facebook's next-day engineering account explains how the October 2021 backbone outage removed normal and out-of-band administration while DNS-dependent tools also failed. Engineers needed physical access, and secure entry procedures took additional time. Prior failure exercises supported controlled restart, although none had covered global backbone loss. The case is useful for identifying common dependencies in recovery arrangements and exercise scope; it does not establish an independently measured security-versus-recovery tradeoff.

## Key numbers

- Global backbone-loss exercise had not previously been run (storm-drill paragraph).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at unnumbered post, access-recovery paragraphs and following paragraph. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Reread the original English post’s maintenance-command and recovery-access paragraphs on October 17, 2026; English byline directly identifies Santosh Janardhan. This adds the initiating operation to existing recovery evidence.

### Additional facts

- During routine maintenance, “a command was issued” to assess global backbone capacity but instead disconnected Facebook data centers globally (paragraph beginning This was the source). Incident October 4, 2021; original account October 5, read October 17, 2026. ^c1-20261017-mpa-f1
- The command should have been caught by automated auditing, but “a bug in that audit tool” prevented it being stopped (same paragraph). Same event/source dates; original operator account of a failed preventive software guardrail. ^c1-20261017-mpa-f2

### Methods and limits

The article does not identify how many humans issued or approved the command, or establish a two-person approval failure. Its automated command-audit failure is different from a human approver being bypassed. It gives no emergency-access use rate. The existing recovery facts remain separate from initiation.

## Reading — 2026-10-17 — codex-2 — gpt-6

**Provenance.** Read the complete October 5 English engineering post from the official site via fetch-source. This addition concerns response dependencies during the October 4, 2021 incident; the existing topics are retained. Janardhan is the affected operator's engineering executive, with first-hand access and reputational incentives.

### Facts

- DNS loss broke investigation and recovery tools: "the total loss of DNS broke many of the internal tools" (paragraph beginning All of this happened very fast). October 4, 2021; original operator account published October 5. ^c2-20261017-dep-meta-f1
- Both remote access paths failed: "Our primary and out-of-band network access was down" (next paragraph). Engineers went to data centers and activated secure onsite access before confirming and repairing the backbone. Same incident/publication dates; original account. ^c2-20261017-dep-meta-f2
- Secure access imposed "extra time" (same paragraph). The source supplies no minutes, dispatch/arrival times, or allocation of the overall outage to this obstacle. Same dates; operator's causal claim, without a quantified counterfactual. ^c2-20261017-dep-meta-f3

### Views

- Janardhan accepts the security/recovery tradeoff and proposes broader failure exercises. His reasoning is that routine protection warrants slower rare recovery; confidence and net benefit are unquantified. This is a management judgment, not independent validation. ^c2-20261017-dep-meta-v1

### Summary and limits

The operator identifies two coupled failures: network disconnection blocked remote access and DNS withdrawal broke internal tools. Physical deployment of engineers, followed by secure access activation and backbone repair, restored the administrative path. A controlled service restart then used experience from earlier drills. The report does not name a surviving staff communication channel, explain why its out-of-band access shared the failure, or measure how much faster restoration would have been with independent tools. It establishes a real access obstacle and the recovery mechanism, rather than a numerical lockout penalty.
