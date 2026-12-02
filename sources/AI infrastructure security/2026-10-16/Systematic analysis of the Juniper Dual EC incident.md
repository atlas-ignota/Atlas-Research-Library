---
type: "source"
kind: "paper"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "A Systematic Analysis of the Juniper Dual EC Incident"
author: ["Checkoway, Stephen","Maskiewicz, Jacob","Garman, Christina","Fried, Joshua","Cohney, Shaanan","Green, Matthew","Heninger, Nadia","Weinmann, Ralf-Philipp","Rescorla, Eric","Shacham, Hovav"]
issued: "2016-10-24"
publisher: "Proceedings of the 2016 ACM SIGSAC Conference on Computer and Communications Security"
doi: "10.1145/2976749.2978395"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
link: "https://doi.org/10.1145/2976749.2978395"
---

# A Systematic Analysis of the Juniper Dual EC Incident

**Provenance.** DOI verified; read [author manuscript](https://checkoway.net/papers/juniper2016/juniper2016.pdf), notably §§ 3–5, 8–10. Other version: IACR 2016/376. Reproduction terms unverified.

**Who is behind it.** Academic/vendor-affiliated cryptographers; NSF, Mozilla, Cisco gift and ONR support. Firmware cannot establish perpetrators.

## Facts
- Juniper's disclosed discovery was "During a recent internal code review" (§ 3); December 17, 2015 was disclosure, not a precise discovery date. Repeats [Juniper advisory](https://kb.juniper.net/JSA10713), inaccessible directly. ^f1
- Unauthorized 2012 Q substitution exploited a 2008 RNG redesign; a separate login change dates to 2014 (§§ 1, 9.1). Anchor: "The 2012 change" (§ 1). Original firmware reconstruction, not proof 2008 changes were malicious. ^f2
- Researchers examined 50 firmware revisions, installed their own Q and demonstrated passive single-handshake decryption (§§ 4, 6). "single IKE handshake" (§ 9.1). Original experiment. ^f3
- April 2016 scans estimated 3,103 ScreenOS hosts; 447 confirmed by management-service data (§ 8). "weak proxy" (§ 8): nonuniform nonces and missing private devices impair estimation. ^f4

## Views
- Authors recommend locally auditable code and stronger validation-lab audits (§ 9.1); attribution requires internal records. ^v1

## Summary
A shared global index defeated the advertised X9.31 protection. Nonce/key ordering further enabled exploitation. December 2015 restored Q; April 2016 removed the vulnerable design. The paper does not recover the original or replacement secret. Later press attribution is separately recorded in [[Juniper attribution and detection uncertainty - Checkoway 2021]]; the vendor completion record is [[Juniper completed ScreenOS RNG replacement - April 2016]].

## Key numbers
2008 design; 2012 replacement; 2015 disclosure; 2016 redesign. Host estimates are not victims.

## Methods and limits
Binary forensics and modified-device experiments cannot identify attackers or actual interception.

## 2026-10-16 — codex-1 — gpt-6 (Codex), edition and preservation check

Found the earlier [IACR ePrint 2016/376 record](https://eprint.iacr.org/2016/376), which explicitly links CC BY 4.0 and lists nine authors. Its licensed PDF routes returned 403 or challenges. The recovered [CCS author manuscript](https://checkoway.net/papers/juniper2016/juniper2016.pdf) has ten authors, including Joshua Fried, and a changed abstract. The preprint licence was not transferred to this later, unmatched file. Keep full-text wanted for the licensed earlier edition or confirmed later-edition permission; no new firmware finding is added. ^ft-c1-20261016-edition
