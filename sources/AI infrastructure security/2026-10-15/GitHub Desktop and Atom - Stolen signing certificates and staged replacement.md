---
type: "source"
kind: "post"
title: "Action needed for GitHub Desktop and Atom users"
author: ["Wales, Alexis"]
issued: "2023-01-30"
publisher: "GitHub Blog"
link: "https://github.blog/news-insights/product-news/action-needed-for-github-desktop-and-atom-users/"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Action needed for GitHub Desktop and Atom users

## Provenance

Original GitHub incident disclosure, published January 30 and updated February 2, 2023. Read the complete substantive article from the helper extraction, including the completed-revocation update. Found through targeted searches for stolen signing certificates; delegated reader located it and the parent reread it. The archived projects and release links describe the same incident, not additional losses.

## Who is behind it

GitHub security executive Alexis Wales describes GitHub’s own breach and response. Direct operational access, strong reputational incentives; neither raw forensic evidence nor an independent client-enforcement audit accompanies the post. Current biography is not used to infer her precise job title at the incident date.

## Facts

- Repositories were cloned on December 6, 2022 using a machine-account PAT. GitHub detected the access December 7 and "immediately revoked the compromised credentials" (What happened). Original company account; as of February 2, 2023. ^f1

- The stolen signing material was encrypted/password protected; GitHub reported "no evidence that the threat actor was able to decrypt or use these certificates" (What happened). Original investigation statement, not proof of non-use; as of February 2, 2023. ^f2

- GitHub published a Desktop release on January 4, 2023 "signed with new certificates that were not exposed to the threat actor" (What happened). Original replacement-release report; as of February 2, 2023. ^f3

- The January 30 public warning was followed by the February 2 update: "We have revoked all three certificates" (opening update). They were two Windows Digicert certificates and one Apple Developer ID certificate. Original company report; as of February 2, 2023. ^f4

- Revocation would stop affected Mac Desktop and Atom releases working, while "There will be no impact to GitHub Desktop for Windows" (affected-version lists). GitHub recommended Desktop upgrade or Atom downgrade. Original stated client consequences; as of February 2, 2023. ^f5

## Views

GitHub judged the certificates a precautionary revocation priority despite no observed decryption or abuse, and worked with Apple to watch for newly signed executables before revocation (What happened). No quantified assurance or coverage estimate is supplied. ^v1

## Summary

The response contained several different deadlines. Revoking the repository-access token on discovery stopped one identified route to further copying; it did not invalidate signing material already copied. A new Desktop release arrived four weeks later. Public warning came January 30, with a three-day user migration window before the exposed signing certificates were revoked. The February 2 update reports completion of that issuer-side action.

The response also managed software availability. Users of affected Mac Desktop releases needed to upgrade; the sunset Atom editor required a downgrade. GitHub temporarily monitored for signing abuse with Apple while preparing withdrawal. The post supplies unusually clear dated actions, but no measured percentage of users migrated, no final certificate-distribution coverage and no independent test that all relying clients rejected all suspect signatures.

For stolen weights, the useful analogue is separating rapid access containment, safe replacement infrastructure, warning and downstream action. Re-signing authorized releases can restore trustworthy provenance for cooperative users; it cannot invalidate the computational contents of a copied model. The encrypted state of these certificates also makes this a weaker example of demonstrated attacker capability than a plaintext key theft.

## Key numbers

- Calculated calendar intervals: copy→discovery 1 day; discovery→replacement release 28 days; discovery→public warning 54 days; discovery→reported certificate revocation 57 days; warning→revocation 3 days (f1, f3, f4).

- Three exposed certificates; affected Desktop Mac versions 3.0.2–3.1.2 and Atom 1.63.0–1.63.1; Windows Desktop unaffected (opening/version lists; f4–f5).

## Methods and limits

Dated first-party account. Calendar differences are this note’s calculations, not measured working hours. The reason for the full 57-day interval, exact replacement-key issuance dates, decryption status, user adoption and complete client enforcement are not established.
