---
type: "source"
kind: "report"
title: "In re Under Seal (United States v. Lavabit, LLC), 749 F.3d 276"
author: ["United States Court of Appeals for the Fourth Circuit"]
issued: "2014-04-16"
publisher: "United States Court of Appeals for the Fourth Circuit"
link: "https://www.ca4.uscourts.gov/Opinions/Published/134625.P.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In re Under Seal (United States v. Lavabit, LLC), 749 F.3d 276
**Provenance.** Published appellate opinion in Nos. 13-4625/13-4626, found by searching the Lavabit docket and read from the court's 41-page PDF. It recounts the sealed district-court proceedings. The unidentified target is not identified here. Other mirrors of this opinion are the same work.

**Who is behind it.** Judge G. Steven Agee wrote for a unanimous three-judge federal appellate panel. This is an authoritative account of the appeal and its record, rather than an independent technical audit. The court's account of the parties' conduct reflects an adversarial record.

## Facts
- The relevant keys protected transport, whereas stored paid-user email had a separate encryption layer: "this case primarily concerns" transport encryption (pp.5–8). As of the 2013 proceedings; original judicial account. Lavabit retained five private key pairs shared across an estimated 400,000-plus users; the opinion acknowledges that some technologies prevent retrospective decryption of prior traffic. ^f1
- A June 28, 2013 pen/trap order sought real-time non-content metadata and required technical assistance; a July 16 SCA warrant explicitly included "encryption keys and SSL keys" (pp.8–15). As of those dates; original account of orders in this litigation, not a ruling that all providers can decrypt all storage. ^f2
- The August 1 order required keys by August 2. An 11-page, four-point printout did not meet the requested electronic format; August 5 sanctions were $5,000 daily. "Two days later, Levison provided the keys to the Government" (pp.17–18). As of August 7, 2013; original judicial chronology. Elapsed 40 days from the first pen/trap order and 22 days from the explicit SCA warrant; calendar differences calculated from the opinion. ^f3
- Closure followed surrender: the opinion says Levison "shut Lavabit down entirely" after providing the keys (p.18 n.11). As of August 2013; original judicial record. The opinion reports loss of six weeks of target data before compliance; it does not quantify readable target evidence collected after surrender. ^f4
- The Fourth Circuit affirmed contempt on April 16, 2014 after finding appellate arguments unpreserved/abandoned; it did not reach the separate seizure-warrant challenges: "we need not, should not, and do not reach those arguments" (pp.37–41). As of the decision; original holding. ^f5

## Views
- The panel treats preservation of legal objections below, and argument under the applicable plain/fundamental-error standard, as decisive (pp.19–41). This limits the breadth of its substantive endorsement of key-disclosure power; it is not a plenary ruling on every statutory or constitutional objection. ^v1

## Summary
Lavabit is a demonstrated instance of a provider delivering keys under coercive court orders. It is often compressed into a story about an encrypted service shutting down. The chronology matters: usable keys were surrendered before closure. Investigators first sought live metadata, then obtained an explicit warrant for the keys after assistance failed. A pen/trap device was installed but could not identify collectable target data in encrypted traffic without the keys. The district court rejected Lavabit's objections, specified a deadline, and imposed daily monetary sanctions; usable production followed two days after sanctions.

This was not recovery of a confidential workload's hardware memory key. The opinion distinguishes transport and storage encryption, and the provider actually retained the transport keys. Lavabit's common key set created collateral-access concerns, even though the government's collection authority remained target-limited. The court also notes that some protocols can defeat decryption of past traffic despite possession of long-term private keys.

The appellate outcome is narrower than a general rule allowing all compelled redesigns. Most objections to the pen/trap basis were not preserved, and Lavabit did not argue the required standard for reviewing them. The court consequently left other warrant objections undecided. The case supports asking who retains a usable key, what traffic that key unlocks, and when it was retained. It does not show that an order can recreate an erased session key or yield readable enclave state.

## Key numbers
- Five key pairs and approximately 400,000-plus subscribers (pp.7–8); 40 calendar days June 28–August 7 (pp.8,17–18).
- $5,000/day sanctions imposed August 5; usable keys two days later (pp.17–18). Six weeks of lost target data is the court's rounded description, not a measured post-production collection result.

## Methods and limits
Judicial reconstruction of district-court evidence; no public post-surrender forensic yield, general modern-TLS applicability, or confidential-computing experiment. Statutory/constitutional merits are constrained by appellate forfeiture.
