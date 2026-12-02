---
type: source
kind: paper
title: "Experimental Comparative Analysis of Electromechanical, Static and Microprocessor Relay Protection Technologies"
author: ["Milovanović, Miloš J.", "Radosavljević, Jordan N.", "Perović, Bojan D."]
issued: 2026-06-03
publisher: "ICCK Transactions on Electric Power Networks and Systems"
link: "http://dx.doi.org/10.62762/TEPNS.2026.788018"
doi: "10.62762/tepns.2026.788018"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://www.icck.org/filebob/uploads/storage/TEPNS_m3673Q7mrcZaF3JT9.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Experimental Comparative Analysis of Electromechanical, Static and Microprocessor Relay Protection Technologies

**Provenance.** Publisher article and [ten-page PDF](https://www.icck.org/article/epdf/tepns/6195), §§2–4 and Tables 1–6 read. Found through direct technology-comparison searches. No bibliography/retraction tool available to this Codex lane.

**Who is behind it.** University of Pristina in Kosovska Mitrovica researchers, Serbian ministry funding. Milovanović was a journal associate editor; the publisher states another editor independently handled this submission. Newly published laboratory case study, not long-term utility surveillance.

## Facts
- Tests use IR-2 + CR-2, INO 240A and SIPROTEC 7SJ62; measurements were "repeated three times" (§2.2, p. 82). Original 2026 bench study. It tests one representative device per category (§4, p. 87), under stable laboratory conditions. ^f1
- Pickup deviations reach 2.8% EM, below 1.5% static and about 1% digital; dropout ratios are 0.83–0.88, 0.90–0.92 and about 0.94 (Table 6, p. 86). Exact heading: "Dropout ratio". Original measurements, 2026. ^f2

## Views
- Authors favor digital accuracy and repeatability but call these results a "comparative experimental case-study" (§4, p. 87). No field failure probability or age-controlled population comparison; steady-state tests omit harmonics and dynamic network behavior. ^v1

## Summary

Milovanović, Radosavljević and Perović compare three generations of protective relays using secondary injection under stable laboratory conditions. Their electromechanical scheme combines IR-2 current-operated elements with a CR-2 time delay; the other devices are an INO 240A static relay and a SIPROTEC 7SJ62 microprocessor relay. The experiment measures pickup, dropout, operating times and repeatability across settings using repeated measurements and two test instruments.

The digital device has the smallest pickup deviation, low hysteresis and fast response in this comparison. The static device improves timing and dropout stability relative to the electromechanical equipment, while the mechanical time-delay element produces larger deviations. All three are described as functionally adequate when correctly configured and maintained.

The authors restrict inference to a comparative case study using one representative device per category. There is no installed-fleet exposure, failure-rate surveillance or age-controlled lifetime comparison. The stable, steady-state experiment omits harmonics, changing topology and other dynamic operating conditions. Its bench measurements cannot determine annual misoperation probabilities, cybersecurity exposure or resilience to repeated out-of-phase switching.

## Key numbers

- Three repetitions per operating condition (§2.2, p.82; ^f1).
- Pickup deviations and dropout ratios: Table 6, p.86; ^f2.

## Methods and limits

Secondary injection with SIR-2/HZJB-1200; timing runs from current injection to output-contact activation, not communications latency. One representative device per category, stable ambient/supply conditions, and no harmonic or dynamic-network testing (§4, p.87). Pickup and timing tolerances are not annual failure probabilities.

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.
