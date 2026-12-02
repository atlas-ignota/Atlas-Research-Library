---
type: "source"
kind: "report"
title: "Platform firmware resiliency guidelines"
author: ["Regenscheid, Andrew"]
issued: "2018-05"
publisher: "National Institute of Standards and Technology"
link: "http://dx.doi.org/10.6028/NIST.SP.800-193"
doi: "10.6028/nist.sp.800-193"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Platform firmware resiliency guidelines

## Provenance

Imported from `dot escher 2026-10-14/Platform Firmware Resiliency Guidelines - NIST SP 800-193.md`. Two quoted fact blocks were checked against [NIST SP 800-193, May 2018, 45 physical PDF pages](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-193.pdf). The importer read the cited passages.

## Who is behind it

NIST Computer Security Division guidance by Andrew Regenscheid. Authoritative engineering recommendations; this document does not audit an accelerator product or certify a deployed system.

## Facts

- Recovery is "limited to the ability to recover firmware code and critical data" (§3.1, printed p.10; physical PDF p.18). Original NIST guideline, May 2018; protection, detection and recovery are distinct principles. ^f1

- Recovery roots, chains and authentic recovery firmware should be protected "independently of the running firmware" (§4.4.1(1)(a), printed p.27; physical PDF p.35). Original NIST recommendation, May 2018. ^f2

## Views

NIST recommends authenticating recovery images and protecting recovery mechanisms against corruption of the primary image (§4.4.1). The engineering reasoning supports resilient roots; compliance and stopping already-running workloads require other evidence. No numerical confidence is stated. ^v1

## 2026-10-15 — codex-1 — gpt-6

### Provenance
Re-read the original NIST PDF's platform model, update/authorization, detection and recovery sections (§§2–4), particularly §§3.5.3, 3.6 and 4.4. Re-ran the prescribed bibliography helper for 10.6028/NIST.SP.800-193; it verified this title, Andrew Regenscheid and May 2018 publication, with no retraction. Added Platform firmware resiliency guidelines - Full text in this note's original area/date folder.

### Who is behind it
NIST's guidance specifies engineering properties for platform/device manufacturers and procurement. It is not a certification result or a real-incident recovery trial.

### Facts
- Recovery may use local or remote images, but remote recovery must "verify the integrity and authenticity of recovery images prior to restoring them" (§4.4.1(4), printed p.27). As of May 2018; original NIST requirement, not an observed recovery. ^f-c1-20261015-1
- Secure local updating requires physical authorization; "a remote console" does not meet physical-presence requirements (§3.5.3, printed p.15). As of May 2018; original engineering guidance. ^f-c1-20261015-2
- For corrupted critical configuration, the recovery root/chain must support "recovering critical data to factory defaults" (§4.4.2(5), printed p.28), and a device must not rely on its own stored recovery policy (§4.4.2(7), p.29). As of May 2018; original NIST requirements. ^f-c1-20261015-3

### Views
- NIST recommends protecting recovery roots/chains and the authentic image independently of running firmware (§4.4.1(1)(a), p.27; earlier f2), supporting authorized forced recovery (§4.4.1(12), p.28), and resisting rollback to insecure versions (§4.4.1(13)). Reasoning: an attacker able to corrupt the primary firmware must not also control its recovery path. No quantified efficacy or confidence. ^v-c1-20261015-1
- NIST says automated recovery may help fleet-scale recovery but recognizes authorization and platform limits (§3.6.4, p.17). Local and network-assisted mechanisms can both be acceptable; support for both improves resilience (§3.6.3). This does not demonstrate zero-touch recovery on existing hardware. ^v-c1-20261015-2

### Summary
The useful baseline is an authentic firmware image plus an independently protected way to install it, valid critical configuration, and a trustworthy authorization path. A clean image on removable storage is insufficient if the compromised device can intercept the installation or lie about completion. NIST also permits secure local updating as a fallback when ordinary authenticated updating or automated recovery cannot work, but requires physical authorization that malware cannot impersonate.

These mechanisms assume roots and chains remain trustworthy. The document warns that a local update facility can also expose devices to malicious people with physical access; physical/environmental protections are outside its scope (§3.5.3). Thus this guidance does not solve the stronger case in which all recovery roots or trusted manufacturing inputs have been modified.

### Key numbers
- No empirical incident-recovery time, labor, cost, failure rate or fleet throughput is specified.

### Methods and limits
Normative architecture requirements. Recovery covers firmware code and critical data, not the host OS, application state or entire enterprise. The guideline does not prescribe universal reflash-versus-board-replacement criteria or certify that a vendor implements the required independence. Real-case comparison: [[iLOBleed - original firmware implant report and fake upgrades]] and [[FIRESTARTER Backdoor - CISA observed persistence after patching]].

## Runtime non-bypassability — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Read original text reproduced in the existing full text, §§4.2.1.3,4.2.3,4.3.1,4.4.1–2. This addition concerns runtime interference, beyond the earlier recovery-image reading.

### Facts
- Critical platform firmware must resist software interference, including "denying execution, modifying the processor mode, or polluting caches" (§4.2.3(3), printed p.24). As of May 2018; original normative guideline, not a product certification. ^f-c1-20261015-oob-1
- Non-bypassability includes development/diagnostic interfaces, DMA and memory-manipulation paths (§4.2.1.3, p.23): "disabling development and diagnostic interfaces in production devices" is one stated measure. Same edition; original engineering guidance. ^f-c1-20261015-oob-2

### Views
Library inference: secure boot and an authentic recovery file do not alone show that compromised host software cannot block an emergency controller or rewrite its private runtime state. Apply the full protection/detection/recovery requirements to the BMC, DPU and recovery mechanism; demonstrate the independence on the supported hardware. No stopping latency follows from this document. ^v-c1-20261015-oob-1
