---
type: source
kind: report
title: "Take the lights-out — Implant.ARM.iLOBleed.a: The first rootkit discovered infecting HP iLO firmware"
author: ["Amnpardaz Software Company"]
issued: 2021-12
publisher: "Amnpardaz Software Company"
link: "https://threats.amnpardaz.com/en/wp-content/uploads/sites/5/2021/12/Implant.ARM_.iLOBleed.a-en.pdf"
archived: "https://web.archive.org/web/20220127135831id_/https://threats.amnpardaz.com/en/wp-content/uploads/sites/5/2021/12/Implant.ARM_.iLOBleed.a-en.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Take the lights-out — Implant.ARM.iLOBleed.a: The first rootkit discovered infecting HP iLO firmware

**Provenance.** Original 27-page discoverer report, December 2021; abstract, detection, dumping, update-interception and conclusion passages read. Origin failed TLS validation; read the existing January 27, 2022 Wayback capture. Found through the named incident.

**Who is behind it.** Security vendor Amnpardaz both discovered the implant and developed Padvish scanning tools. APT characterization is an assessment, not identified attacker proof.

## Facts
- The implant faked successful firmware updating, "although in fact no upgrade has been performed." (§4, p.13). As of December 2021; original reverse engineering. Displayed versions/logs therefore were not independent evidence of repair. ^f1
- Investigators captured firmware for comparison with the "original firmware versions" (§4.2, p.14); HPE's write-only update utility had not supplied a reading path (§4.1, pp.13–14). As of December 2021; original investigation. ^f2
- Discovery occurred while attackers were repeatedly wiping disks: "repeatedly perform the data destruction" (§4, p.13). As of December 2021; original account, which does not establish the first investigative trigger. ^f3

## Views
- Amnpardaz recommends isolation, updates, downgrade controls where supported, and periodic firmware inspection (§5.1, p.26); these are preventive measures, not a published post-infection repair procedure. Confidence unquantified. ^v1

## Summary
The report demonstrates a compromised management controller defeating its normal upgrade channel. Its visible old-interface/new-version mismatch is an indicator, not durable assurance.

## Key numbers
- Infected base version 2.30; fake displayed 2.55 (§2.2, pp.4–5). These are version numbers, not recovery measurements.

## Methods and limits
Captured-versus-vendor firmware comparison and reverse engineering. No named victim, successful reflash, board replacement, verified-clean endpoint, repair time or cost is supplied. Later tooling: [[Padvish iLO Scanner - physical access and whitelist limits]].

## Additional reading — 2026-10-19 — codex-1 — gpt-6

**Provenance.** Re-read the original report through its existing January 27, 2022 Wayback capture, specifically printed pp.3–4 and the malware-discovery discussion on p.13. Origin still failed TLS validation. This addition addresses evidence of field exploitation and distinguishes the discovery window from a precise intrusion date.

### Facts

- The discoverer dates its findings to "Since 2020" and reports "a complete wipe of the server disks" (printed p.4, Key Points). As of December 2021; original Amnpardaz incident/implant analysis. This establishes a reported real-world implant and destructive capability, without a victim count, named data centre or AI-cluster identification. ^c1-20261019-f1

- Root-level access to a vulnerable host may communicate with iLO "without needing any further authentication" (printed p.3, Key Points). As of December 2021; original researcher explanation of a possible entry route, not an established initial-access mechanism for the observed incidents. ^c1-20261019-f2

### Views and limits

- Amnpardaz treats firmware inspection and protection as necessary because ordinary OS tools and apparent update success can miss this implant. The report does not identify a particular exploited CVE, a first intrusion day or a dated vendor repair that demonstrably removed the implant. Existing recovery caveats above remain material. ^c1-20261019-v1

### Relevance

This is a stronger malicious-implant case than a laboratory proof of concept or an exposed login page. Compare the separate 2025 MegaRAC KEV confirmation and the limited 2026 ransom-page observation in [[Lava BMC exposure study - May 2026 scan and incident limits]].
