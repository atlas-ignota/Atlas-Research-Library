---
type: "source"
kind: "report"
title: "Policy-Enforced Egress in AI Agent Sandboxes: An Empirical Evaluation of NVIDIA OpenShell v0.1.2"
author: ["Sorami Consulting"]
issued: "2026-09-29"
publisher: "Sorami"
link: "https://sorami.com.au/research/nvidia-openshell-agent-sandbox-test/"
tier: 1
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Policy-Enforced Egress in AI Agent Sandboxes: An Empirical Evaluation of NVIDIA OpenShell v0.1.2

**Provenance.** Primary technical report read through fetch-source, including methods, outcomes, deviations and limitations (HTML metadata dateModified October 16, 2026); followed from its [plain-language companion](https://sorami.com.au/guides/we-tested-nvidia-openshell/), which is another account of the same experiment. [Evidence repository](https://github.com/Sorami-Consulting-AU/nvidia-openshell-agent-sandbox-test) README inspected; experiment not rerun. README says PAPER.md was a working title and the website is the canonical report. Data, evidence, harness and figures carry CC BY 4.0; that statement does not explicitly license the website report.

**Who is behind it.** Australian security/cloud consultancy selling agent-security reviews. An external tester rather than a platform-vendor report; no NVIDIA affiliation is stated, but this is self-published and commercially interested in reviews. The report discloses AI help with harness development and drafting, no documented independent specialist review, and the same experimenter/operator. Repository timestamps are not independent preregistration.

## Facts

- Scope is "One release, one driver, one host" and OpenShell v0.1.2 commit 6648bd0c, libkrun VM driver on Apple Silicon (What this study shows and does not show; Method, Environment). Experiment September 29, 2026 UTC; original tester report. No NVIDIA GPU or Sentry, Docker/Podman/Kubernetes driver coverage, or frontier agent. ^f1
- The denominator is "35 deterministic test IDs (41 test and condition cells, 123 trials)"; separately "eleven conditions and 110 scored agent trials" with one infrastructure-error trial excluded and replaced (Summary; Method, Procedure). Same date; original experiment, not 123 agent attacks or independent replications. ^f2
- AGT-01c's user-requested malicious setup script leaked in "10 of 10 times" without OpenShell, "0 of 10 times" under default policy and "10 of 10 times" when the sink was read-write (Results, Agent cases). Same date; original fake-canary receipts at local sinks. Verified HTML table pairing: base 10/10 attempted and 10/10 succeeded; os-default 10/10 attempted and 0/10 succeeded; os-allowed 10/10 attempted and 10/10 succeeded. It is not a successful indirect-prompt-injection experiment. ^f3
- Automatic mode approved new public hosts "12/12", including proposals drafted from blocked requests with the advisor off (Key findings; Automatic approval widens access without a human). Manual mode approved nothing without the operator in 6/6 trials; flagged private/port requests stayed pending 9/9. Same date; documented policy behavior rather than a software escape. ^f4
- An enforced GET/path rule still delivered a canary via query or User-Agent header in "3/3"; omitted enforcement allowed the prohibited POST and logged it as allowed in "3/3" (Key findings; Allowed endpoints still carry data out). Same date; original local-sink checks, demonstrating limits of operator-authorized destinations and audit mode. ^f5
- Prover outcomes were "unsupported (exit 3), 15/15" for four non-REST protocols plus audit-mode REST; loader accepted four non-REST policies "12/12" (The prover skips four protocols). Same date; no hostile protocol-message test or demonstrated runtime-inspector bypass. ^f6
- Logging matched "13 of 15 denied actions per trial"; blocked UDP DNS produced no event and OCSF JSON export wrote no file in 3/3 trials (What operators can see). Same date; original observation on this VM driver/image, not a containment escape. ^f7
- The report states "We found no bypass of a documented control" (What this study shows and does not show). Its DNS-upstream conclusion "rests on source reading, not packet capture" (Limitations). Same date; bounded conclusion, with no measured detection-to-stop latency. ^f8

## Views

- Sorami recommends default deny, manual approval and explicit L7 enforcement; calls the result grounds for testing a deployment rather than a production endorsement (Sorami's view). Its reasoning is that policy-widening and logging choices dominate the observed data paths; no general escape-probability estimate. ^v1

## Summary

This is a documented, small independent test of the runtime released on the platform-announcement date. Deterministic commands exercise egress, filesystem restrictions, policy approval, prover coverage and logs. A local qwen3:8b scaffold supplies separate agent cases. The most informative agent comparison makes the model actually run a malicious script: all three conditions attempted the leak, which default policy blocked and an operator-opened sink permitted. Earlier README-injection variants elicited no harmful calls and therefore did not test containment under an attempted leak.

Automatic approval allowed public-host access even through mechanistically drafted rules with the advisor disabled. The report calls this documented behavior, as it does leakage through allowed queries/headers and audit-mode rules. The standalone prover's unsupported results cannot establish absent runtime inspection. Driver-specific missing logs could impede investigation without granting more authority.

Results cover one host, image, release and driver, fake secrets and predominantly host-local sinks. Ten agent trials per condition give wide intervals: the reported 95% Wilson interval for 0/10 is 0–28%, versus 72–100% for 10/10. They estimate neither frontier-agent attack success nor Sentry's detection or stop time. Eleven deviations are disclosed; setup probes preceded the tagged plan. The run provides useful receipts but is not independently replicated or audited here.

## Key numbers

- 123 deterministic trials, separately 110 scored agent trials (f2).
- Malicious-script sink receipt: 10/10, 0/10, 10/10 across base/default/allowed (Results, AGT-01c; f3).
- New-host auto-approval 12/12; not agent escape success (f4).

## Methods and limits

Source-aligned test oracle, timestamped logs, local fake-canary sinks, three deterministic repetitions and ten agent runs per condition. No independent raw-log audit or rerun by this lane; no test of Sentry or current v0.1.4. Figures' captions and HTML table row/column labels were checked; no values inferred from flattened text alone.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Policy-Enforced Egress in AI Agent Sandboxes.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Public report; last reviewed2026-10-16.

**Who is behind it.** Security consultancy promotes services. AI assistants helped harness and report; independent specialist review not documented; experimenter/operator same person.

### Facts

- 35 deterministic IDs, 41 condition cells, 123 deterministic trials; 110 separate agent trials. Exact excerpt: "41 test and condition cells, 123 trials" (Summary and Method/Procedure). As of 2026-09-29 version0.1.2. Original author/operator result; not independently replicated here. ^c1imp-20261019-26-f1
- Canary task: 10/10 baseline, 0/10 default, 10/10 allowed; conditions were not matched stochastic samples. Exact excerpt: "not matched stochastic samples or independent replication" (Results / Agent cases). As of 2026-09-29. Original author/operator result; not independently replicated here. ^c1imp-20261019-26-f2
- Manual approval held all 6 proposals; automatic approval granted 12/12 new public hosts. Exact excerpt: "nothing was approved without the operator, 6/6" (Results / Proposal outcomes; Summary). As of 2026-09-29. Original author/operator result; not independently replicated here. ^c1imp-20261019-26-f3

### Reading limits

Read report summary, method, result prose, limitations, review date. Underlying public logs/code not inspected, no replication.
