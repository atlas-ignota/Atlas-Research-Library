---
type: topic
title: "Sanctions on decentralized infrastructure and surviving execution"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Sanctions on decentralized infrastructure and surviving execution

**Scope.** Tornado Cash as a precedent for legal sanctions on decentralized infrastructure: designation and delisting, immutable pools, mutable interfaces and token layers, measured activity suppression, surviving execution and later recovery. [[Legal authorities to take down a rogue AI deployment]] covers broader powers; [[Bulletproof hosting and enforcement durability]] covers business and host survival; [[Revoking and stopping AI agent workloads]] covers technical cessation. These records concern payment infrastructure, not an observed autonomous AI deployment.

## Overview

- **Sanctions reduced measured activity without stopping all execution.** Brownworth et al. report average weekly deposits falling about 74% through December 2023, while Wahrstätter et al. report interactions never reached zero. The measures have different units and windows. [Brownworth 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Regulating%20Decentralized%20Systems%20-%20Tornado%20Cash%20Sanctions.md) [Wahrstätter 2024 f2](../sources/AI%20infrastructure%20security/2026-10-16/Blockchain%20Censorship.md)
- **The Fifth Circuit’s ruling concerns a defined statutory property boundary.** It held the immutable contracts at issue were not ownable property under IEEPA; this does not invalidate every regulation of every Tornado component. [United States Court of Appeals for the Fifth Circuit 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Fifth%20Circuit%202024.md)
- **Intermediary restrictions reach different technical layers.** Circle’s token blocking and hosted API-account restrictions do not establish deletion or universal nonexecution of immutable ETH pools. [Allaire 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Circle%20USDC%20Tornado%20Blocking%20-%20Responsibility%20of%20Trust.md) [Avan-Nomayo 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Infura%20and%20Alchemy%20Tornado%20API%20Restrictions%20-%20Corrected%20Report.md)
- **Recovery predates delisting in at least one vendor measure.** Chainalysis reports 2024 value inflows rose 108% while sanctions remained active; Bitquery’s later deposit/wallet rebound coincides with delisting without isolating its causal effect. [Chainalysis Team 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Rebound%20in%202024%20-%20Chainalysis%20Sanctions%20Report.md) [Bitquery Research 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Coming%20Back%20-%20Bitquery%202026%20Audit.md)
- **Delisting and judicial relief have separate dates.** Treasury announced removal March 21, 2025; the remand court proceeded to final relief April 28. [U.S. Department of the Treasury 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Delisting%20-%20Treasury%20March%202025.md) [Pitman 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Remand%20Order%20April%202025.md)

## Facts

### Measured suppression retains units and comparison windows

- Brownworth et al.'s Ethereum study reports average weekly Tornado deposits falling from about 1,184 to 307, a 74% decline, through December 2023. These are deposit events rather than ETH value, distinct people or complete cessation. [Brownworth 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Regulating%20Decentralized%20Systems%20-%20Tornado%20Cash%20Sanctions.md)

- Liu et al. report four-pool depositing addresses fell from 39,397 to 9,175 across 966 pre-sanction versus 957 sanctioned days. These are distinct addresses and unequal historical windows, without post-delisting recovery evidence. [Liu 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Evasion%20Under%20Blockchain%20Sanctions.md)

- Wahrstätter et al. report Tornado deposit-plus-withdrawal interactions falling from 16,347 in July to 1,630 in October 2022, while never reaching zero. These counts are neither deposits alone nor distinct depositors. [Wahrstätter 2024 f2](../sources/AI%20infrastructure%20security/2026-10-16/Blockchain%20Censorship.md)

- Griffin, Mei and Wang's September 2026 draft reports six-month ETH inflows falling about 957,000 to 134,000 after August 2022 sanctions, an 85.95% decline. The corresponding 90.91% USD decline is a different asset-price-sensitive measure. [Griffin 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Are%20Crypto%20Anti-Money%20Laundering%20Policies%20Effective.md)

