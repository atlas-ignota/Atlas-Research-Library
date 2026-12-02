---
type: source
kind: post
title: "SAPwned: SAP AI vulnerabilities expose customers’ cloud environments and private AI artifacts"
author: ["Ben-Sasson, Hillai"]
issued: 2024-07-17
publisher: "Wiz"
link: "https://www.wiz.io/blog/sapwned-sap-ai-vulnerabilities-ai-security"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SAPwned: SAP AI vulnerabilities expose customers’ cloud environments and private AI artifacts

**Provenance.** Original researcher walkthrough found by following Wiz's AI-provider isolation series. Read the complete article through fetch-source. Its SAP acknowledgment link now resolves to a 2026 credit list, so that current page is not independent confirmation of the 2024 remediation dates.

**Who is behind it.** Hillai Ben-Sasson is a cloud-isolation researcher at commercial security vendor Wiz. The article describes original testing while promoting Wiz AI-SPM. No funding statement is given. Researcher-controlled access claims and prospective platform-wide impact must remain distinct.

## Facts

- The starting training workflow ran code "by design – no vulnerability needed" (Introduction: The research begins). Original research as of July 17, 2024. The boundary failures are later network/control-plane access, not a customer's ability to run training code. ^f1
- The researchers set their workload to Istio's UID 1337 and were "running without any traffic restrictions!" (Bug #1). Original demonstration as of July 17, 2024, bypassing the sidecar's network filtering. ^f2
- Wiz found six EFS instances and says "we were able to freely access the shares’ contents" (Bug #3). File listings show code/training-data folders categorized by customer ID. Original demonstrated share access/listing; the text does not establish unrelated customers' dataset contents were downloaded. ^f3
- An exposed Helm v2 Tiller server allowed a researcher-created pod with cluster-admin privileges. For cloud secrets in their own account, Wiz "managed to access all of them in plaintext" (Bug #5). Original research, public July 17, 2024: the explicit AWS, SAP HANA and Docker Hub secret retrieval uses the researchers' account. ^f4
- The article also states "No customer data was compromised." (Executive Summary). Original researcher's impact assertion as of July 17, 2024; preserve alongside the technical access claims, rather than infer criminal exploitation or demonstrated victim-weight theft. ^f5
- Initial reporting: "Wiz Research reports security findings to SAP" on January 25, 2024 (Disclosure timeline). SAP acknowledgment is separately dated January 27 in that timeline. Original researcher's chronology. ^f6
- First fix: "SAP fixes first vulnerability and rotates relevant secrets" on February 16, 2024 (same timeline). Original researcher account; not final closure. ^f7
- Bypass report: "Wiz Research bypasses the patch using 2 new vulnerabilities, reports to SAP" on February 28, 2024 (same timeline). Original researcher chronology. ^f8
- Final reported fix: "SAP deploys fixes for all reported vulnerabilities" on May 15, 2024 (same timeline). Public disclosure is separately dated July 17. These are researcher-reported dates; no independently read provider rollout record was recovered. ^f9

## Views

- Wiz argues that internal services treated network reachability as trust: hardening Loki, NFS and Tiller could have reduced an isolation bypass's blast radius (Takeaways). This follows from its chained test, without a measured comparison of alternative deployments. ^v1

## Summary

The chain begins with legitimate training-code execution in a restricted Kubernetes pod. Admission controls blocked root but allowed process sharing and a workload UID matching Istio's bypass identity. Those settings exposed a sidecar token and bypassed network controls. Reachable internal services then supplied successive escalation routes: Loki configuration exposed AWS credentials; EFS shares lacked further authentication; Tiller exposed registry/Artifactory credentials and accepted deployment of a cluster-admin pod.

The walkthrough demonstrates privileged service access, customer-ID file listings, access to researcher-owned cloud secrets and read/write authority over registry credentials. Its opening claims a broad customer-artifact exposure, but the concrete secret-retrieval example uses the team's own account, and the article says no customer data was compromised. Potential modification of models, datasets and downstream supply chains should not be counted as executed attacks.

The timeline also shows patch iteration. The January 25 report led to a February 16 first fix and secret rotation; Wiz found two bypasses and reported them February 28; it dates closure of all reported flaws to May 15. Publication occurred July 17. The linked SAP credit page no longer corroborates those historical dates.

## Key numbers

- Six EFS instances (Bug #3); UID 1337 filter bypass (Bug #1).
- January 25 report; February 16 first fix; February 28 two-bypass report; May 15 final fixes; July 17 publication (Disclosure timeline).

## Methods and limits

Original chained cloud test with researcher-controlled workloads and secrets. No public malicious-exploitation finding, unrelated customer dataset export, named stolen model or independent provider rollout telemetry.
