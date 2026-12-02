---
type: "source"
kind: "paper"
title: "Defeating Vanish with Low-Cost Sybil Attacks Against Large DHTs"
author: ["Wolchok, Scott","Hofmann, Owen S.","Heninger, Nadia","Felten, Edward W.","Halderman, J. Alex","Rossbach, Christopher J.","Waters, Brent","Witchel, Emmett"]
issued: "2010-03-01"
publisher: "NDSS Symposium 2010"
link: "https://jhalderm.com/pub/papers/unvanish-ndss10-web.pdf"
metadata-link: "https://www.ndss-symposium.org/ndss2010/defeating-vanish-low-cost-sybil-attacks-against-large-dhts/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Defeating Vanish with Low-Cost Sybil Attacks Against Large DHTs.md"
status: unreviewed
standing: noncanonical
---

# Defeating Vanish with Low-Cost Sybil Attacks Against Large DHTs

## Provenance
Escher draft checked against the author-hosted paper and official NDSS record. Parallel reader inspected the mechanism, attack results and limitations; importer re-read the seeded-object and share-recovery prose. NDSS supplies 2010-03-01; PDF supplies author spellings, correcting the metadata page's Felton spelling and abbreviated Halderman name. No DOI/arXiv identifier was located in the inspected records; bib is page-based.

## Who is behind it
Michigan, UT Austin and Princeton researchers combine two independently developed attacks. NSF and AFOSR support is acknowledged for individual authors. Direct implementation experience supports the reported break; the authors also have incentives to emphasize its significance. This is not an independent evaluation of their own implementation.

## Facts
- An attacker can "build an archive of the DHT and later look up the key shares" (§2.1, p.4), preserving decryption capability after the original shares expire. Original 2010 attack mechanism; it does not require breaking encryption. ^f1
- Unvanish decrypted "100% of the 104 VDOs" deliberately seeded by the researchers, recovering 957/1,040 shares (§4.1, p.6). Original short experiment, reported 2010; seeded objects are not an arbitrary-victim message sample. ^f2
- ClearView prose reports 1,640/1,650 and 1,692/1,700 recovered shares, then "1561 of them (91.8%)" from 1,650 (§4.2, p.7). The last count implies about 94.6%, so the source is internally inconsistent. Original 2010 results; shares are not decrypted-message counts; verified in prose rather than flattened table cells. ^f3
- The authors "extrapolate the costs of longer attacks": $5,900/year for 99% default-parameter VDO recovery uses then-current EC2 and network prices (§4.2, pp.7–9). Original model-based estimate, 2010; not a yearlong measurement or current price. ^f4
- Researchers say they "discard the data we collect from the DHT after one week" (§3.1, p.6). Original 2010 research safeguard; an adversary need not honor that limit. ^f5

## Views
- Wolchok and colleagues are skeptical that Vanish can be securely implemented (Conclusion, p.14), reasoning from cheap identity creation and share archiving. The measured break is stronger than the general forecast. The postscript leaves full evaluation of revised defenses to future work; no quantified confidence is stated. ^v1

## Summary
Vanish distributes shares of decryption keys through a public distributed hash table and relies on their scheduled disappearance to make encrypted objects expire. Unvanish and ClearView exploit cheap identities to collect and retain shares before that expiry. Once an attacker keeps a separate archive, deletion from the original DHT no longer determines whether the ciphertext is recoverable.

The experimental and analytic endpoints differ. The basic experiment decrypts all 104 seeded objects under default sharing parameters. Optimized trials measure recovered shares over several-hour windows. Recovering enough shares for a message is a threshold event, so share coverage cannot simply be reported as the same fraction of decrypted messages. Longer-run costs and recovery probabilities partly derive from extrapolation using historical cloud prices. The third trial also contains an explicit percentage/count mismatch, retained here.

The paper includes an initial discussion of changes proposed after disclosure, including using both Vuze and OpenDHT. It does not fully validate those revised defenses or establish a general impossibility of cryptographic erasure. The transferable lesson is narrower: an erasure scheme needs an adversarially credible account of all key copies, rather than a schedule for deleting one set of copies. The result is historical and does not measure current-cloud model deletion.

## Key numbers
- Seeded experiment: 104/104 objects decrypted; 957/1,040 shares recovered (§4.1; f2).
- Optimized trials: 1,640/1,650; 1,692/1,700; 1,561/1,650 shares (§4.2; f3).
- $5,900/year, 99% default-parameter object recovery: historical extrapolation (§4.2; f4).

## Methods and limits
Implemented attacks on then-current DHT/Vanish, seeded test objects, short cloud trials and analytic extrapolation. Plots/tables were not visually inspected; the noted numbers appear in prose. No independent replication or full test of the postscript defenses was read.