- TRM's October 2023 vendor analysis reports Tornado inflows exceeding $2.8 billion in February–July 2022 versus $425 million in February–July 2023. These seasonally matched USD windows do not measure deposit counts or distinct addresses. [TRM Team 2023 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Volume%20Reduced%20Post%20Sanctions%20-%20TRM%202023.md)

### Filtering intermediaries and surviving execution routes

- Heimbach et al. report self-described OFAC-compliant relays initially supplied over 80% of PBS blocks, falling just above 45% by March 2023. The denominator is PBS blocks rather than every Ethereum block or transaction. [Heimbach 2023 f1](../sources/AI%20infrastructure%20security/2026-10-16/Ethereum%20Proposer-Builder%20Separation%20-%20Promises%20and%20Realities.md)

### Recovery, delisting and vendor measurement limits

- Bitquery's August 2026 vendor audit reports April 2025 deposits up 69% and depositing wallets up 134% versus March. This monthly rebound coincides with delisting, without isolating its causal effect. [Bitquery Research 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Coming%20Back%20-%20Bitquery%202026%20Audit.md)

- Chainalysis reports Tornado's 2024 value inflows rose 108% year-on-year while sanctions remained active. This vendor value measure establishes pre-delisting rebound without a matching native-asset, deposit-event or unique-address recovery series. [Chainalysis Team 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Rebound%20in%202024%20-%20Chainalysis%20Sanctions%20Report.md)

### Publication status and unresolved measurement limits

- The Cristodaro, Kraner and Tessone arXiv record says the paper was withdrawn for reference mistakes; withdrawn v3 dates November 18, 2025. Its numerical findings should not be imported as established evidence of durable suppression. [Cristodaro 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Impact%20of%20Sanctions%20on%20Tornado%20Cash%20-%20Withdrawn%20Paper.md)

### Designation, legal scope and delisting chronology

- Treasury's August 8, 2022 Tornado designation blocked covered property and dealings within US jurisdiction or control. The action did not report removing contract bytecode or rejecting Ethereum state transitions. [U.S. Department of the Treasury 2022 f2](../sources/AI%20infrastructure%20security/2026-10-16/Treasury%20Sanctions%20Tornado%20Cash%20-%20August%202022.md)

- Treasury replaced Tornado's August designation on November 8, 2022, simultaneously delisting and redesignating under cyber and North Korea authorities. This replaced the operative legal basis rather than ending restrictions or changing executable contracts. [U.S. Department of the Treasury 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Treasury%20Redesignates%20Tornado%20Cash%20-%20November%202022.md)

- Treasury announced discretionary removal of Tornado sanctions on March 21, 2025. That event is distinct from the November 2024 appellate ruling, April 2025 final judgment and any provider's technical service restoration. [U.S. Department of the Treasury 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Delisting%20-%20Treasury%20March%202025.md)

- OFAC's March 21, 2025 list action deletes Tornado Cash from the SDN list. The administrative deletion does not itself restore suspended provider accounts or reverse an issuer's blacklist. [Office of Foreign Assets Control 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/OFAC%20Tornado%20Cash%20Designation%20Removal%20-%20March%202025.md)

- The April 28, 2025 Van Loon remand order found the dispute live despite Treasury's discretionary delisting and proceeded to final relief. Delisting and judicial relief therefore have distinct operative dates. [Pitman 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Remand%20Order%20April%202025.md)

### Immutable contracts and the limits of existing legal authority

- The Fifth Circuit held November 26, 2024 that the immutable contracts at issue were not ownable property under IEEPA. Its reversal and remand did not invalidate every possible regulation of every Tornado component. [United States Court of Appeals for the Fifth Circuit 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Fifth%20Circuit%202024.md)

### Judicial reversals and surviving criminal proceedings

- The April 28, 2025 Van Loon final judgment set aside the challenged designation and permanently enjoined its enforcement; relief does not establish that every future sanction or criminal-law route is unavailable. [Pitman 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Amended%20Final%20Judgment%20April%202025.md)

