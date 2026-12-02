---
type: source
kind: paper
title: "Using data from connected thermostats to track large power outages in the United States"
author: ["Meier, Alan","Ueno, Tsuyoshi","Pritoni, Marco"]
issued: 2019-12
publisher: "Applied Energy"
link: "https://doi.org/10.1016/j.apenergy.2019.113940"
doi: "10.1016/j.apenergy.2019.113940"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Using data from connected thermostats to track large power outages in the United States

**Provenance.** Recovered from prompt 64; original LBNL [April2019 author manuscript](https://eta-publications.lbl.gov/sites/default/files/meier_et_al_tracking_power_outages_v5.pdf) read, especially §§2,3,6.2. DOI bib matches December 2019 journal issue. No artifacts executed.

**Who is behind it.** LBNL/academic energy researchers; DOE GMLC support, CRIEPI support for Ueno and ecobee-donated data acknowledged. Volunteer thermostat sample.

## Facts

- Florida extrapolation uses "1,204 DYD thermostats" (§6.2,p13). As of 2017 Irma data; original sample, not a meter census. ^f1
- "The accuracy of this sensor network has not been compared with ground truth." (§6.2,p13). Same manuscript; original explicit validation limit. ^f2

## Views

- Authors regard networked devices as a complementary outage sensor, while acknowledging false disconnections and extrapolation uncertainty. ^v1

## Summary

Missing thermostat messages proxy power loss. The paper studies nine major 2015–17 events and extrapolates county household impacts. Internet failure or disconnected equipment can mimic outage; volunteer-home selection and sparse counties limit inference. A Florida PSC aggregate comparison is a reality check, not matched utility-meter validation. Individual devices provide finer histories than county totals but do not establish national customer-duration tails.

## Key numbers

Florida 1,204 thermostats (§6.2,p13; ^f1).

## Methods and limits

Observational proxy sensing and extrapolation; no continuous national household census.
