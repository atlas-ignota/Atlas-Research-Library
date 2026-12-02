---
type: "source"
kind: "webpage"
title: "GuardDuty IAM finding types"
author: ["Amazon Web Services"]
publisher: "Amazon GuardDuty User Guide"
link: "https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html"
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

# GuardDuty IAM finding types

**Provenance.** Read the original AWS finding catalogue through fetch-source, particularly anomalous API, compromised credentials, exfiltration and instance/resource credential sections. No issued or updated date is displayed in the read article; the access date identifies this snapshot.

**Who is behind it.** AWS specifies its own GuardDuty detections and remediation. Authoritative support information and commercial product claims; not an independent sensitivity/false-alarm study.

## Facts

- Findings are "specific to IAM entities and access keys" and use resource type AccessKey (opening). Despite IAMUser in finding names, dedicated sections cover EC2 instance credentials and Lambda/ECS task credentials (InstanceCredentialExfiltration; ResourceCredentialExfiltration). As read October 16, 2026; original provider scope. ^f1
- Behavioural detections evaluate identity, location and API against expected activity using CloudTrail management events (e.g., CredentialAccess/AnomalousBehavior). The exfiltration-anomaly row covers "management (control-plane) operations only" (Exfiltration:IAMUser/AnomalousBehavior), rather than all data-reading calls. As read October 16, 2026; original provider specification. ^f2
- ResourceCredentialExfiltration.OutsideAWS explicitly accepts "CloudTrail management events or CloudTrail data events for S3" and flags external-host calls using Lambda/ECS temporary credentials (named section). As read October 16, 2026; original coverage specification, distinct from the narrower exfiltration anomaly row. ^f3
- On continued remote-host activity, the model learns expected behaviour and "GuardDuty will stop generating this finding"; it continues evaluating new behaviour and re-evaluates learned hosts (ResourceCredentialExfiltration.OutsideAWS, Note). As read October 16, 2026; original adaptation specification, not an empirical poisoning/evasion result. ^f4
- Legitimate credential export and on-premises/VPN egress can trigger the same findings: "authorized users can export credentials from their resources to make legitimate API calls" (same section). As read October 16, 2026; original provider false-positive caveat, without a frequency estimate. ^f5

## Views

- AWS advises customers to validate whether remote credential use is expected, apply least privilege and suppress known legitimate patterns where appropriate. These are investigation/remediation recommendations, not proof that anomalous use equals compromise. ^v1

## Summary

The catalogue shows that IAMUser names do not restrict GuardDuty to human users. Specific detections look for credentials intended for an EC2 instance, Lambda function or ECS task being used from another AWS account or outside AWS. Other findings use threat intelligence or behavioural baselines to classify API requests associated with discovery, credential access, exfiltration and related tactics.

Each finding's data source defines its visibility boundary. The exfiltration anomaly entry focuses on control-plane operations such as snapshot creation and replication changes. Resource credential-exfiltration entries can also consume relevant S3 data events. It would be incorrect to infer blanket coverage of every workload data read from the first type's name, or no data-event coverage from its limitations.

AWS documents ways ordinary architecture can look suspicious: exported credentials, central egress, VPNs or external gateways. It also explains that sustained remote use may become an expected pattern and stop generating that finding. This establishes adaptation behaviour and an investigation burden, but supplies no experiment measuring how adversaries could exploit adaptation or how often benign activity alarms. There is no labelled population of stolen and legitimate keys, recall denominator, false-alarm table or attack-to-alert timing distribution in this source.

## Detection measures and limits

Discoverer: AWS provider detector followed by customer validation. Ground truth: no published evaluation in this catalogue; threat-intelligence and anomaly mechanisms are described. Detection rate, false-alarm rate and time to detection: all unreported. Severity levels are priorities, not detection probabilities. Coverage varies by data source/finding and must not be generalized to AI agents acting in-role with ordinary credentials.