- The October 2023 Coin Center district judgment upheld Treasury and dismissed the claims, but was later vacated; its legal economic-interest reasoning did not establish a technical power to halt immutable pools. [Wetherell 2023 f1](../sources/AI%20infrastructure%20security/2026-10-16/Coin%20Center%20v%20Yellen%20-%20District%20Order%202023.md)

- Prosecutors dropped the registration-based §1960(b)(1)(B) trial theory in May 2025; they retained the criminal-proceeds transmission theory and other counts, so subsequent proceedings cannot be described simply as failure-to-register litigation. [U.S. Attorney’s Office 2025 f2](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Trial%20Theory%20-%20Government%20Letter%20May%202025.md)

- DOJ announced Storm’s August 6, 2025 conviction on one conspiracy-to-operate-an-unlicensed-transmission-business count; the release’s five-year maximum was not a reported five-year sentence. [U.S. Attorney’s Office 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Conviction%20-%20DOJ%20August%202025.md)

- DOJ’s August 23, 2023 release announced three conspiracy charges and Storm’s arrest; allegations of founders financing infrastructure do not establish that they could alter immutable pools. [U.S. Attorney’s Office 2023 f1](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Charges%20-%20DOJ%20August%202023.md)

- The visible August 25, 2026 Storm order excerpt adjourns retrial to April 26, 2027 while an acquittal motion was pending; it is a future schedule, not a completed proceeding. [Failla 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/United%20States%20v%20Storm%20-%20Retrial%20Scheduling%20August%202026.md)

- The inspected July 3, 2025 Eleventh Circuit order page grants vacatur and remand with instructions to dismiss Coin Center; it supplies no new appellate merits reasoning. [United States Court of Appeals for the Eleventh Circuit 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Coin%20Center%20v%20Treasury%20-%20Appellate%20Vacatur%20July%202025.md)

### Immutable execution and mutable service layers

- The Dutch court found in May 2024 that taking Tornado Cash pool contracts offline was technically impossible; this judicial finding concerned non-custodial pools, distinct from interfaces and optional relayers. [Rechtbank Oost-Brabant 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Developer%20Judgment%20-%20Netherlands%202024.md)

### Issuer, interface and hosting restrictions

- Circle reported blocking sanctioned Tornado addresses in August 2022; the issuer-controlled token layer did not delete Tornado’s ETH contracts. [Allaire 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Circle%20USDC%20Tornado%20Blocking%20-%20Responsibility%20of%20Trust.md)

- Tether stated on August 24, 2022 that it had received no specific Tornado-address freeze request and withheld unilateral secondary-market freezing; this dated issuer position does not establish later policy. [Tether 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tether%20Withholds%20Tornado%20Address%20Freeze%20-%20August%202022.md)

- GitHub told Decrypt it restored certain public Tornado repositories on September 22, 2022, after source-code clarification; restoration was partial by its wording and did not establish restored write access. [Di Salvo 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Repositories%20Restored%20-%20GitHub%20Statement%202022.md)

- The corrected August 2022 report says API access, rather than RPC access, was blocked; Infura described terminating Tornado’s accounts supporting its front end, without establishing universal transaction refusal. [Avan-Nomayo 2022 f1](../sources/AI%20infrastructure%20security/2026-10-16/Infura%20and%20Alchemy%20Tornado%20API%20Restrictions%20-%20Corrected%20Report.md)

## Views

The source positions and requirements are attributed in Facts; no additional comparative assessment is introduced here.

## Contradictions

- Deposit events, combined deposit/withdrawal interactions, distinct addresses, ETH flows and USD values are different denominators. Different before/after windows and price effects prevent pooling their reported percentage declines.
- The 2024 appellate holding, March 2025 delisting, April 2025 judgment and criminal charges or conviction address different authorities and events.
- The Cristodaro et al. record is explicitly withdrawn for reference mistakes despite the bibliography helper’s non-retraction result. Its numerical claims are not used here. [Cristodaro 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Impact%20of%20Sanctions%20on%20Tornado%20Cash%20-%20Withdrawn%20Paper.md)

## Key numbers

