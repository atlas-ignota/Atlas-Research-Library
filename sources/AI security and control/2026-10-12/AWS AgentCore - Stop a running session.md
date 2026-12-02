---
type: source
kind: webpage
title: "Stop a running session"
author: ["Amazon Web Services"]
publisher: "Amazon Bedrock AgentCore documentation"
link: "https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-stop-session.html"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Stop a running session

**Provenance.** Read the guide's behavior, prerequisites, response and error sections. No publication date is displayed.

**Who is behind it.** Runtime provider describing its own API; instant termination is a documentation claim, not a measured guarantee.

## Facts

- StopRuntimeSession "instantly terminates the specified session and stops any ongoing streaming responses" (opening). As of October 12, 2026; original vendor specification. ^f1
- Caller prerequisites include "bedrock-agentcore:StopRuntimeSession" IAM permission, runtime ARN and active-session ID (Prerequisites). Same date; original specification. ^f2
- Provisioning/teardown conflicts give retryable HTTP 409; missing permissions give 403 (Error handling; exact anchor "RetryableConflictException"). Same date; original specification. ^f3

## Views

No independent assessment.
