---
type: source
kind: paper
title: "Video Injection Attacks on Remote Digital Identity Verification Solution Using Face Recognition"
author: ["Carta, Kévin", "Barral, Claude", "El Mrabet, Nadia", "Mouille, Stéfane"]
issued: 2022-03
publisher: "Proceedings of the International Multi-Conference on Complexity, Informatics and Cybernetics"
link: "https://doi.org/10.54808/IMCIC2022.02.92"
doi: "10.54808/imcic2022.02.92"
accessed: 2026-10-18
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Video Injection Attacks on Remote Digital Identity Verification Solution Using Face Recognition

## Provenance

Found by following the bibliography of Kévin Carta's [IFPC 2025 talk](https://pages.nist.gov/ifpc/2025/presentations/09.pdf). Read the complete [six-page proceedings paper, pp. 92–97](https://www.iiis.org/CDs2022/CD2022Spring/papers/ZA639OX.pdf); visually verified both results tables on p. 97. DOI metadata verified with bib. A downloadable copy was obtained; complete reproduction terms were not established, so no full-text companion was published in this run.

## Who is behind it

Carta and Mouille are affiliated with CLR Labs, Barral with Bactech, and El Mrabet with Ecole des Mines de St Etienne. This combines a commercial security-testing laboratory with academic and consulting expertise. The unnamed target is a real market identity-verification solution; the paper does not identify its vendor, version or whether its operator commissioned this experiment. It is external technical research, not evidence of independence from every commercial interest. No funding declaration was found in the six-page paper.

## Facts

- The target performs server-side challenge checks, passive artefact detection and face matching against an identity-document image: "remote server side" (§3-B, p. 95). The document is assumed stolen rather than its authenticity protection being attacked. As of the 2022 experiment; original system description. ^f1

- This is actual camera-path substitution, not footage held to a lens: "modify the video stream" (§3-D, p. 96). The experiment uses rooted Samsung Galaxy S8 and S9 devices and a camera hook; target-specific injection code is not published. As of 2022; original experiment. ^f2

- Setup cost is separate from attack-media preparation: "Two weeks of work" (§4, p. 96) must be added to the times in the tables, for creating the injection platform. Each attack was tried 20 times per injection variant (p. 97). As of 2022; original workload and trial count. ^f3

- Table 1, attacks reconstructed live, reports high-quality deepfake success 2/20 (10%) and morphing-video 1/20 (5%); the other three media types record zero. Table 2, all challenge orders prepared beforehand, reports Deepfake-LQ+HQ 1/20 (5%), high-quality deepfake 4/20 (20%), and morphing-video 4/20 (20%); exact cell "4/20 = 20%" (p. 97). Row labels, columns and denominators visually checked against the page. These are attack-trial results on the one reported solution, not vendor counts. As of 2022; original experiment. ^f4

- The target also had specific injection defenses: "dedicated to injection attacks" (p. 97). The authors attribute the low live-reconstruction results to those controls, but do not supply an ablation demonstrating their causal contribution. As of 2022; original observation plus authors' explanation. ^f5

## Views

- Carta and colleagues recommend server-side countermeasures and a mutually authenticated secure channel between camera and operating system (§5, p. 97). They reason that attackers control the device and can bypass client checks. The claim that any client security can be bypassed is broader than this bounded experiment; no calibrated confidence or tested secure-channel implementation is supplied. ^v1

## Summary

The paper evaluates injection against a commercial-style Android remote identity-verification flow with document-supported face matching, passive detection and randomly requested facial challenges. The researchers assume access to the victim's identity document and prepare media capable of satisfying the challenge set. They substitute camera output before it reaches the verification service, leaving the remote server to make the actual liveness and match decisions.

Two delivery variants matter. One reconstructs an answer from challenge-specific media as requests arrive. The other prepares every possible challenge order in advance. The latter takes more preparation and storage but avoids discontinuities. Each of five media types is tried 20 times in each variant. Live reconstruction yields two accepted high-quality deepfakes and one accepted morphing video. Prebuilt sequences yield one accepted combined low/high-quality deepfake, four high-quality deepfakes and four morphing videos. Photo montage and low-quality deepfakes fail in both variants. The reported preparation times exclude two weeks spent setting up injection.

This is useful historical evidence of partial defeat of server-side biometric checks even when the tested application had injection-specific controls. Its modest success rates also prevent treating injection availability as equivalent to universal acceptance. The product is unnamed and unversioned, subject diversity is not sufficiently specified, and only one market solution's results are displayed. The work offers neither current-product certification nor a comparison of vendors, and its server-side-defense recommendation remains a design argument rather than a demonstrated complete solution.

## Key numbers

- 20 attempts per media type per delivery variant; two weeks of setup in addition to media preparation (§4; Fact f3).
- Live reconstruction: 10% high-quality deepfake and 5% morphing-video acceptance (Table 1; Fact f4).
- Prebuilt challenge orders: up to 20% acceptance (Table 2; Fact f4).

## Methods and limits

- One reported, unnamed and unversioned target; no deployment base rate, confidence intervals or genuine-user rejection measurement.
- Rooted-device control and a stolen document are assumptions. This does not establish attacks through an uncompromised phone or defeat of document authenticity checks.
- The 2023 named Unissey browser experiment is a related later work, not a replication of these exact target/version conditions.

## 2026-10-18 — codex-2 fulltext — gpt-6

Downloaded and identified the publisher's article PDF and its matching 2022 IMCIC volume II front matter. The [volume's copyright sheet](https://www.iiis.org/CDs2022/CD2022Spring/books/IMCIC-II.pdf) (physical PDF page 2) permits abstracting and private/classroom photocopying, but directs other copying and republication requests to its copyright manager: "For other copies, reprint, or republication permission, write to IIIS Copyright Manager". No separately licensed author/repository edition was located in title searches. Marked full-text unavailable because the proceedings notice requires permission for this public republication; the article itself is downloadable. No experiment was re-evaluated in this archival pass. ^c2ft-20261018-availability
