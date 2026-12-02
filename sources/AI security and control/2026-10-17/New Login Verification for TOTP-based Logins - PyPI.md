---
type: "source"
kind: "post"
title: "New Login Verification for TOTP-based Logins"
author: ["Ingram, Dustin"]
issued: "2025-11-14"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2025-11-14-login-verification/"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# New Login Verification for TOTP-based Logins

**Provenance.** Official deployed-feature post read through web; helper access to this blog was HTTP 429.

**Who is behind it.** PyPI administrator explaining custodian controls.

## Facts

- New-device TOTP login now requires email confirmation: "email verification for TOTP-based logins from new devices" (Opening; as of 2025-11-14; original reporting). ^f1

- PyPI explicitly links the change to ongoing phishing: "a direct response to these ongoing threats" (Why This Change?; as of 2025-11-14; original reporting). ^f2

## Views

- Ingram recommends passkeys/WebAuthn; the email gate improves TOTP resilience but no measured prevention rate is supplied. ^v1
