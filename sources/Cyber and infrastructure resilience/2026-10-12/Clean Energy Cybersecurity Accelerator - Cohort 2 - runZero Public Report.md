---
type: source
kind: report
title: "Clean Energy Cybersecurity Accelerator: Cohort 2 - runZero Public Report"
author: ["Amoresano, Katherine", "Balamurugan, Sivasathya Pradha", "Blair, Nicholas", "Christensen, Dane", "Guerra, Jennifer", "Hasandka, Adarsh", "Howard, Brian", "Koul, Neil", "Neely, Chelsea", "Pailing, Courtney", "Urlaub, Nik", "Wallace, Anthony", "Williams, Gareth"]
issued: 2024-07-22
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/2406871"
doi: "10.2172/2406871"
report-number: "NREL/TP-5T00-89105"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Clean Energy Cybersecurity Accelerator: Cohort 2 - runZero Public Report

**Provenance.** Read executive summary, §§3.3–4 and Appendices A.3–B.2.4/C.1 in the [vendor-hosted original report](https://www.runzero.com/uploads/documents/reports/nrel/clean-energy-cybersecurity-accelerator-cohort-2.pdf); laboratory repository verified metadata. Codex cannot run `bib` or `fetch-source`. On 2026-10-12 the full-text pass read the whole 72-page OSTI PDF (printed page numbers) and checked f1–f5, v1, the key numbers and the methods line against it; all match, except that f3's location was widened from p.21 to pp.21–22 because the missed quiet assets, switches and sampling-point traffic are described across both pages. It added f6–f9, v2 and fuller Summary, Key numbers and Methods and limits. bib (via the DOI) set issued to 2024-07-22 and publisher to OSTI; bib's author list also included NREL, two DOE offices, Berkshire Hathaway Energy and Duke Energy, but OSTI's own record lists these as research and sponsoring organisations, so they were not added as authors. The PDF's unnumbered last page is an unfilled report template that carries "OFFICIAL USE ONLY" next to placeholder text ("INSERT REPORT TITLE HERE"); this was treated as a template artefact, because the cover reads "CESER PUBLIC REPORTS" and OSTI distributes the full text publicly. Full text: Clean Energy Cybersecurity Accelerator - Cohort 2 - runZero Public Report - Full text.

**Who is behind it.** NREL technical assessment; DOE and utilities Berkshire Hathaway Energy/Duke Energy supported it. Accelerator promotes adoption; runZero supplied the evaluated product.

## Facts
- Active discovery found all IP-addressable assets: "all IP-addressable assets" (§4, p.26). July 2024; original experiment. ^f1
- Tests recorded "no adverse effects" (§4, p.26). Same date; original observations using second-by-second ICMP and five-second SCADA polling (A.4), not electrical-output timing. ^f2
- Passive testing used "30 minutes" (§3.3, pp.21–22); quiet assets, switches and traffic outside sampling points were missed. Same date; original comparison. ^f3
- Added traffic was "170 kB to 1,200 kB" per active host; time approximately 2–9 seconds/host (§4, p.26). July 2024; original measurements. ^f4
- Scale test used "3,948" emulated AMI devices without baseline process traffic (§3.4, p.24/B.2.4, p.33). July 2024; original setup. ^f5
- Scenario 1 active scans of the 33-device environment averaged "181 seconds" (conservative, SD 7), "224 seconds" (default, SD 3) and "286 seconds" (in-depth, SD 5) (§3.1.1 p.8; §3.1.2 p.11; §3.1.3 p.14); "Each test was run five times" (§3, p.7). Original measurements. ^f6
- Every active profile identified 30 of 33 devices, missing only the serial SEL 311C, 321 and 501 "connected via serial behind a RTU" (§3.1.1, p.8); hostnames were found for 21–24, OS for 24 and OS version for 20 of 33 (Tables 3, 6, 9, pp.9–15). Original results. ^f7
- Passive sampling identified 23 of 33 devices, with OS for 1 and OS version for 0 (Table 15, p.23), and listed one substation firewall "as three different assets" (§3.3, p.22). Original results. ^f8
- In the change scenario runZero "successfully identified each of the four changes" (a rogue Raspberry Pi, a newly connected printer, an IP change and a MAC change) and alerted on new devices (§3.2, pp.16–18); at meter scale Scan A took "8,202 seconds" and traffic was "approximately 170 kB for each device identified" (§3.4, pp.24–25). Original results. ^f9

## Views
- CECA supports active discovery while explicitly limiting generalization to tested devices/protocols (§4). No failure probability supplied. ^v1
- The authors argue that "This conclusion should reduce exclusive reliance on passive collection methods by addressing concerns about active scanning disrupting operations" (§4, p.26), and the executive summary says that in this environment "active scanning proved "safe,"" (p.x). Authors' judgment from a single-product lab evaluation; no failure-rate estimate. ^v2

## Summary
Configured active probing improved this inventory without observed disruption. The passive comparison is placement-dependent. Serial assets remained unresolved. This supports feasibility, not universal safety or a new-scanner business case.

NREL's CECA team tested runZero, a commercial asset-inventory product, on the ARIES cyber range. The test environment was a small utility: a virtual control center plus physical SEL relays and RTACs, an SMA inverter and an ELM battery system in a substation and a PV plant, 33 devices across five subnets. A separate run used 3,948 emulated smart meters on one flat /20 network. Three active profiles (conservative, default and in-depth OT) each found every IP-addressable device but missed three serial relays behind an RTU. Hostname, OS and OS version were recovered for roughly two-thirds of devices; SEL relays and the substation workstation were the weakest. A full scan of the environment took three to five minutes. Monitoring by one-second ICMP polling and five-second SCADA register reads showed no effect on devices or processes in any active run. That included an in-depth profile that deliberately reused the SCADA master's DNP3 address.

A change-detection run found a rogue Raspberry Pi, a newly connected printer, an IP change and a MAC change, and raised alerts. Passive sampling ran for 30 minutes from firewall mirror ports. It found 23 of 33 devices but almost no OS data. It missed quiet devices, switches and traffic that never crossed a sampling point, and it split one firewall into three assets. At meter scale a default scan took about 2 hours 17 minutes and added about 170 kB per device.

The useful results are a documented, repeatable test harness and a negative finding (no observed disruption) on real protection-relay hardware. That finding counters the common assumption that any active scanning is unsafe in OT. The limits matter. This was one product, configured using the vendor's own OT playbook, on a lab range with a handful of device models. The tests were short, and the outcome monitoring was too coarse to detect sub-second control-cycle effects. Utilities and DOE sponsored the evaluation to speed adoption, and the vendor also hosts the report.

## Key numbers
- §4 p.26: 170–1,200 kB and approximately 2–9 seconds per active host.
- §3.4 p.24/B.2.4 p.33: 3,948 AMI endpoints were containers, without baseline process traffic.
- §3.1 pp.8–14: Scenario 1 averages 181 s (SD 7), 224 s (SD 3) and 286 s (SD 5); five runs per test (p.7) (f6).
- Tables 3/6/9, pp.9–15: 30 of 33 devices identified actively; hostname 21–24, OS 24, OS version 20 (f7).
- Table 15 p.23: passive 23 of 33 identified; OS 1, OS version 0 (f8).
- §3.4 pp.24–25: Scan A 8,202 s, Scan B 8,152 s; about 170 kB per device; Table 17 average subnet traffic 674,916 kB (Scan A, 3,950 hosts) (f9).

## Methods and limits
Mixed hardware/virtual range; runZero 4.0.240301.0. Monitoring cannot exclude finer control-cycle perturbations.

Testbed of 33 devices (13 OT) across five subnets, plus 3,948 containerised meters with no baseline traffic. The disruption judgment rests on ICMP polling every second and SCADA register polling every 5 seconds, with SCADA logs checked for failed reads (A.4, pp.31–32). Relay timing and protection performance were not measured. The §4 per-host traffic range looks like an environment-wide average. Scenario 1.A subnet totals in Table 4 (p.10) sum to 38,553 kB for 33 devices, about 1,170 kB each (Library calculation). The control-center Explorer alone added 27,620 kB for 7 hosts, so per-subnet load varies widely. Scenario labels were reordered between testing and reporting (fn 15, p.35). The starting scan for Scenario 2 is given as 1C (fn 9, p.16) but as 1A (D.1.2, p.48). B.2.4 says 27 VMs with 150 containers "totaling exactly 3,948", which does not multiply out. The checkmarks in Table 1 and Table 15 could not be fully recovered from the PDF text layer, so only Table 15's printed totals are used. The library full text leaves out the scan profiles and scripts in Appendices C–D as scanner configuration.
