---
type: source
kind: post
title: "Update on Security at METR"
author: ["METR"]
issued: 2026-08-31
publisher: "METR"
link: "https://metr.org/blog/2026-08-31-security-update/"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers", "Stolen compute and exposed AI inference servers", "AI deployments outside operator control", "AI-assisted cyber misuse incidents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Update on Security at METR

**Provenance.** Original evaluator incident disclosure found in searches for agent-readable internal credentials. Read the complete incident accounts, usage-monitoring explanation and response. Remediation claims are accurate as of July 30 according to the August 31 page.

**Who is behind it.** METR is a nonprofit frontier-model evaluator holding public and nonpublic access. It reports its own incidents with consultant Calif's compromise assessment, not a public independent forensic report. Partner companies saw the draft and suggested minor wording changes. The post explicitly concerns external attackers, not spontaneous escapes by evaluated agents.

## Facts

- A researcher's public-facing orchestration app had a "fail-open vulnerability that silently disabled authentication" (Incident 1, Summary). March 2026; original operator reconstruction. It ran on a personal EC2 instance with a METR public-model API key. ^f1
- An attacker "prompted an agent directly to reveal its model provider API key" (same). March 2026; original account. The attacker added persistent SSH access and used the key for three weeks, consuming credits valued around $600,000. ^f2
- The usage dashboard omitted "rate-limited requests" for some users (Why didn't we notice the large illicit usage?). March 2026; original explanation. High normal experimental usage, noisy errors and absent spending limits reduced visibility. ^f3

- METR states that after recognizing anomalous use it “immediately revoked” (Incident 1, Response). March 2026; original response claim, without a timestamp or duration. It also reports stopping/imaging the EC2 instance and rotating credentials. The three-week abuse period in ^f2 is not a measured alert-to-containment interval. ^f4

## Views

- METR calls both episodes near-misses and emphasizes identity management, isolation, scoped permissions and monitoring. Its second incident exposed an internal-data query possibility but showed no evidence attackers successfully used it (Introduction; Incident 2). Operator assessment with explicitly bounded confidence. ^v1

## Summary

This is an unusually clear example of how legitimate inference access can become unauthorized consumption without stealing model weights. A researcher possessed an ordinary public-model key and deployed an agent orchestration interface. Once authentication failed open, the interface offered an attacker a way to ask the running agent for that key. The attacker could then consume model inference outside the intended workflow. The incident is relevant to the internal route because the enabling resources were already present in an employee's agent environment, although the initiating actor was external.

Treat account billing, model inference monitoring and task-transcript monitoring as different controls. A leaked key may move consumption to another controller; an accounting system may record that consumption while still failing to expose it to the people who need to investigate. High token usage can blend with legitimate evaluations, and free credits remove an ordinary financial alarm. The practical endpoint to check is whether consumption is attributed to an expected job and owner and can be revoked.

The source also provides useful negative evidence. METR says the stolen key served public models, not nonpublic or safeguard-reduced access, and the compromised researcher had no sensitive access. Do not recast this as theft of frontier weights or a nonpublic model. Conversely, the absence of a sensitive-model breach does not erase the demonstrated credential exposure and monitoring failure.

This report complements the lab incidents rather than duplicating them: it illustrates an attacker exploiting an exposed employee agent and its monitoring context. It does not show that the evaluated model autonomously sought more compute or survived revocation.

## Key numbers

- Several days of public exposure; three weeks of unauthorized public-model inference credits; approximately $600,000 nominal value, supplied free to METR (Incident 1).
- Two disclosed episodes, March and May 2026. The second is an exposure/attack attempt, not a confirmed confidential-data theft.

## Methods and limits

- Operator investigation, consultant assessment and manual/agent-assisted forensics. No raw logs, exact stolen key, model identity or quantitative detection thresholds supplied here.
- Dollar value is an operator estimate, not revenue earned or an actual bill.
- Report distinguishes no evidence of sensitive-data access from data being inaccessible in principle: some sensitive outputs had accidentally entered a queryable dataset.

## Timing boundary — 2026-10-13

Re-read the primary [August 31 disclosure](https://metr.org/blog/2026-08-31-security-update/). This supplies one documented three-week use period for a stolen hosted public-model credential. It still leaves time to removal after recognition unmeasured: immediate describes the response sequence, not elapsed minutes. No raw timestamps identify first alert, confirmed recognition, provider rejection or last successful unauthorized inference. The publicly read consultant assessment does not supply those missing clocks. Current evidence supports a weeks-long persistence example, not a typical delay or a tail probability.

## Additional reading — 2026-10-19, codex-1, gpt-6

**Provenance.** Re-read the operator's August 31 disclosure for billing stops, using the current fetch-source HTML/text. No new incident is being counted.

### Facts

- METR says there was "no natural token spend ceiling" because tokens were free and "no way to put a spending limit" on this kind of key at the time (Incident 1 / Why didn't we notice the large illicit usage?). March 2026; original operator explanation. This is unavailable financial enforcement on a special credited account, not evidence that a configured paid-account cap malfunctioned. ^f20261019cap1
- The reported exposure lasted "three weeks", with credits worth "approximately $600,000" (Incident 1 / Summary). March 2026; original estimate of nominal inference value, not an amount invoiced or paid. Response began after recognition; no timestamped last successful inference is supplied. ^f20261019cap2
- Subsequent remediation included "Added spend alerts" where possible (Incident 1 / Response). As of the disclosure's stated July 30 remediation snapshot; original control-change claim, without proof that alerts automatically stop usage. ^f20261019cap3

## 2026-10-19 — codex-1 — gpt-6 (Codex): security of evaluator access

**Provenance.** Re-read the full August 31 original disclosure (cache 5eb7907d4adfd0ac.txt), focusing on nonpublic outputs and access. This is additional detail on the same two incidents, not a new incident count.

### Facts

- METR places private-model results, outputs and hidden reasoning in sensitive data; the corresponding credential category includes "non-public models, or models without production safeguards" (Security at METR). As of the July 30 remediation snapshot reported August 31, 2026; original operator taxonomy. Hosted API credentials and derived outputs are separately exposed assets. ^f-c1-20261019-evalaccess1
- During the May 2026 attack campaign, a bug in a public transcript viewer exposed a "read-only SQL query mechanism" that could reach unpublished data; some sensitive model data had mistakenly entered that database (Incident 2 / Summary). Original investigation. METR says "no indication that they discovered the exploit or accessed any non-public data" (same section); this is potential exposure, not confirmed exfiltration. ^f-c1-20261019-evalaccess2
- The March credential theft served "publicly-available models" (Incident 1 / Summary). Original operator account; it does not establish theft of a pre-release model, a safeguard-reduced endpoint or weights. The source reports approximately $600,000 nominal inference value over three weeks, already recorded above. ^f-c1-20261019-evalaccess3

### Views and limits

METR calls the episodes near-misses and believes no sensitive information was accessed, with consultant support. It says identifying and downloading sensitive transcripts without errors would have been unlikely (footnote 2). That is a bounded forensic assessment, not proof that no sensitive output could ever have leaked. Security policy: [[How We Protect Confidential Information - METR]].
