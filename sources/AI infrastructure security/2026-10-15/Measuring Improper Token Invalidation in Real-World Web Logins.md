---
type: "source"
kind: "report"
title: "Measuring Improper Token Invalidation in Real-World Web Logins"
author: ["Lamisa, Kazi Farhat"]
issued: "2024-11"
publisher: "Concordia University"
genre: "M.A.Sc. thesis, Information Systems Security"
page: "x, 64"
link: "https://users.encs.concordia.ca/~mmannan/student-resources/Thesis-MASc-Lamisa-2024.pdf"
edition: "Official supervisor-hosted thesis; November 2024 title page, copyright 2025"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://users.encs.concordia.ca/~mmannan/student-resources/Thesis-MASc-Lamisa-2024.pdf"
---

# Measuring Improper Token Invalidation in Real-World Web Logins

## Provenance

Dot Escher draft sampled against the supervisor-hosted Concordia thesis, §§3.3.1, 4.2 and 4.4. Title page says November 2024; copyright says 2025. No websites were retested.

## Who is behind it

Kazi Farhat Lamisa’s Concordia graduate thesis evaluates an automated website-measurement method. Manual checks provide a limited validation sample, rather than independent validation of every automated flag.

## Facts

- Of 1,616 JWT-detected sites, 520 permitted automated logout; automation flagged "at least one" accepted first-party request at 446/520 after a 60-second wait (§3.3.1, p.28; §4.2, p.40). Original source; as of 2024-11. ^f1

- Automation flagged retained sessions after password reset at 674/1,248 sites; manual sampling confirmed "39/50 websites", leaving eleven nonconfirmations (§4.4, pp.47–48). Original source; as of 2024-11. ^f2

## Views

- Library assessment: use the observed acceptance test and the manual-confirmation rate separately. Neither provides a representative prevalence estimate without selection and classification analysis. ^v1

## Summary

The thesis measures whether authority represented by tokens or existing sessions persists after logout or password recovery. Automated classification flags a large share of the websites on which each workflow can be completed. Those denominators are selected subsets, not the whole web. The manual password-reset sample confirms most, but not all, automated flags. Thus the results document a potentially important gap between changing account state and withdrawing old authority, while also demonstrating that automated heuristics can misclassify outcomes. The historical findings should not be treated as current vulnerability reports for individual websites, and the measured behavior should not be equated automatically with a standards violation.

## Key numbers

Logout flags 446/520 eligible sites; password-reset flags 674/1,248 with 39/50 manual confirmations (§§4.2,4.4; f1–f2).

## Methods and limits

Black-box automated requests plus limited manual sampling. Only first-party requests count in the quoted logout finding. This import does not validate the site population, every request or present-day status.
