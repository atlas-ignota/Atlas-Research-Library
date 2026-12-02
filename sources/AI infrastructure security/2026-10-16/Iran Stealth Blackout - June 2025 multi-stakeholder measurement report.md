---
type: source
kind: report
title: "Iran's 'Stealth Blackout': A Multi-stakeholder Analysis of the June 2025 Internet Shutdown"
author: ["Miaan Group","ASL19","IODA"]
issued: 2025
publisher: "Miaan Group"
link: "https://miaan.org/wp-content/uploads/2025/10/Irans-Stealth-Blackout-Report.pdf"
license: "CC BY-NC-SA 2.5"
accessed: 2026-10-16
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Iran's 'Stealth Blackout': A Multi-stakeholder Analysis of the June 2025 Internet Shutdown

**Provenance.** Read chronology, circumvention and technical-evolution sections of the 2025 report; fetched PDF verified as the document. Found via Cloudflare/IODA references. Contributors include Kentik, Cloudflare, OONI, Tor, Lantern, eQualitie, Psiphon and Deutsche Welle. Other publication/crosspost: Filterwatch's October 2025 release; one work, one note.

**Who is behind it.** Iran digital-rights organizations, measurement researchers and circumvention providers. Providers contribute original telemetry but also advocate investment in their tools. National synthesis and causal explanations are not uniformly reproduced from public raw data.

## Facts
- June 18 HTTP traffic fell near zero around 12:00 UTC, while IODA's infrastructure drop began around 12:50; authors summarize approximately 90% loss and 3–10% residual international traffic (§III, p.10). Original collaborator telemetry/synthesis for June 2025; one shared denominator is not supplied for these combined percentages. Source wording: "plummeted by about 90%". ^f1
- First recovery June 21 02:00 UTC was driven particularly by TCI AS58224 and Rasana AS31549; mobile networks recovered later. Expected aggregate traffic returned June 25 (§III, p.12). Kentik/Cloudflare measurements, not proof that every application recovered. Source wording: "02:00 UTC". ^f2
- Report says Psiphon enabled "nearly 1.5 million Iranians" and transferred over 330 TB at the shutdown's height (§IV, p.13). Provider telemetry; Figures 4.1–4.2 are daily bytes/users, not simultaneous users or a whole-event cumulative total. The plotted values were not independently digitized. ^f3
- Lantern throughput per device fell 0.24 GB June 12 to 0.01 GB June 20; end-June traffic reached about 65% of pre-shutdown volume (§IV, p.15). Provider telemetry, distinct from Psiphon's unit. Source wording: "0.24 GB". ^f4
- Ceno check-ins persisted June 18–21, including paths identified as Aria Shatel, Hetzner and ASLine; they demonstrate application reachability, not a national surviving-user fraction (§IV, p.20). Original eQualitie observations; foreign hosting/bridges complicate geographic interpretation. Source wording: "some connectivity persisted". ^f5

## Views
- Authors describe residual traffic as "likely limited to essential services" (p.10); membership and state purpose are hypotheses, not measured whitelist inventories. ^v1
- Report interprets enforcement as centralized border filtering plus protocol/DNS controls (§VI). Compare [[Iran 2025 phased shutdown - Cui et al WWW 2026]]: asynchronous service measurements support a distributed enforcement layer. Central authority and implementation topology are separate claims. ^v2

## Summary
The report's strongest contribution is pairing national outage signals with what circumvention services actually delivered. A country can show a vast aggregate decline while some users continue reaching outside services. Conversely, successful tool connections can deliver very little data. Timing also varies by endpoint: the first June 21 rebound preceded expected national traffic by several days, and restoration of national volume did not imply all VPNs recovered.

Psiphon, Lantern, BeePass, Tor and Ceno report different metrics; their charts cannot be combined into a census of surviving Iranians. BeePass reached roughly half its previous usage by June 25, while few users could reach Tor bridges during the June 18 blackout (§IV, pp.19,22). Assertions that the shutdown eliminated circumvention should be read against those original provider accounts.

## Key numbers
- National synthesis approximately 90% loss, without a single published combined estimator (f1).
- Psiphon daily-scale figures and Lantern per-device volume have different units (f3–f4).

## Methods and limits
Multiple outside signals plus provider telemetry, with limited visibility inside the NIN. Essential-service and mechanism claims are partly inferred. Chapter III prints TCI as AS58244 once; the recovery passage uses AS58224. The note preserves the confirmed latter identifier rather than propagating the apparent typo.
