---
type: source
kind: webpage
title: "Validate an approved request signature"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/assured-workloads/access-approval/docs/validate-request-signature"
accessed: 2026-10-15
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Validate an approved request signature
**Provenance.** Official signature-verification instructions fetched and read; revision 2026-10-13. The English query-parameter URL is another version of this page.

**Who is behind it.** Google supplies the verification procedure for its own approvals.

## Facts

- A successful check authenticates the "bytestring of the serialized approved request" (opening explanation). As of 2026-10-15; original verification boundary. Google then requires the verifier to "deserialize the message and compare" it with the approval contents. ^f1
- The guide supplies OpenSSL verification using the public key, signature and serialized request, returning "Verified OK" (Validate a request signed using a Google-owned and managed key). Same date; original procedure. Customer-provided signing keys are also supported. ^f2

## Views

- No operational test results or claimed completeness rate.
