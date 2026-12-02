---
type: source
kind: post
title: "Attracting flies with Honey(gain): Adversarial abuse of proxyware"
author: ["Brumaghin, Edmund","Ventura, Vitor"]
issued: 2021-08-31
publisher: "Cisco Talos"
link: "https://blog.talosintelligence.com/proxyware-abuse/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Attracting flies with Honey(gain): Adversarial abuse of proxyware

**Provenance.** Original Talos article, found through proxyware searches. Read the overview, adoption evidence, risks, sampled loader/Honeygain/Nanowire analysis and conclusion; low-level malware listings were skimmed. Old /2021/08/proxyware-abuse.html references point to this same article.

**Who is behind it.** Cisco Talos threat researchers analyzing malware and selling security products. Technical sample observations are first-party; product coverage is marketing. Adoption numbers are platform claims and user-community reports, not a census. Some reputational-risk examples are explicitly unverified anecdotes.

## Facts

- Platforms act as a "go-between" between bandwidth sellers and traffic buyers (Headlines/Introduction). As of August 2021; Honeygain, IPRoyal Pawns, Nanowire, Peer2Profit and PacketStream are named examples, without a measured common network size. ^f1
- Peer2Profit claimed "roughly 55,000 users" (How widespread). A platform enrollment claim repeated by Talos, not 55,000 simultaneous exits or a researcher-measured count. ^f2
- Honeygain claimed "approximately 250,000 survey responses" (How widespread). A self-selected platform survey claim, not user population or active devices. The underlying survey was not read in this run. ^f3
- Talos observed malicious deployment and patched clients that suppress notifications and route bandwidth earnings to an attacker's account (How did it work; Stage 2C): "silently launching". Original sample analysis; installation is not necessarily owner-consented merely because the platform has legitimate customers. ^f4
- Nanowire deployment functionality was present but "not directly called" in the analyzed sample (Stage 2C). Capability/code-path evidence, not proof of executed Nanowire enrollment in that run. ^f5
- DNS activity and plaintext HTTP content can be visible to relay nodes (What could possibly go wrong): "monitor the DNS activity". Protocol observation/assessment, distinct from decrypting properly authenticated HTTPS or identifying the buyer behind a gateway. ^f6

## Views

- Talos recommends treating corporate proxyware as potentially unwanted software and investigating whether installation came from malware or an employee policy violation. It recommends logging and alerting on connections to platform infrastructure (Conclusion). No measured precision/recall or blanket claim that all installations are malware is established. ^v1
- The article argues proxy exits are harder to catalog than Tor. That is a 2021 assessment; later infiltration and classification research demonstrates partial cataloging and detection, so it should not be read as permanent invisibility. ^v2

## Summary

The article documents a two-sided market and a second monetization route: ordinary users may sell spare bandwidth, while malware operators install the same legitimate clients on someone else's machines and collect the rewards. Trojans can bundle proxyware with miners and stealers, and suppress the prompts that might expose participation. A proxyware installation therefore does not establish informed permission from the network subscriber.

The article's strongest evidence is sample behavior and protocol analysis. Its broad adoption evidence is much weaker: provider enrollment/survey claims, DNS activity and anecdotes about blocked home connections. Those cannot be turned into measured active exits. Likewise, code capable of running Nanowire is not evidence that the analyzed sample actually did so.

For defenders, the source highlights two different problems: external traffic can masquerade as a residential or corporate subscriber, while an organization's own endpoint can become a relay for outsiders. DNS/API and endpoint evidence can expose the latter. The piece does not publish actual customer identities, a general buyer-identity recovery method, earnings distributions or a disruption/recovery experiment.

## Key numbers

- Peer2Profit claimed roughly 55,000 enrolled users; Honeygain claimed approximately 250,000 survey responses (f2–f3). Neither is a concurrent-exit measurement.

## Methods and limits

Selected malware samples, vendor telemetry, claimed adoption and community anecdotes. Separate demonstrated execution from dormant functionality, and direct findings from platform/user claims. No representative traffic mix or count of unique paying customers.
