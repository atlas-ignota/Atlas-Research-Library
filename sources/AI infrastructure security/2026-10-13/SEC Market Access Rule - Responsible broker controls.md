---
type: "source"
kind: "legislation"
title: "Risk Management Controls for Brokers or Dealers with Market Access"
author: ["U.S. Securities and Exchange Commission"]
issued: "2010-11-03"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/rules/final/2010/34-63241.pdf"
report-number: "34-63241"
accessed: "2026-10-13"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Risk Management Controls for Brokers or Dealers with Market Access

**Provenance.** Parallel reader read the adopting release and operative Rule 15c3-5 at pp.128–130. Parent's current eCFR check failed; this note identifies the adopted source rather than claiming to have checked a 2026 consolidation.

**Who is behind it.** US securities regulator issuing a rule for exchange/ATS access. Primary legal authority; enforcement effectiveness is a separate matter.

## Facts
- Access must be restricted to "persons and accounts pre-approved and authorized by the broker or dealer" (§(c)(2)(iii), p.128). Original adopted requirement, November 3, 2010. ^f1
- Controls generally remain under "direct and exclusive control" (§(d), p.129). Narrow allocation to another registered broker leaves overall responsibility with the access broker. Original rule, same date. ^f2
- Certification duty falls to "The Chief Executive Officer (or equivalent officer)" (§(e)(2), p.130) annually. Original requirement, same date. ^f3

## Views
- SEC's design assigns responsibility to the registered gateway broker rather than allowing unrestricted sponsored access and supplier-managed controls. The release explains responsibility for trading under the broker's MPID (p.6). ^v1

## Summary
The market-access rule combines an identified access broker with approved users/accounts, pre-trade financial and regulatory controls, and senior-officer certification. Its accountability model is institutional and operational; it does not require a public global registry of every algorithm.

**Lane interpretation.** A gateway can preserve a responsible organization even when execution is delegated to customers. The provider must maintain controls, rather than treat a customer's promise or a nominal account identity as sufficient.

The lesson depends on enforcement. A rule that names an accountable broker can still be violated by downstream access practices, as [[Wedbush market access settlement (2014)]] demonstrates. Therefore the evaluation target should include unknown downstream users, delegation through third parties and controls over who can change permissions.

For an agent regime, specify the exact action subject to provider control and the institution that remains responsible after delegation. A payment provider may decline transactions without having power to terminate compute; a compute provider may suspend its account while missing execution elsewhere. Borrowing the market-access pattern requires defining these boundaries rather than assuming they coincide.

The rule supports the strategy of named gateways, downstream evidence and enforceable duties. It does not establish universal traceability of general AI agents. These are this lane's strategic implications, not an interpretation that current securities law automatically covers unrelated AI activity.

## Key numbers
- Rule 15c3-5; annual review and CEO certification (§(e)).
- No universal algorithm-attribution measurement.

## Methods and limits
Adopting legal release; current federal consolidation unavailable in this session. Full text wanted. Historical implementation/enforcement is directly established by the Wedbush order.
