---
type: "source"
kind: "report"
title: "Van Loon v. Department of the Treasury, No. 23-50669"
author: ["United States Court of Appeals for the Fifth Circuit"]
issued: "2024-11-26"
publisher: "United States Court of Appeals for the Fifth Circuit"
link: "https://www.ca5.uscourts.gov/opinions/pub/23/23-50669-CV0.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Sanctions on decentralized infrastructure and surviving execution"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "23-50669"
---

# Van Loon v. Department of the Treasury, No. 23-50669

**Provenance.** Read the published 34-page appellate opinion from the court's own server, especially pp.11–12,22–33. Technical assertions are court-record descriptions, not a new operational experiment. Full text: Van Loon v Treasury - Fifth Circuit 2024 - Full text.

**Who is behind it.** A federal appellate panel resolving the statutory-authority challenge. Judge Don Willett writes the opinion. The plaintiffs were users challenging sanctions; Treasury defended its designation. The court's holding is authoritative in its legal setting, but its technical exposition includes simplifications, including a p.5 assertion that smart-contract accounts do not require validators. The empirical mechanism should be checked against the measurement papers.

## Facts

- The court held the immutable contracts at issue outside IEEPA's property authority: "not property because they are not capable of being owned" (p.22). Original judicial holding, November 26, 2024. It reversed/remanded for partial APA summary judgment (p.34), rather than deciding every regulation of every Tornado component invalid. ^f1
- It expressly recognized surviving execution: "regardless of OFAC’s designation of Tornado Cash, the immutable" contracts "continue operating" (pp.22–23; sentence crosses a page). Original judicial account of the record, corroborated by the on-chain measurements; not a fresh traffic test. As of 2024-11-26 (source date). ^f2
- The mutable registry was optional: "The use of relayers—and the mutable relayer-registry smart contract—is entirely optional" (p.12). Original court-record description; withdrawing directly does not require the registered-relayer service. Do not confuse mixer withdrawal relayers with Ethereum MEV block relays. As of 2024-11-26 (source date). ^f3
- The court left the entity and interest predicates unresolved: "we need not address" those issues after deciding the property predicate (p.33). Original scope limitation; the decision does not establish that every Tornado component lacks an operator. As of 2024-11-26 (source date). ^f4

## Views

- The panel reasons that nobody can exclude another user, alter or unplug the immutable pool code, so those tools are not ownable property under the statute. It says Congress must address any resulting blind spot rather than courts expanding IEEPA by interpretation (pp.22–34). This is statutory reasoning, not a judgment that malicious activity through software is beyond all criminal law. ^v1

## Summary

This opinion explains why the enforcement target's control boundary matters. Users and developers could change their own interfaces or optional ancillary contracts, but the immutable pools would execute valid calls regardless of their wishes. The court links that inability to exclude or control to the ordinary meaning of property under IEEPA. It does not hold that every smart contract lacks an owner or that every component of Tornado was immutable.

The operational point is independently visible in the measured history: designation did not prevent determined users from depositing and withdrawing. Optional relayers improved privacy and convenience but were not mandatory for execution. Treasury could apply pressure to people, issuers and service businesses around the pools, while an order addressed to those parties could not supply a deleted shutdown capability.

The legal scope is narrower than common summaries of the decision. The panel resolves the property predicate for the immutable contracts at issue, leaves entity and interest issues undecided, and orders APA relief on remand. Actual OFAC delisting followed in March 2025, and the district court entered its amended final judgment in April. Criminal prosecutions concern additional statutes and conduct; the opinion does not decide them. Nor does executable bounded smart-contract logic establish that an AI inference process can run without physical compute and network dependencies.

## Key numbers

- 34-page published opinion, November 26, 2024; not a deposit-measurement paper.

## Methods and limits

Statutory interpretation and review of the administrative/litigation record. Technical statements repeat record evidence and briefs; they are not independent experimental findings. The holding concerns immutable contracts at issue and IEEPA property authority, not immunity from all future legislation or sanctions, and not the legality of every downstream activity. Use [[Van Loon v Treasury - Amended Final Judgment April 2025]] for final relief.
