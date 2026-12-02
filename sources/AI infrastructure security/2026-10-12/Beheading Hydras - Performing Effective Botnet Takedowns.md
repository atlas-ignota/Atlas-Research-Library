---
type: source
kind: paper
title: "Beheading Hydras: Performing Effective Botnet Takedowns"
author: ["Nadji, Yacin", "Antonakakis, Manos", "Perdisci, Roberto", "Dagon, David", "Lee, Wenke"]
issued: 2013
publisher: "Proceedings of the 2013 ACM SIGSAC conference on Computer & communications security - CCS '13"
link: "http://dx.doi.org/10.1145/2508859.2516749"
doi: "10.1145/2508859.2516749"
accessed: 2026-10-12
license: "ACM copyright; authors' copy at https://coeus.ece.gatech.edu/articles/rza-ccs2013.pdf"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Durability and rebound after botnet takedowns","Sinkhole custody, renewal and residual infections"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beheading Hydras - Performing Effective Botnet Takedowns

**Provenance.** A CCS 2013 paper, read from the authors' PDF at Georgia Tech (downloaded with `fetch-source`). Found by web search for botnet-takedown measurement. A sub-agent read it in full; I checked the quotes below against the extracted text. The extraction has no page numbers, so locations are by section. Ligatures in the extraction ("ﬁ", "ﬀ") are normalised to plain letters in the quotes.

**Who is behind it.**
- **Authors.** Georgia Tech researchers (Nadji, Dagon, Lee), Roberto Perdisci (University of Georgia) and Manos Antonakakis of Damballa, a commercial botnet-detection firm.
- **Data.** The passive-DNS data is Damballa's ("Out of both financial and analysis convenience"), from one large North American ISP. The 45 live botnets studied are ones Damballa was tracking.
- **Funding.** NSF, the Office of Naval Research and DHS.
- **Stance.** Pro-takedown but critical of how takedowns were done: it calls Microsoft-led court-ordered operations ad hoc and poorly coordinated.

## Facts

- **Headline:** of the three takedowns analysed, "some of these takedowns were effective, others did not appear to have a significant long-term impact on the targeted botnet" (Abstract). ^f1
- **Backup channels defeat partial takedowns:** "If we disable a botnet's primary infrastructure but do not account for the DGA-based backup mechanism, our efforts will be futile" (§1). Also: "Only once we have fully enumerated the C&C infrastructure can we successfully disable it" (§3.1). ^f2
- **How often botnets have a fallback:** of the malware samples analysed, "433 had no contingency plan, 55 used a DGA, 81 used P2P communications, and 22 employed a finite set of backup domains" (§3.3). Of 45 live botnets in April 2013, "42 of them had no contingency plan for central C&C failure" (§5). That count treats the 17 finite-backup-domain botnets as having no plan; only 25 are labelled "none" in Table 4. ^f3
- **Kelihos (September 2011):** "The day Kelihos was taken down, we see lookups to the seed domains completely stop" (§4.2). But "this takedown was largely a success, however, we know that new variants of Kelihos emerged soon after". Its samples carried a P2P backup channel, "which may have helped bootstrap its resurgence" (§4.2). The resurgence is asserted without citation. ^f4
- **Zeus (March 2012), sinkholers colliding:** "Microsoft began sinkholing domains before the date specified in the court order" and "the takedown interfered with an existing takedown" (§4.3). ^f5
- **3322.org/Nitol (September 2012), incomplete target list:** "malicious domains were almost certainly missed during the 3322.org takedown effort" (§4.4). ^f6
- **Secrecy:** "Each of the court orders for the presented takedowns were filed under seal" (Appendix A). The 3322.org takedown caused "some level of collateral damage" (§1). ^f7
- **Earlier precedents, repeated from press reports:**
  - Mariposa's operators "were able to evade a full takedown by bribing a registrar to return domain control to the malicious operators" (§2.1, repeating Krebs).
  - After the McColo hosting cut-off, spam fell by "upwards of two-thirds" but then rose "back to normal levels as botnets moved to other hosting providers" (§2.1, repeating Krebs and TechRadar).
  ^f8

## Views

- **The authors on coordination:** the takedown process suffers from "a lack of coordination, little to no oversight, and an environment that discourages collaboration" (Appendix A). Without "a centralized method of communicating who is sinkholing what, this pattern of stepping on other researchers' toes is likely to continue" (§4.3). They propose a formal dispute-and-coordination process modelled on ICANN's domain dispute procedures (Appendix A). ^v1
- **On fallbacks:** "This stresses the importance of being prepared to counter malware behavior after its primary infrastructure has been disabled" (§4.2). Where a DGA or P2P fallback exists, "the DGA must be reverse-engineered or the P2P network must be subverted" after the main infrastructure is disabled (§3.5). ^v2
- **On whether DNS takedowns work:** for botnets with no fallback, which were most of those studied, they recommend DNS-based takedowns, guided by their tool. [[Analyzing and Modeling Longitudinal Security Data - Promise and Pitfalls]] disputes this, saying the paper's two-week window cannot see rebounds (^v3 there). ^v3

## Summary

The paper builds "rza", a tool that checks after the fact whether a DNS-based botnet takedown cut off all of a botnet's command-and-control domains, and recommends targets for future ones. It starts from the domains named in a court order. It then widens the set using passive DNS (other domains on the same IPs), reputation scores, and runs of the malware with its main channel blocked, which exposes backup domains, domain-generation algorithms (DGAs) or peer-to-peer fallbacks.

Applied to three Microsoft operations:
- **Kelihos** was cleanly cut at the DNS layer but had a P2P fallback, and new variants appeared.
- **Zeus** was over-reached: Microsoft sinkholed more than the court order listed, early, and collided with another sinkhole.
- **3322.org** left much malicious infrastructure untouched.

Among 45 then-live botnets, most had no DGA or P2P fallback, so the authors argue DNS takedowns could work against them if the target list is complete. The policy point is that takedowns were planned in secret under sealed orders by single companies, with no venue to coordinate among sinkhole operators or to check completeness. The authors want a formal process.

## Key numbers

- Takedown dates from court documents: Kelihos 26 September 2011; Zeus 25 March 2012; 3322.org 11 September 2012 (§4.1, n. 2).
- Backup channels across 591 classified samples: 433 none, 55 DGA, 81 P2P, 22 finite backup domains (§3.3; ^f3). The paper states 595 samples; the counts sum to 591.
- Live botnets in April 2013: 45, of which 42 are counted as having "no contingency plan" (§5; ^f3).
- Effectiveness is measured as ratios of DNS lookups over 14 days around each takedown (Tables 1–3). There are no counts of missed domains or bots.

## Methods and limits

- Lookup volume at one ISP stands in for bot numbers; there is no ground truth on bots.
- The 14-day window cannot see later rebounds, the critique Edwards et al. make.
- The P2P layer is never measured, so Kelihos's real survival is outside the data.
- Damballa supplied the data and botnet list, and one author worked there.
