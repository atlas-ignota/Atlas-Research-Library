---
type: source
kind: report
title: "Attacks on multiple HPC sites"
author: ["EGI CSIRT"]
issued: 2020-05-18
publisher: "EGI CSIRT"
link: "https://csirt.egi.eu/attacks-on-multiple-hpc-sites/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Attacks on multiple HPC sites

**Provenance.** Primary coordinating-CSIRT account; parent read incident separation and mining summary. Issued records the page's explicit last-update date, May 18, 2020. The page is currently marked TLP:WHITE, although it explains the earlier restricted link became public.

**Who is behind it.** EGI's incident-response team coordinating academic partners. Preliminary cross-site reports with explicitly uncertain relationships between incidents; no fully published forensic histories.

## Facts

- The page covers “TWO security incidents” that may be unrelated (introduction): EGI20200421 concerns CPU mining through compromised SSH credentials; EGI2020512 has a different, uncertain purpose. Original May 2020 coordination account. ^f1
- One observed miner was scheduled to “operate only during night times to avoid detection” (first incident, Key points). Original reported configuration, not a measured detection delay. ^f2

## Views

- EGI treats hidden mining, proxy roles and credential hopping as a coordinated response problem (first incident summary). Attribution and links remain provisional. ^v1
