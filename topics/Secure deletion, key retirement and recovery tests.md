---
type: topic
title: "Secure deletion, key retirement and recovery tests"
areas: ["AI infrastructure security","AI security and control","Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Secure deletion, key retirement and recovery tests

**Scope.** Storage and physical-memory experiments, deletion protocols and distributed deletion operations relevant to retiring encrypted model artifacts. Preserve media, hardware access, key/IV assumptions, backup coverage, external copies and completion evidence. [[Auditing model-weight custody and retirement]] retains assurance opinions, audit procedures and legal deletion remedies.

**Read this first.** This topic organizes the cited source notes and their reported limits; it does not add a fresh audit of the underlying records. Preserve the edition, jurisdiction, sample and observed endpoint attached to each finding.

## Overview

- **Application key cleanup can leave recoverable memory material after abnormal termination.** Sawa and colleagues observe persistence in all tested application/setup combinations; missing initialization vectors limit their decryption claim. [Sawa 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Analysis%20of%20Encryption%20Key%20Zeroization%20from%20System-wide%20Perspective.md)

- **Controller erasure acknowledgments require a media-specific trust argument.** Wei and colleagues found reliable erasure in four of seven evaluable historical ATA-SECURITY implementations; the 2011 sample does not establish present device prevalence. [Wei 2011 f1](../sources/AI%20infrastructure%20security/2026-10-16/Reliably%20Erasing%20Data%20From%20Flash-Based%20Solid%20State%20Drives.md)

- **A deletion protocol may prove failure without proving global absence.** The public-verifiability proposal links a signed deletion commitment to a subsequently recovered key, leaving unrelated copies outside that proof. [Hao 2016 f1](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20Secret%20Data%20with%20Public%20Verifiability.md)

- **Distributed deletion is an accountable workflow rather than one request.** Twitter describes asynchronous partner confirmations and retained progress; offline datasets need separate treatment, without a measured comprehensive-copy eradication result. [Twitter Engineering 2020 f2](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20data%20distributed%20throughout%20your%20microservices%20architecture.md)

## Facts

### Media and memory recovery after claimed erasure

- Florian Picca's process-memory demonstrations recover a derived key after Java null assignments plus explicit garbage collection, and both password/key material after PyNaCl variable deletion plus collection. In the C example, GCC -O1 removes the source wipe while the unoptimized build does not leave the searched password visible. These illustrative Linux outputs have no repeated-trial denominator, retention-time distribution or complete runtime-version specification; they do not establish universal language behavior. [Memory Data Residue 2024 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Memory%20Data%20Residue%20-%20Deletion%20and%20Measured%20Erasure%20Limits.md)

- Mellings and Blyth's 2018 XErase V12 report records four SSD/HDD samples passing ADISA Level 2 recovery tests with the stated NIST 800-88 Clear setting; certificate functionality was tested on a separate single drive. The report does not establish current revalidation or universal erasure. [Mellings and Blyth 2018 f1-f4](../sources/AI%20infrastructure%20security/2026-10-20/ADISA%20XErase%20V12%20-%20Sample%20Sanitization%20and%20Certification%20Boundaries.md)

- GAO's 2001 DOE audit selected 40 headquarters computers, of which fourteen could not be tested because of hardware or interface problems; three of the 26 testable machines retained readable information. The historical readback finding does not estimate current DOE practice or failures among untestable drives. [GAO 2001 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Safeguarding%20of%20Data%20in%20Excessed%20Department%20of%20Energy%20Computers.md)

- GAO's internal OIG tests a judgmental sample of 141 of 426 disposal-ready drives in 2016, finding no readable data after degaussing. Its phone sample differs: 27 of 52 BlackBerrys were wiped, 22 were not and three could not be assessed. The favorable control conclusion also relies on encryption, restricted access and planned shredding; it does not establish observed erasure of every phone. [GAO OIG 2016 f1-f2; v1; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Controls%20for%20Removing%20Sensitive%20Data%20from%20Select%20Media%20Devices.md)

- NASA OIG reports contractor testing of 730 excess IT items in June 2009–June 2010 found fourteen computers failing sanitization verification. Ten were nevertheless sold without further remedial action; auditors intercepted four. The failed-test-to-release breakdown is documented, while unavailable sold drives prevent determining the sensitivity of all retained data. [NASA OIG 2010 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Preparing%20for%20the%20Space%20Shuttle%20Program's%20Retirement.md)

- Sawa and colleagues observed encryption-key persistence after abnormal termination in all tested application/setup combinations. Their physical-memory observations demonstrate a cross-layer cleanup limitation, while neither covering every application nor establishing recoverable plaintext without the initialization vectors. [Sawa 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Analysis%20of%20Encryption%20Key%20Zeroization%20from%20System-wide%20Perspective.md)

- Hasan and colleagues show all-zero digital readback can conceal detectable analog threshold-voltage differences after NAND scrubbing. Their attack needs raw NAND access and bypasses normal SSD translation and error correction; it is a physical-remanence demonstration rather than ordinary-interface recovery prevalence. [Hasan 2020 f1](../sources/AI%20infrastructure%20security/2026-10-16/Data%20Recovery%20from%20%E2%80%9CScrubbed%E2%80%9D%20NAND%20Flash%20Storage%20-%20Need%20for%20Analog%20Sanitization.md)

- Wei and colleagues tested twelve historical SSDs; four of seven evaluable ATA-SECURITY implementations reliably erased data, with another encrypted device unverifiable. Chip-level recovery checks challenge controller acknowledgments, but this 2011 sample cannot establish present drive prevalence or complete backup inventory. [Wei 2011 f1](../sources/AI%20infrastructure%20security/2026-10-16/Reliably%20Erasing%20Data%20From%20Flash-Based%20Solid%20State%20Drives.md)

- Meijer and van Gastel demonstrated recovery of an old unprotected crypto-blob and decryption key on a tested Samsung 840 EVO after protection was enabled. This model-specific firmware experiment challenges encryption-state claims, without supplying a universal encrypted-retirement failure rate. [Meijer 2019 f2](../sources/AI%20infrastructure%20security/2026-10-16/Self-Encrypting%20Deception%20-%20Weaknesses%20in%20the%20Encryption%20of%20Solid%20State%20Drives.md)

- **Maurice et al.** A CUDA allocation-and-zeroing program left "a portion of the memory" recoverable in the authors’ PRAMIN dump (§7). Original Fermi/Kepler-era experiment in 2014; no byte fraction or repeat count is reported in that passage. [Confidentiality Issues on a GPU in a Virtualized Environment f1](../sources/AI%20infrastructure%20security/2026-10-16/Confidentiality%20Issues%20on%20a%20GPU%20in%20a%20Virtualized%20Environment.md)

- **Drewes et al.** Pentimento is "analog residue of digital data" after logical wiping (§1, manuscript p.1). Original 2024 experimental mechanism: transistor aging. [Pentimento: Data Remanence in Cloud FPGAs f1](../sources/AI%20infrastructure%20security/2026-10-16/Pentimento%20-%20Data%20Remanence%20in%20Cloud%20FPGAs.md)

- **Chow et al.** Three routinely used machines retained 23 KB–3 MB of planted markers after "14 days" (§3.2). Original 2005 measurements of Linux and Windows machines, not a universal persistence bound. [Shredding Your Garbage: Reducing Data Lifetime Through Secure Deallocation f1](../sources/AI%20infrastructure%20security/2026-10-16/Shredding%20Your%20Garbage%20-%20Reducing%20Data%20Lifetime%20Through%20Secure%20Deallocation.md)

- **Chow et al.** Password tracing in Mozilla 1.5-r1 found residuals in browser strings, X events and "Kernel socket buffers" (§4.1.1; version in footnote3). Original 2004 whole-system-simulation experiment on selected paths. [Understanding Data Lifetime via Whole System Simulation f1](../sources/AI%20infrastructure%20security/2026-10-16/Understanding%20Data%20Lifetime%20via%20Whole%20System%20Simulation.md)

- **Zhang et al.** The experiment uses "four separate OCT FPGA-based nodes" and reads a 4-GB DDR4 region after removing refresh capability (§III). Original August 2024 study on Alveo U280, with prior charge/polarity preparation. [Security Risks Due to Data Persistence in Cloud FPGA Platforms f1](../sources/AI%20infrastructure%20security/2026-10-16/Security%20Risks%20Due%20to%20Data%20Persistence%20in%20Cloud%20FPGA%20Platforms.md)

- Schneider and colleagues recovered nontrivial prior-user data from ostensibly new low-cost USB drives and inferred recycled flash chips in most positive cases; the selected bargain-market sample shows component-level remanence without establishing enterprise-SSD prevalence or a documented custody chain. [Schneider 2025 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/In%20Search%20of%20Lost%20Data%20-%20Flash%20sanitization%20practices.md).
- McAfee's August 2015 account describes Team JellyFish releases as proofs of concept and distinguishes warm-reboot data storage from continuing GPU execution: using retained data requires a startup host application, rather than demonstrating an uninterrupted malicious instruction stream. [McAfee Labs 2015 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/McAfee%20Labs%20Threats%20Report%20August%202015%20-%20GPU%20malware.md).
- The SEC's Morgan Stanley order documents an unapproved disposal-subcontractor change and unread certificates, discovery by an auction-drive buyer, and later forensic recovery of customer information; most affected 2016 drives remained missing, while notification totals were broader than verified outsider recoveries. [U.S. Securities and Exchange Commission 2022 f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Morgan%20Stanley%20Smith%20Barney%20-%20SEC%20device%20disposal%20order%202022.md).
- El Emam and colleagues recover data, including health-related correspondence, from selected functional second-hand PC drives, replacing all nonfunctional purchases and excluding servers; their actual-recovery denominator differs from potentially recoverable drives and does not estimate failed-enterprise-media recovery or subsequent patient harm. [El Emam 2007 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Personal%20health%20information%20remnants%20in%20second-hand%20drives%202007.md).
- Garfinkel and Shelat recover personal and corporate records from secondary-market disks, finding only twelve of 129 imaged drives sanitized; they characterize the small convenience sample qualitatively rather than as a population prevalence estimate. [Garfinkel 2003 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/Remembrance%20of%20Data%20Passed%20-%20Disk%20sanitization%20study%202003.md).
- The 2006 second-hand-disk study recovers corporate payroll and network information, but its narrative and comparison table disagree on unreadable and wiped-drive counts; those inconsistencies preclude selecting an unqualified aggregate sanitization rate. [Jones 2006 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/The%202006%20analysis%20of%20information%20remaining%20on%20second-hand%20disks.md).
- The Australian second-hand-hardware study recovers SCADA software, historian data and credentials from unformatted mining-company disks; its forty-eight cases include RAID systems, and no subsequent attack or environmental harm is demonstrated. [Valli 2008 f1, f2, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/The%202008%20Australian%20study%20of%20remnant%20data%20on%20enterprise%20hard%20disks.md).

- Skorobogatov bypasses erase-before-unlock with power glitching on PIC16F873, ATmega 163 and ATtiny 12. Separate SRAM tests use nine samples across three Motorola device/batch groups, defining remanence time at 50% cell-state loss. These historical embedded-device results distinguish protection-state changes from verified destruction. [Skorobogatov 2018 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Embedded%20Memory%20Remanence%20-%20Erase%20Before%20Unlock%20and%20Sample%20Limits.md)

### Protocol guarantees and excluded recovery paths

- Diesburg and colleagues' ACSAC 2012 TrueErase prototype found no sensitive remnants in raw-storage scans after PostMark workloads with 20% of files marked sensitive; selected failure and request-consolidation cases were also checked. TAP enumeration reached about 10,000 states and 2.7 million transitions with two-version checking, rather than proving the whole stack. The local storage-path design assumes uncompromised control and excludes backups/distributed copies; this is distinct from its 2016 extension. [TrueErase 2012 f1–f2, v1 and Summary](../sources/AI%20infrastructure%20security/2026-10-20/TrueErase%20-%20Controlled%20Storage%20Paths%20Are%20Not%20Global%20Copy%20Deletion.md).

- Reardon, Capkun and Basin's DNEFS assumes atomic purging against a storage adversary outside the data's lifetime. Bad erase blocks can retain keys, and secure swap/cache integration remains future work; its guarantee retains these storage and operating-system boundaries. [DNEFS 2012 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Data%20Node%20Encrypted%20File%20System%20-%20Efficient%20Secure%20Deletion%20for%20Flash%20Memory.md)
- PURE proves zeroing of a specified memory region on a constrained device, assuming correct MCU hardware and excluding physical attacks. De Oliveira Nunes and colleagues' reported at-most-1.6% runtime overhead over attestation measures cost, rather than an all-copy erasure success rate. [PURE 2019 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/PURE%20-%20Verified%20Update%20Reset%20and%20Erasure%20in%20Low-End%20Embedded%20Systems.md)
- Tang and colleagues' FADE overlay requires at least N−M+1 of N key managers to erase control keys when M shares permit access. Its basic performance prototype uses one manager without attribute-based encryption; threshold erasure remains a protocol assumption rather than observed deletion. [FADE 2012 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Secure%20Overlay%20Cloud%20Storage%20with%20Access%20Control%20and%20Assured%20Deletion.md)

- Zhao and Mannan implement two Gracewipe prototypes with TrueCrypt or a Seagate self-encrypting drive, TPM and Intel TXT. Their attestation signs measurements and a verifier nonce, while their deletion scope explicitly concerns the copy captured by the adversary. This historical prototype can concern execution of a deletion procedure for that copy without demonstrating absence of every prior plaintext, key or duplicate. [Gracewipe 2015 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Gracewipe%20-%20Secure%20and%20Verifiable%20Deletion%20under%20Coercion.md)

- The publicly verifiable deletion proposal supplies failure evidence through a signed deletion commitment and a subsequently recovered key. It supports accountability when deletion fails, rather than proving that no other key, plaintext or model-weight copy survives. [Hao 2016 f1](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20Secret%20Data%20with%20Public%20Verifiability.md)

- The backup-purging paper explicitly targets compliance rather than security, excluding malicious insiders who already copied keys or data and forensic recovery. Its restoration demonstrations therefore do not validate retirement of every replica, key-store backup or previously exposed plaintext copy. [Scope 2022 f2](../sources/AI%20infrastructure%20security/2026-10-16/Purging%20Compliance%20from%20Database%20Backups%20by%20Encryption.md)

- The secure-memory-erasure protocol’s symbolic agreement analysis omits term sizes and assumes sufficient memory exhaustion outside its model. Its transcript guarantees therefore cannot independently establish physical-memory coverage, optimal adversary resistance or a complete inventory of hidden model-weight copies. [Trujillo-Rasua 2019 f1](../sources/AI%20infrastructure%20security/2026-10-16/Secure%20Memory%20Erasure%20in%20the%20Presence%20of%20Man-in-the-Middle%20Attackers.md)

- **Peterson et al.** Randomized-key deletion across all versions requires overwriting "all stub occurrences" in the version chain (§3.3.1). Original 2005 construction analysis; single-version and all-version deletion differ. [Secure Deletion for a Versioning File System f1](../sources/AI%20infrastructure%20security/2026-10-16/Secure%20Deletion%20for%20a%20Versioning%20File%20System.md)

### Distributed deletion workflows and completion evidence

- Meta's SCARF account reports retiring 12.8 million data types across 21 systems in the preceding year, with staged read/write blocking before deletion. These are classes of data, not individual records, and retained backups can restore mistakes; the operator account does not establish exhaustive erasure. [Meta 2023 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Automating%20data%20removal.md)
- DELF's Facebook validation detected 3,266 omitted edge-type deletion handlers during May 2018–April 2019. Its 95.0% precision and 74.8% recall use developer annotations as ground truth; malicious developers are excluded and backups can retain deleted data for up to 90 days. [DELF 2020 f1-f4](../sources/AI%20infrastructure%20security/2026-10-20/DELF%20-%20Safeguarding%20deletion%20correctness%20in%20Online%20Social%20Networks.md)

- Twitter’s 2020 deletion architecture uses asynchronous partner consumers that call back to confirm deletion while pipeline state preserves progress. Offline datasets, including training data, require separate handling; this operational coordination design does not measure comprehensive distributed-copy eradication. [Twitter Engineering 2020 f2](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20data%20distributed%20throughout%20your%20microservices%20architecture.md)

- Dropbox’s Object Store account reports that compaction bugs required forensic work and batched deletion was not guaranteed. Its architecture later uses per-object keys, but the provider’s crypto-shredding claim is not an independently tested census of surviving decryption material. [Xing 2022 f2](../sources/AI%20infrastructure%20security/2026-10-16/Everything%20in%20its%20write%20place%20-%20Cloud%20storage%20abstraction%20with%20Object%20Store.md)

- Uber’s lifecycle architecture records trigger parameters, execution steps, processed partitions, completion status and failure reasons. These audit fields distinguish candidates and approvals from execution within an SLA; the migration account does not establish universal dataset coverage or completed deletion verification. [Krishnaswamy 2023 f2](../sources/AI%20infrastructure%20security/2026-10-16/Evolution%20of%20Data%20Lifecycle%20Management%20at%20Uber.md)

- Seagate describes different sanitization paths for returned drives and physical destruction of unrepairable units, while recommending customers clear data before shipment; the vendor process account does not quantify verified destruction or cover pre-receipt custody outcomes. [Seagate Technology 2016 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Seagate%20-%20Media%20sanitization%20during%20product%20returns%202016.md).
- Google's October 2025 post announces a future transition toward layered encryption and cryptographic erasure, claiming verification of media-key deletion; it establishes a provider plan and prior destruction policy without proving fleet-wide completion or device-level recovery resistance. [Pescitelli 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/The%20future%20of%20media%20sanitization%20at%20Google%202025.md).

- Alberta's privacy regulator reports that a purchaser found personal information on one Bow Valley College server among 21 decommissioned units. The college believed wiping was contracted but had no signed agreement or written assurance of erasure/destruction. Its promised independent audit, due February 2014, is not a completed verification result; the summary establishes disclosure from one server, not all 21. [Alberta OIPC 2013 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/Bow%20Valley%20Server%20Disposal%20-%20Assumed%20Wiping%20and%20Missing%20Verification.md)

## Views

## Contradictions

- All-zero digital readback can coexist with analog NAND remanence in the tested raw-chip threat model; this does not mean the same data are recoverable through an ordinary SSD interface. [Hasan 2020 f1](../sources/AI%20infrastructure%20security/2026-10-16/Data%20Recovery%20from%20%E2%80%9CScrubbed%E2%80%9D%20NAND%20Flash%20Storage%20-%20Need%20for%20Analog%20Sanitization.md)

- The backup-purging method targets compliance and excludes prior malicious copying and forensic recovery, so its restoration demonstrations cannot serve as all-copy security certification. [Scope 2022 f2](../sources/AI%20infrastructure%20security/2026-10-16/Purging%20Compliance%20from%20Database%20Backups%20by%20Encryption.md)

## Key numbers

The values above retain their source-specific dates, populations and cost or outcome definitions; they are not pooled.

## Open questions

No directly matching existing Q-note was located in the shared knowledge folder; the neighboring topics in Scope provide the current routes.

## Gaps

- Model-specific tests spanning active memory, caches, ciphertext, all decryption paths and key-store backups.

- Independent complete target inventories and recovery attempts after distributed retirement, with hidden and offline copies explicitly in scope.

- Current media and firmware replication of historical erase failures, separated from population prevalence.

- Matched operational cost and time for approved scope, execution, failures, retry ownership and independent completion validation.

## Sources

- [An Evaluation of Personal Health Information Remnants in Second-Hand Personal Computer Disk Drives](../sources/AI%20infrastructure%20security/2026-10-17/Personal%20health%20information%20remnants%20in%20second-hand%20drives%202007.md) · tier 1 · paper · 2007
- [In the Matter of Morgan Stanley Smith Barney LLC: Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15b and 21C of the Securities Exchange Act of 1934 and Sections 203(e) and 203(k) of the Investment Advisers Act of 1940, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20infrastructure%20security/2026-10-17/Morgan%20Stanley%20Smith%20Barney%20-%20SEC%20device%20disposal%20order%202022.md) · tier 1 · report · 2022
- [Information Security: Controls for Removing Sensitive Data from Select Media Devices Prior to Disposal Were Effective](../sources/AI%20infrastructure%20security/2026-10-20/Controls%20for%20Removing%20Sensitive%20Data%20from%20Select%20Media%20Devices.md) · tier 1 · report · 2016
- [Preparing for the Space Shuttle Program’s Retirement: A Review of NASA’s Disposition of Information Technology Equipment](../sources/AI%20infrastructure%20security/2026-10-20/Preparing%20for%20the%20Space%20Shuttle%20Program's%20Retirement.md) · tier 1 · report · 2010
- [Automating data removal](../sources/AI%20infrastructure%20security/2026-10-20/Automating%20data%20removal.md) · tier 1 · post · 2023
- [Data Node Encrypted File System: Efficient Secure Deletion for Flash Memory](../sources/AI%20infrastructure%20security/2026-10-20/Data%20Node%20Encrypted%20File%20System%20-%20Efficient%20Secure%20Deletion%20for%20Flash%20Memory.md) · tier 1 · paper · 2012
- [DELF: Safeguarding deletion correctness in Online Social Networks](../sources/AI%20infrastructure%20security/2026-10-20/DELF%20-%20Safeguarding%20deletion%20correctness%20in%20Online%20Social%20Networks.md) · tier 1 · paper · 2020
- [PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems](../sources/AI%20infrastructure%20security/2026-10-20/PURE%20-%20Verified%20Update%20Reset%20and%20Erasure%20in%20Low-End%20Embedded%20Systems.md) · tier 1 · paper · 2019
- [Information Security: Safeguarding of Data in Excessed Department of Energy Computers](../sources/AI%20infrastructure%20security/2026-10-20/Safeguarding%20of%20Data%20in%20Excessed%20Department%20of%20Energy%20Computers.md) · tier 1 · report · 2001
- [Secure Overlay Cloud Storage with Access Control and Assured Deletion](../sources/AI%20infrastructure%20security/2026-10-20/Secure%20Overlay%20Cloud%20Storage%20with%20Access%20Control%20and%20Assured%20Deletion.md) · tier 1 · paper · 2012
- [Hardware Security Implications of Reliability, Remanence, and Recovery in Embedded Memory](../sources/AI%20infrastructure%20security/2026-11-05/Embedded%20Memory%20Remanence%20-%20Erase%20Before%20Unlock%20and%20Sample%20Limits.md) · tier 1 · paper · 2018
- [Analysis of Encryption Key Zeroization from System-Wide Perspective](../sources/AI%20infrastructure%20security/2026-10-16/Analysis%20of%20Encryption%20Key%20Zeroization%20from%20System-wide%20Perspective.md) · tier 2 · paper · 2025
- [Confidentiality Issues on a GPU in a Virtualized Environment](../sources/AI%20infrastructure%20security/2026-10-16/Confidentiality%20Issues%20on%20a%20GPU%20in%20a%20Virtualized%20Environment.md) · tier 2 · paper · 2014
- [Data Recovery from “Scrubbed” NAND Flash Storage: Need for Analog Sanitization](../sources/AI%20infrastructure%20security/2026-10-16/Data%20Recovery%20from%20%E2%80%9CScrubbed%E2%80%9D%20NAND%20Flash%20Storage%20-%20Need%20for%20Analog%20Sanitization.md) · tier 2 · paper · 2020
- [Deleting data distributed throughout your microservices architecture](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20data%20distributed%20throughout%20your%20microservices%20architecture.md) · tier 2 · article · 2020
- [Deleting Secret Data with Public Verifiability](../sources/AI%20infrastructure%20security/2026-10-16/Deleting%20Secret%20Data%20with%20Public%20Verifiability.md) · tier 2 · paper · 2016
- [Everything in its write place: Cloud storage abstraction with Object Store](../sources/AI%20infrastructure%20security/2026-10-16/Everything%20in%20its%20write%20place%20-%20Cloud%20storage%20abstraction%20with%20Object%20Store.md) · tier 2 · article · 2022
- [Evolution of Data Lifecycle Management at Uber](../sources/AI%20infrastructure%20security/2026-10-16/Evolution%20of%20Data%20Lifecycle%20Management%20at%20Uber.md) · tier 2 · article · 2023
- [In Search of Lost Data: A Study of Flash Sanitization Practices](../sources/AI%20infrastructure%20security/2026-10-17/In%20Search%20of%20Lost%20Data%20-%20Flash%20sanitization%20practices.md) · tier 2 · paper · 2025
- [McAfee Labs Threats Report — August 2015](../sources/AI%20infrastructure%20security/2026-10-17/McAfee%20Labs%20Threats%20Report%20August%202015%20-%20GPU%20malware.md) · tier 2 · report · 2015
- [Media Sanitization Practices During Product Return Process](../sources/AI%20infrastructure%20security/2026-10-17/Seagate%20-%20Media%20sanitization%20during%20product%20returns%202016.md) · tier 2 · report · 2016
- [Pentimento: Data Remanence in Cloud FPGAs](../sources/AI%20infrastructure%20security/2026-10-16/Pentimento%20-%20Data%20Remanence%20in%20Cloud%20FPGAs.md) · tier 2 · paper · 2024
- [Purging Compliance from Database Backups by Encryption](../sources/AI%20infrastructure%20security/2026-10-16/Purging%20Compliance%20from%20Database%20Backups%20by%20Encryption.md) · tier 2 · paper · 2022
- [Reliably Erasing Data From Flash-Based Solid State Drives](../sources/AI%20infrastructure%20security/2026-10-16/Reliably%20Erasing%20Data%20From%20Flash-Based%20Solid%20State%20Drives.md) · tier 2 · paper · 2011
- [Remembrance of data passed: a study of disk sanitization practices](../sources/AI%20infrastructure%20security/2026-10-17/Remembrance%20of%20Data%20Passed%20-%20Disk%20sanitization%20study%202003.md) · tier 2 · paper · 2003
- [Secure Deletion for a Versioning File System](../sources/AI%20infrastructure%20security/2026-10-16/Secure%20Deletion%20for%20a%20Versioning%20File%20System.md) · tier 2 · paper · 2005
- [Secure Memory Erasure in the Presence of Man-in-the-Middle Attackers](../sources/AI%20infrastructure%20security/2026-10-16/Secure%20Memory%20Erasure%20in%20the%20Presence%20of%20Man-in-the-Middle%20Attackers.md) · tier 2 · paper · 2019
- [Security Risks Due to Data Persistence in Cloud FPGA Platforms](../sources/AI%20infrastructure%20security/2026-10-16/Security%20Risks%20Due%20to%20Data%20Persistence%20in%20Cloud%20FPGA%20Platforms.md) · tier 2 · paper · 2024
- [Self-Encrypting Deception: Weaknesses in the Encryption of Solid State Drives](../sources/AI%20infrastructure%20security/2026-10-16/Self-Encrypting%20Deception%20-%20Weaknesses%20in%20the%20Encryption%20of%20Solid%20State%20Drives.md) · tier 2 · paper · 2019
- [Shredding Your Garbage: Reducing Data Lifetime Through Secure Deallocation](../sources/AI%20infrastructure%20security/2026-10-16/Shredding%20Your%20Garbage%20-%20Reducing%20Data%20Lifetime%20Through%20Secure%20Deallocation.md) · tier 2 · paper · 2005
- [The 2006 Analysis of Information Remaining on Disks Offered for Sale on the Second Hand Market](../sources/AI%20infrastructure%20security/2026-10-17/The%202006%20analysis%20of%20information%20remaining%20on%20second-hand%20disks.md) · tier 2 · paper · 2006
- [The 2008 Australian study of remnant data contained on 2nd hand hard disks: the saga continues](../sources/AI%20infrastructure%20security/2026-10-17/The%202008%20Australian%20study%20of%20remnant%20data%20on%20enterprise%20hard%20disks.md) · tier 2 · paper · 2008
- [The future of media sanitization at Google](../sources/AI%20infrastructure%20security/2026-10-17/The%20future%20of%20media%20sanitization%20at%20Google%202025.md) · tier 2 · post · 2025
- [Understanding Data Lifetime via Whole System Simulation](../sources/AI%20infrastructure%20security/2026-10-16/Understanding%20Data%20Lifetime%20via%20Whole%20System%20Simulation.md) · tier 2 · paper · 2004
- [Gracewipe: Secure and Verifiable Deletion under Coercion](../sources/AI%20infrastructure%20security/2026-10-19/Gracewipe%20-%20Secure%20and%20Verifiable%20Deletion%20under%20Coercion.md) · tier 2 · paper · 2015
- [Dell Software Accreditation Test Report: Extreme Protocol Solutions X Erase Enterprise Data Erasure V12](../sources/AI%20infrastructure%20security/2026-10-20/ADISA%20XErase%20V12%20-%20Sample%20Sanitization%20and%20Certification%20Boundaries.md) · tier 2 · report · 2018
- [TrueErase: Per-File Secure Deletion for the Storage Data Path](../sources/AI%20infrastructure%20security/2026-10-20/TrueErase%20-%20Controlled%20Storage%20Paths%20Are%20Not%20Global%20Copy%20Deletion.md) · tier 2 · paper · 2012
- [Locking the Vault: The Risks of Memory Data Residue](../sources/AI%20infrastructure%20security/2026-11-05/Memory%20Data%20Residue%20-%20Deletion%20and%20Measured%20Erasure%20Limits.md) · tier 2 · article · 2024
- [Failure to properly wipe or destroy computer servers results in unauthorized disclosure of personal information](../sources/AI%20infrastructure%20security/2026-11-05/Bow%20Valley%20Server%20Disposal%20-%20Assumed%20Wiping%20and%20Missing%20Verification.md) · tier 2 · webpage · 2013
