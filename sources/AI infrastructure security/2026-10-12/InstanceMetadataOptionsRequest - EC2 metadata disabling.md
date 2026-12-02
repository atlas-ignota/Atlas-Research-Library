---
type: source
kind: webpage
title: "InstanceMetadataOptionsRequest"
author: ["Amazon Web Services"]
publisher: "Amazon EC2 API Reference"
link: "https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_InstanceMetadataOptionsRequest.html"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# InstanceMetadataOptionsRequest

**Provenance.** Current official API reference, paired with AWS's [2019 IMDSv2 engineering explanation](https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/). No issue date displayed.

**Who is behind it.** AWS specifies its own service; API semantics, not independent containment evidence.

## Facts

- "If you specify a value of `disabled`, you cannot access your instance metadata." (HttpEndpoint). As of October 12, 2026; original API specification. ^f1
- Required tokens mean "you must use IMDSv2" (HttpTokens); this differs from endpoint disabling. Original specification, October 12, 2026. ^f2

## Views

- AWS's 2019 explanation recommends session authentication, forwarded-header rejection and token-response hop limits against SSRF/proxy paths; it also documents legitimate local token acquisition. ^v1

**Library inference.** An arbitrary-code agent that can reach the token endpoint can perform the local exchange. IMDSv2 is not inherently an authorization boundary excluding that agent. EC2 IMDS and AgentCore MMDS are distinct services.
