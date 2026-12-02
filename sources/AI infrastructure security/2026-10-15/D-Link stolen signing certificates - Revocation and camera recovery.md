---
type: "source"
kind: "post"
title: "Revoked certificates when viewing mydlink cameras with-in web-browsers"
author: ["D-Link"]
issued: "2018-07-12"
publisher: "D-Link"
link: "https://www.dlink.com/fr/fr/support/support-news/2018/july/12/revoked-mydlink-certificates"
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

# Revoked certificates when viewing mydlink cameras with-in web-browsers

## Provenance

Original regional D-Link support notice dated July 12, 2018. Read incident paragraph, certificate list, product replacement table and recommendations. Found alongside the discovering researcher’s account, [[ESET Plead campaign - External discovery of stolen certificates]]. July 12 is this page’s date, not an established first-warning date.

## Who is behind it

The affected equipment vendor explains its own certificate response and customer workarounds. ESET researcher Anton Cherepanov and Trend Micro are credited. The vendor has an availability and reputation incentive; no independent firmware-adoption measurement is published.

## Facts

- D-Link says two signing certificates were misappropriated and "revoked, effective July 3rd, 2018" (opening incident paragraph). Theft and discovery dates are unstated. Original vendor report; as of July 12, 2018. ^f1

- The notice states "New certificates have been issued" (opening), while the affected-product table still lists multiple patch dates as TBC and recommendations say new firmware is being developed/tested. Issuance and completed product recovery are therefore different milestones. Original vendor account; as of July 12, 2018. ^f2

- Withdrawal broke browser-based camera viewing/configuration, and D-Link advised users needing that route "temporarily to ignore the revoked cert" (Recommendations). The displayed Java setting was Do not check (not recommended). ^f3

- D-Link said its mobile application "will notify you to update for registered cameras" when firmware is released (Recommendations). This is a future notification mechanism, not evidence that all affected owners were reached or updated. Original vendor statement; as of July 12, 2018. ^f4

## Views

D-Link recommends treating the revocation-check bypass as temporary and returning to normal validation after using the camera. The stated reason is maintaining browser access while replacement firmware is pending; no quantified security-risk estimate accompanies the workaround. ^v1

## Summary

The case exposes the difference between replacing an issuer’s key and restoring the installed product base. D-Link could report newly issued certificates while numerous camera firmware releases remained pending. Its mobile app offered a route to notify registered owners later, but the notice gives no completion date, delivery coverage or update-adoption result.

Revocation had a concrete availability cost: Java browser plug-ins could no longer provide camera viewing and configuration. The vendor’s temporary workaround disabled the very check intended to withdraw the stolen trust. This is unusually explicit evidence that operational pressure can weaken response enforcement. It should not be generalized into a claim that revocation always fails, and this note does not endorse the bypass.

The external ESET account supplies a complementary discovery path: suspicious signed files led researchers to contact the vendor. Neither account dates the theft or that initial contact, and the effective revocation date alone is insufficient to calculate elapsed discovery-to-enforcement time.

For stolen weights, an exercise should inventory downstream consumers and test whether they can adopt safe replacements without disabling controls under service pressure. The relevant outcome remains reduced subsequent misuse, not recovered confidentiality.

## Key numbers

- Two certificates; revocation effective July 3, 2018; this support page dated July 12, nine calendar days later (f1). This is not a measured nine-day warning delay.

- Multiple product-table replacement dates remain TBC; no all-products or all-users completion date is supplied (f2).

## Methods and limits

Current historical support page, with vendor self-report and an incomplete rollout table. No theft timestamp, first-public-warning timestamp, CRL publication measurement, user denominator or completed rollout audit.