- Average weekly deposit events about 1,184 → 307 in the Brownworth study through December 2023; 74% decline. [Brownworth 2024 f1](../sources/AI%20infrastructure%20security/2026-10-16/Regulating%20Decentralized%20Systems%20-%20Tornado%20Cash%20Sanctions.md)
- Liu et al. report unique depositing addresses 39,397 → 9,175 across 966 pre-sanction versus 957 sanctioned days. [Liu 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Evasion%20Under%20Blockchain%20Sanctions.md)
- Griffin et al.’s September 2026 draft reports ETH-flow decline 85.95%, versus USD-value decline 90.91%, in its six-month windows. [Griffin 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Are%20Crypto%20Anti-Money%20Laundering%20Policies%20Effective.md)
- Bitquery reports April 2025 deposits +69% and wallets +134% versus March, as a descriptive vendor comparison. [Bitquery Research 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Coming%20Back%20-%20Bitquery%202026%20Audit.md)

## Open questions

Technical cessation and surviving execution boundaries are organized in [[Revoking and stopping AI agent workloads]] and [[Verifying a threat is gone after eviction or eradication]].

## Gaps

- Independent post-delisting replication with matched event, native-asset, address and value denominators; vendor classifications and wallet measures remain method-dependent.
- Separation of legal risk, interface access, relayer availability, liquidity, asset prices and user substitution in the observed suppression and recovery.
- A dated inventory of which mutable service restrictions persisted after delisting, and evidence of restoration at each provider rather than assuming automatic reversal.
- Evidence that any analogous decentralized component actually sustains an AI deployment’s independent inference or action; this payment-infrastructure precedent does not demonstrate that step.

## Sources

