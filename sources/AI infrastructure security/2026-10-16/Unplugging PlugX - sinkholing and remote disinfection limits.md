---
type: "source"
kind: "post"
title: "Unplugging PlugX: Sinkholing the PlugX USB worm botnet"
author: ["Sekoia TDR Team"]
issued: "2024-04-25"
publisher: "Sekoia"
link: "https://www.sekoia.com/blog/unplugging-plugx-sinkholing-the-plugx-usb-worm-botnet"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Unplugging PlugX: Sinkholing the PlugX USB worm botnet

**Provenance.** Original operator reverse engineering, read through the technical, telemetry, deletion and limits sections of the fetched April 25 article. Same work previously at blog.sekoia.io/unplugging-plugx-sinkholing-the-plugx-usb-worm-botnet/; current byline is TDR Team. Later campaign feedback is a separate work.

**Who is behind it.** Sekoia researchers running the sinkhole and proposing disinfection. Technical access is strong, but this is a vendor evaluating its own design. Suggested geopolitical explanations in the article are speculation and are not used here.

## Facts

- **No stable host IDs.** "the PlugX C2 communications lack unique victim identifiers" (geographic-data caveats). Dynamic addressing can give one host several IPs. Article reports roughly 90–100,000 daily public IPs and over 2.5 million over six months; those are address observations. Original telemetry caveat as of April 25, 2024. ^f1
- **Sampling missed contacts.** Initial random request sampling "missed 25% of the compromised workstations"; later implementation admitted one request/minute per source IP and port (sinkhole architecture section). Original operator account as of April 25, 2024. This is an observation-pipeline limitation before the deletion campaign, not its cleanup failure rate. ^f2
- **Narrow deletion leaves a reservoir.** Native deletion works from the current directory and this variant contacts C2 only from the host: "not from the infected USB devices" (Reverse is the answer). Thus remote host cleanup leaves the removable-media copy. Original code-path finding as of April 25, 2024. ^f3
- **Intrusive alternative can affect access to legitimate files.** PlugX hides user files in a moved directory; simply removing its flash-drive component can remove easy access to those files. Proposed custom code would restore the directory layout, requiring a code "review by peers" before deployment (Removing or not removing PlugX from the flash drives). Original prospective design assessment as of April 25, 2024; not a reported deployed failure. ^f4

## Views

- Sekoia concludes a single global command cannot completely remove the worm, because air-gapped networks, dormant infected USB devices and partial participating-country coverage leave reservoirs (Limits of wild disinfection). It recommends endpoint detection and removable-device controls; no quantified confidence. ^v1

## Summary

Sinkholing and host deletion solve different problems. Taking over the hard-coded C2 address displaced criminal control and made infection beacons visible; native removal could then disable a connecting host's copy. The researchers describe both how to send the short native command and why extending cleanup to attached USB media would require additional, more intrusive code.

The address data are useful for finding affected networks, not estimating a unique-host infection total. The article explicitly lacks unique victim identifiers and documents dynamic IPs and request-sampling losses. A cleanup percentage based on its cumulative 2.5 million public addresses would therefore be unsound.

The host-only mechanism has a concrete scope boundary: it cannot reach an unplugged USB drive or an air-gapped machine. Custom flash-drive cleanup also introduces a dependency on preserving or restoring the legitimate directory tree, because the worm has hidden the owner's files. These limits show why a low-impact intervention may deliberately stop short of complete eradication. The December campaign account later confirms that participants chose the native method. This April work is a design and telemetry account; it contains no postdeployment confirmed-clean tally, independent legitimate-service audit or quantified collateral-harm rate.

## Key numbers

- Roughly 90–100,000 unique public IPs/day; over 2.5 million in six months (^f1).
- Initial sampling missed 25% under the authors' observation method; replacement throttle one request/minute/source IP+port (^f2).
- No unique-machine denominator or cleanup numerator.

## Methods and limits

Reverse engineering and sinkhole telemetry for one variant. Code behavior, sampled address observations and future disinfection proposals are different evidence types. No table-derived numbers used; no endpoint execution performed in this reading.
