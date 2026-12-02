---
type: source
kind: webpage
title: "Amazon Linux Hotpatch Announcement for Apache Log4j — Announcement 2021-001"
author: ["Amazon Web Services"]
issued: 2021-12-14
publisher: "Amazon Linux Security Center"
link: "https://alas.aws.amazon.com/announcements/2021-001.html"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amazon Linux Hotpatch Announcement for Apache Log4j — Announcement 2021-001

**Provenance.** Read the original Amazon Linux announcement, published December 14, 2021 at 04:45 Pacific and last updated May 3, 2023. Found through AWS container-mitigation guidance/search. Retained changes distinguish earlier and later service versions. Full text: Amazon Linux Log4j hotpatch - Default JDK dependency, opt-out and performance faults - Full text.

**Who is behind it.** Amazon's Linux/security maintainers describe their own emergency mitigation and known defects. Primary operational documentation; no independent rollout census or explicit customer-authorization contract.

## Facts
- From December 17, 2021, JDK packages in Amazon Linux 1/2 would "automatically install the hotpatch package" (opening announcement). As of retained revision 2023-05-03; original provider account. AL2023 does not do so. This is a package-dependency policy, not evidence that all running instances were remotely updated that day. ^f1
- The retained service checks running JVMs "every second"; an earlier version checked "every 30 minutes" (opening account; Updates to Prior Hotpatch Versions). As of revision; original specification. Do not attribute the current one-second loop to all initial deployments. ^f2
- The announcement documents "degraded performance" for latency-sensitive HPC and an older 1.1-9 problem involving heaps ≥32GB with AlwaysPreTouch (Updates; High Performance Computing). As of revision; original provider admission. ^f3
- Customers can disable future patching through a kill file or mask/stop the service; masking "will not stop" an already-running service (opening account; HPC). As of revision; original opt-out procedure. ^f4

## Views
- Amazon says hotpatching is temporary and customers should update Log4j itself. Users confident their software is fixed can stop the hotpatch service; the provider gives no quantified net-risk assessment. ^v1

## Summary
AWS changed a distribution's Java package policy so obtaining its shipped JDK also installed a service capable of modifying other running JVMs, including later container support. This is a broader local-action footprint than deploying a WAF rule on the provider's edge. The public document identifies the provider making the package choice and the customer controls to disable it. It does not name a release approver or reproduce terms consenting to memory patching of every Java application.

The dependency change should not be described as AWS unilaterally accessing every EC2 virtual machine: package installation/update mechanisms still determine whether an instance gets it. The source supplies no fleet receipt count, default yum-upgrade policy or elapsed request-to-host distribution. The service's local scan interval is a separate clock from the package's initial delivery.

Known performance faults and the later privilege-escalation findings in [[AWS Log4Shell hotpatch vulnerabilities - Researcher findings and delayed final fixes]] show that emergency mitigation itself can introduce risk. Disabling future scans is also not a documented rollback of already modified JVM memory; the announcement does not guarantee restoring pre-patch application behavior by stopping the daemon.

## Key numbers
- December 14 initial publication; December 17 default JDK dependency (f1).
- Current one-second versus earlier thirty-minute scan loop; 32GB older-version heap threshold (f2–f3).

## Methods and limits
Maintained provider announcement, not a frozen December 2021 build. No signed terms, opt-out adoption fraction or measured affected-workload count; performance reports are qualitative. AL1/AL2's bundled Log4j was itself described as unaffected, while customer-supplied copies motivated the action.