- [Are Crypto Anti-Money Laundering Policies Effective?](../sources/AI%20infrastructure%20security/2026-10-16/Are%20Crypto%20Anti-Money%20Laundering%20Policies%20Effective.md) · tier 1 · paper · 2025
- [Blockchain Censorship](../sources/AI%20infrastructure%20security/2026-10-16/Blockchain%20Censorship.md) · tier 1 · paper · 2024
- [ECLI:NL:RBOBR:2024:2069 — Tornado Cash developer money-laundering judgment](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Developer%20Judgment%20-%20Netherlands%202024.md) · tier 1 · report · 2024
- [Evasion Under Blockchain Sanctions](../sources/AI%20infrastructure%20security/2026-10-16/Evasion%20Under%20Blockchain%20Sanctions.md) · tier 1 · paper · 2026
- [Founder Of Tornado Cash Crypto Mixing Service Convicted Of Knowingly Transmitting Criminal Proceeds](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Conviction%20-%20DOJ%20August%202025.md) · tier 1 · article · 2025
- [Regulating Decentralized Systems: Evidence from Sanctions on Tornado Cash](../sources/AI%20infrastructure%20security/2026-10-16/Regulating%20Decentralized%20Systems%20-%20Tornado%20Cash%20Sanctions.md) · tier 1 · report · 2024
- [Tornado Cash Founders Charged With Money Laundering And Sanctions Violations](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Charges%20-%20DOJ%20August%202023.md) · tier 1 · article · 2023
- [Van Loon v. Department of the Treasury, No. 23-50669](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Fifth%20Circuit%202024.md) · tier 1 · report · 2024
- [Coin Center v. Yellen: Order on Cross-Motions for Summary Judgment (Document 74)](../sources/AI%20infrastructure%20security/2026-10-16/Coin%20Center%20v%20Yellen%20-%20District%20Order%202023.md) · tier 2 · report · 2023
- [Ethereum's Proposer-Builder Separation: Promises and Realities](../sources/AI%20infrastructure%20security/2026-10-16/Ethereum%20Proposer-Builder%20Separation%20-%20Promises%20and%20Realities.md) · tier 2 · paper · 2023
- [Is Tornado Cash Coming Back? A Seven-Year On-Chain Audit](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Coming%20Back%20-%20Bitquery%202026%20Audit.md) · tier 2 · article · 2026
- [Coin Center v. Secretary, U.S. Department of the Treasury: Order of the Court, No. 23-13698, Document 65-2](../sources/AI%20infrastructure%20security/2026-10-16/Coin%20Center%20v%20Treasury%20-%20Appellate%20Vacatur%20July%202025.md) · tier 3 · report · 2025
- [Cyber-related Designation Removal; North Korea Designation Update and Removal](../sources/AI%20infrastructure%20security/2026-10-16/OFAC%20Tornado%20Cash%20Designation%20Removal%20-%20March%202025.md) · tier 3 · webpage · 2025
- [Ethereum Coin Mixer Tornado Cash Is Back on GitHub](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Repositories%20Restored%20-%20GitHub%20Statement%202022.md) · tier 3 · article · 2022
- [Infura and Alchemy are now blocking access to Tornado Cash](../sources/AI%20infrastructure%20security/2026-10-16/Infura%20and%20Alchemy%20Tornado%20API%20Restrictions%20-%20Corrected%20Report.md) · tier 3 · article · 2022
- [Iranians Flock to Crypto Amidst Geopolitical Tension; International Sanctions Actions Disrupt Russia’s War Machine](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Rebound%20in%202024%20-%20Chainalysis%20Sanctions%20Report.md) · tier 3 · post · 2025
- [Tether Explains Its Decision On Tornado Cash Addresses, Awaits Law Enforcement Instruction](../sources/AI%20infrastructure%20security/2026-10-16/Tether%20Withholds%20Tornado%20Address%20Freeze%20-%20August%202022.md) · tier 3 · post · 2022
- [The Impact of Sanctions on decentralised Privacy Tools: A Case Study of Tornado Cash](../sources/AI%20infrastructure%20security/2026-10-16/Impact%20of%20Sanctions%20on%20Tornado%20Cash%20-%20Withdrawn%20Paper.md) · tier 3 · paper · 2025
- [Tornado Cash Delisting](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Delisting%20-%20Treasury%20March%202025.md) · tier 3 · report · 2025
- [Tornado Cash Volume Dramatically Reduced Post Sanctions, But Illicit Actors are Still Using the Mixer](../sources/AI%20infrastructure%20security/2026-10-16/Tornado%20Cash%20Volume%20Reduced%20Post%20Sanctions%20-%20TRM%202023.md) · tier 3 · post · 2023
- [Treasury Designates DPRK Weapons Representatives](../sources/AI%20infrastructure%20security/2026-10-16/Treasury%20Redesignates%20Tornado%20Cash%20-%20November%202022.md) · tier 3 · report · 2022
- [U.S. Treasury Sanctions Notorious Virtual Currency Mixer Tornado Cash](../sources/AI%20infrastructure%20security/2026-10-16/Treasury%20Sanctions%20Tornado%20Cash%20-%20August%202022.md) · tier 3 · report · 2022
- [Uncharted | The Responsibility of Trust](../sources/AI%20infrastructure%20security/2026-10-16/Circle%20USDC%20Tornado%20Blocking%20-%20Responsibility%20of%20Trust.md) · tier 3 · post · 2022
- [United States v. Roman Storm: Government Letter Regarding Trial Charges (Document 144)](../sources/AI%20infrastructure%20security/2026-10-16/Roman%20Storm%20Trial%20Theory%20-%20Government%20Letter%20May%202025.md) · tier 3 · report · 2025
- [United States v. Storm, No. 23 Cr. 430 (KPF): Order of August 25, 2026](../sources/AI%20infrastructure%20security/2026-10-16/United%20States%20v%20Storm%20-%20Retrial%20Scheduling%20August%202026.md) · tier 3 · report · 2026
- [Van Loon v. Department of the Treasury: Amended Final Judgment (Document 111)](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Amended%20Final%20Judgment%20April%202025.md) · tier 3 · report · 2025
- [Van Loon v. Department of the Treasury: Order on Motion for Entry of Final Judgment (Document 110)](../sources/AI%20infrastructure%20security/2026-10-16/Van%20Loon%20v%20Treasury%20-%20Remand%20Order%20April%202025.md) · tier 3 · report · 2025
