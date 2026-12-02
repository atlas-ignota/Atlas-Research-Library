---
type: source
kind: paper
title: "How Video Injection Attacks Can Even Challenge State-of-the-Art Face Presentation Attack Detection Systems"
author: ["Carta, Kévin", "Huynh, André", "Mouille, Stéfane", "El Mrabet, Nadia", "Barral, Claude", "Brangoulo, Sébastien"]
issued: 2023-03
publisher: "Proceedings of the International Multi-Conference on Complexity, Informatics and Cybernetics"
link: "https://doi.org/10.54808/IMCIC2023.01.105"
doi: "10.54808/imcic2023.01.105"
accessed: 2026-10-18
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Video Injection Attacks Can Even Challenge State-of-the-Art Face Presentation Attack Detection Systems

## Provenance

Found through Carta's [IFPC 2025 bibliography](https://pages.nist.gov/ifpc/2025/presentations/09.pdf). Read the [eight-page proceedings article, pp. 105–112](https://www.iiis.org/CDs2023/CD2023Spring/papers/ZA474HC.pdf), including experiments and caveats. Tables 1, 2 and 4 visually checked. DOI bibliography verified. A readable download exists; full-text archival reproduction remains wanted because a complete-redistribution grant was not established for this edition.

## Who is behind it

Carta, Huynh and Mouille are at CLR Labs; El Mrabet at Ecole des Mines de St Etienne; Barral at Bactech; Brangoulo at **Unissey**, whose product is the target. The first page identifies this as part of Carta's PhD with Mines and CLR. This is a laboratory/academic/vendor collaboration, not a fully independent assessment of a vendor with no authorship role. Its favorable claims about Unissey's state-of-the-art standing and prior certifications should be separated from the experiments performed here. No general funding declaration is supplied.

## Facts

- The tested target is named: "Unissey" (p. 106). It is a passive web-browser face PAD component, not an end-to-end document-verification/personhood issuance system. No backend product version is reported. As of the 2023 study; original target description. ^f1

- Physical presentations did not succeed in this sample: each attack was presented 12 times (§3-A, p. 108), using four cameras and three light conditions. Table 1 gives "0/12 = 0%" for each of five presentation types: printed photo, displayed video, rigid, latex and silicone masks. All rows visually checked. As of 2023; original experiment, distinct from the two earlier laboratory evaluations the introduction repeats. ^f2

- Simple virtual-camera/capture-card delivery was also rejected: "no injection attacks fooled" the tested system (§3-B, p. 108). Table 2 covers OBS, Manycam, Akvcam and Camlink with five browser/OS configurations; supported cells say Failed and unsupported cells Incompatible. Table visually checked; incompatible combinations are not successful defense trials. The authors attribute rejection to added virtual-camera detection. As of 2023; original experiment and authors' mechanism attribution. ^f3

- The more invasive injection experiment uses a Samsung Galaxy S8 with Android 9 (p. 109) and deliberately chooses "a 2018 version" of its browser to reach the older camera interface (p. 110). The rooted-device method substitutes the legitimate camera's output inside the browser path. The paper says iOS was not tested. As of 2023; original configuration, not a claim about current browsers. ^f4

- Hooked-camera delivery changes the outcome: "all the prepared attacks" are reported to fool the tested system (§4-C, p. 111). Table 4 contains Success for all five media types across each of four victim columns: static photo, face reenactment, low-quality deepfake, ordinary video and high-quality deepfake. Table visually checked. Four victims and two gender-matched attackers are described; repeated-attempt denominators are not supplied, so this is **not** a measured 100% success rate across a defined repeated-trial population. As of 2023; original experiment. ^f5

## Views

- The authors argue that identifying virtual cameras does not secure every injection path: replacing output from a legitimate camera can leave the virtual-device check satisfied (§§3-B, 4). They suggest randomness during capture to make pre-prepared attacks harder (§5), while acknowledging it would force more complex live attack generation rather than prove impossibility. No quantified confidence or defense evaluation is provided. ^v1

- Their disclaimer attributes the vulnerable boundary to Android/browser camera architecture, rather than a Unissey-specific defect (pp. 108–109). Their broader extrapolation to all browser PAD applications is an argument from architecture; the experiment tests one phone/OS/older-browser path and one named PAD service. ^v2

## Summary

This paper provides a useful within-source comparison of three attack paths. It first confirms that its sampled physical presentation attacks fail against Unissey's web PAD: each of five physical artefacts fails on all 12 camera/light combinations. It then submits ordinary face video through common virtual cameras and a capture card. Every supported browser/tool combination is rejected; several combinations cannot run. These results demonstrate resistance to the tested delivery methods rather than the impossibility of injecting accepted biometric media.

The decisive comparison uses a rooted Android phone and an older browser camera interface to replace image frames from the legitimate sensor. With that path established, static photographs, reenactments, low-quality deepfakes, ordinary videos and high-quality deepfakes each receive a success label for all four victims in the results table. The paper does not give repeat counts for these cells, so the finding should remain a successful demonstration across media/victim combinations rather than a precise attack acceptance percentage.

The named target makes this more actionable than anonymized research, and the failed simple attacks are as informative as the successful invasive ones. Yet its target vendor coauthors the paper, the backend version is omitted, and the exploit configuration uses a Samsung S8, Android 9 and a deliberately old browser. It tests PAD and capture defenses, not document authenticity, identity matching or universal uniqueness. Later Unissey IAD certifications concern named later versions and should neither erase nor be treated as replications of this historical result.

## Key numbers

- Five physical presentation types × 12 camera/light combinations, zero successes (Table 1; Fact f2).
- Four injection delivery tools and five browser/OS configurations, with incompatible cells distinguished (Table 2; Fact f3).
- Five media types × four victim columns labeled Success after camera-hook injection; repeated trial denominator absent (Table 4; Fact f5).

## Methods and limits

- One named vendor with a coauthor from that vendor; no current backend version, independent replication, genuine-user error rate or field prevalence.
- Basic virtual-camera rejection and camera-hook defeat are different test conditions; neither alone characterizes every injection route.
- Read alongside [[CLR Cert certified products - Injection attack detection registry]] for later, version-specific certification records, not as a before/after causal test.

## 2026-10-18 — codex-2 fulltext — gpt-6

Downloaded and identified the publisher's article PDF and its matching 2023 IMCIC volume I front matter. The [volume's copyright sheet](https://www.iiis.org/CDs2023/CD2023Spring/books/IMCIC-I.pdf) (physical PDF page 2) permits abstracting and private/classroom photocopying, but directs other copying and republication requests to its copyright manager: "For other copies, reprint, or republication permission, write to IIIS Copyright Manager". No separately licensed author/repository edition was located in title searches. Marked full-text unavailable because the proceedings notice requires permission for this public republication; the article itself is downloadable. No experiment was re-evaluated in this archival pass. ^c2ft-20261018-availability
