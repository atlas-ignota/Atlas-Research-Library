---
type: source
kind: webpage
title: "Discover service integration patterns in Step Functions"
author: ["Amazon Web Services"]
publisher: "AWS Step Functions Developer Guide"
link: "https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Discover service integration patterns in Step Functions

**Provenance.** Read the Run a Job (.sync) section after searching official cancellation documentation. No publication date shown.

**Who is behind it.** AWS documents its own orchestrator; authoritative stated behavior, not an independent reliability study.

## Facts

- Aborted .sync tasks receive a "best-effort attempt to cancel" (Run a Job). As of 2026-10-12; original documentation. ^f1
- Cancellation can fail because the "IAM execution role lacks permission" or a "temporary service outage occurred" (same section), leaving service charges possible. Same date; original documentation. ^f2

## Views

No quantitative cancellation-success bound. **Library inference:** revoking an orchestration role before dependent-work cleanup can remove its ability to cancel jobs; a separately authorized responder must verify remote state. ^v1
