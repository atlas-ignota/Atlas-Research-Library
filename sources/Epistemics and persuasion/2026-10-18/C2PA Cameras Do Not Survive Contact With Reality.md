---
type: "source"
kind: "post"
title: "C2PA Cameras Do Not Survive Contact With Reality"
author: ["Buchanan, David"]
issued: "2026-08-25"
publisher: "David Buchanan's Blog"
link: "https://www.da.vidbuchanan.co.uk/blog/android-c2pa.html"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# C2PA Cameras Do Not Survive Contact With Reality

**Provenance.** Independent researcher's original attack account, read in full after a recent-critique search; cache 285e4c8586314411.txt. Linked demonstrations/code were not executed. Claims about Google handling are Buchanan's account, not a separately read vendor advisory.

**Who is behind it.** Buchanan (retr0id) researches hardware/software security. Strongly skeptical of C2PA's camera claims; thanks critic Neal Krawetz and PASAWG. He discloses receiving a Google bounty for the reported research. This is a technical demonstration and argument, not neutral language or a prevalence study.

## Facts

- Buchanan reports testing rooted "Pixel 8a and 9a" devices (How did I sign the demo image and video?). As of 2026-08-25; original author demonstration. Do not silently change the tested models to Pixel 10. ^f1
- His reported mechanism uses root to ask the secure element to sign arbitrary content; "an attacker does not need the raw key material" (How does root LPE break hardware-backed key attestation?). Same as-of; original technical explanation, not a cryptographic key-extraction claim. ^f2
- An edit dated 2026-08-25T19:12:16Z says "Google appears to have removed" the demonstration video's camera-capture disclosure (opening). Same as-of; author observation, not independently reproduced. ^f3

## Views

- Buchanan argues that protecting a signing key is insufficient if compromised software can invoke it on arbitrary data. He predicts existing Android capture stacks cannot provide the advertised assurance without a substantially protected image-processing pipeline. His broad claims about all Android camera apps extrapolate beyond the specifically described tests. ^v1

## Summary

The post attacks the route by which supposedly camera-origin media reaches a protected signing key. Root obtained through an exploit can leave bootloader/attestation checks apparently normal, while allowing the attacker to request signatures on arbitrary images or video. The author illustrates forged camera-origin claims and describes both software and hardware routes, alongside mitigations and their limitations. The practical relevance is a false positive from a present, validly signed credential, rather than credentials lost in transit. This run read the account but did not reproduce the exploit, assess each other Android camera application or verify current patch status. August test conditions must therefore remain attached to the finding.

## Methods and limits

- Do not infer that every Pixel 10 credential is forged or that current patches are unchanged.
- No exploitation performed; no credentials, keys or operational attack instructions copied into the library note.
