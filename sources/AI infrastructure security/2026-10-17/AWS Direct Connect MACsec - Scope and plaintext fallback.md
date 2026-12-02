---
type: "source"
kind: "webpage"
title: "MAC Security in Direct Connect"
author: ["Amazon Web Services"]
publisher: "AWS Documentation"
link: "https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MAC Security in Direct Connect

**Provenance.** Read complete official page and helper text, including mode changes after secret-key deletion; no issue date displayed.

**Who is behind it.** AWS's specification of its own service; no independent configuration audit.

## Facts
- MACsec is "point-to-point", not encryption over a chain of network segments (opening Note). Read October 17, 2026; original specification. ^f1
- Default mode on new MACsec-enabled connections is "should_encrypt"; failed negotiation can "fall back to unencrypted communication" (MACsec concepts). Same date/status; original. ^f2
- Deleting the last associated CKN changes "must encrypt" to "should_encrypt" (final paragraph). Same date/status; original documented behavior, not an observed incident. ^f3
- AWS separately claims physical-layer encryption between Direct Connect locations and AWS Regions (opening); "only static CAK mode" is supported, with customer long-term-key rotation (Concepts/Key rotation). Same date/status; original. ^f4

- "Extended Packet Numbering (XPN) is required" for 100/400Gbps connections; 10Gbps supports both listed variants (Prerequisites). Read October 17, 2026; original service specification. ^f5

## Views
- AWS trades fail-open availability against required encryption through configuration choices (Concepts); no security-outcome estimate. ^v1

## Summary
An enabled feature is insufficient evidence of continuous ciphertext. Required encryption, fallback state, long-term keys and the AWS backbone are separate checks. Partner MACsec ends at the partner edge, and hosted connections are excluded from that feature's scope.

## Key numbers
- High-speed links require XPN: 100/400Gbps; 10Gbps supports both listed packet-numbering variants (Prerequisites).

## Methods and limits
Undated mutable documentation; retain the access date. It does not disclose a model-provider transfer workflow.
