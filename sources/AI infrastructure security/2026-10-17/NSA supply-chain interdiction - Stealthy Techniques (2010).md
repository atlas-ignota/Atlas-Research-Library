---
type: source
kind: report
title: "Stealthy Techniques Can Crack Some of SIGINT's Hardest Targets"
author: ["National Security Agency"]
issued: 2010-06
publisher: "SID Today"
link: "https://www.eff.org/files/2015/01/27/20150117-spiegel-supply-chain_interdiction_-_stealthy_techniques_can_crack_some_of_sigints_hardest_targets.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Stealthy Techniques Can Crack Some of SIGINT's Hardest Targets

**Provenance.** Publicly released NSA newsletter, read as a two-page PDF in EFF's archive. The named author's identity is redacted; the byline identifies the Chief, Access and Target Development (S3261). Related 2013 reporting: [[Inside TAO - Documents Reveal Top NSA Hacking Unit]]. The retrieved edition was hosted by EFF in January 2015; that hosting date is not the document's date.

**Who is behind it.** An internal operational success account by the attacking agency. Strong primary evidence for what NSA described doing, without independent victim forensics or a representative success denominator. The public document retains the notice "TOP SECRET//COMINT//NOFORN" (pp. 1–2); no library full text is made under the worker instructions.

## Facts
- The newsletter describes intercepting deliveries of servers and routers, redirecting them to a secret location, installing beacons, then returning them to shipment: "These devices are then re-packaged and placed back into transit to the original destination." (p. 1). As of June 2010; original NSA operational account. It does not specify whether every beacon was a physical added component, altered firmware, or both. ^f1
- It reports an interdicted device calling home after several months and enabling exploitation of Syria's telecommunications backbone and cellular call records: "after several months" (p. 1). As of June 2010; original internal claim, not a disclosed inspection result. No shipment date, implant dimensions, sample count, or defender detection rate is supplied. ^f2

## Views
- NSA calls interdiction among its most productive operations because access is positioned inside difficult target networks (p. 1); promotional internal assessment, with no comparative measurements. ^v1

## Summary
This source describes a pre-delivery attack at the logistics stage rather than a demonstrated foundry alteration. Its strongest evidence is the explicit operational workflow and a claimed resulting intelligence access. The account distinguishes installation from later activation: a successful callback took months. It supplies neither the victim's discovery mechanism nor evidence that routine incoming inspection detected the implant.

## Key numbers
- Two-page newsletter; June 2010; callback interval described only as several months (p. 1).

## Methods and limits
- Self-report by the operator. Photographs show opened shipping equipment and a load station, not a complete implant teardown.
- Historical classification markings are retained in the public release; a full-text copy is unavailable under this run's reproduction rule.
