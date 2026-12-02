---
type: "source"
kind: "report"
title: "Telephony Denial of Service Attacks: Lessons Learned from a Public Safety Answering Point"
author: ["Cybersecurity and Infrastructure Security Agency","SAFECOM"]
issued: "2022"
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/sites/default/files/2024-09/24_0828_s-n_tdos_attacks_lessons_learned_from_PSAP_2022_final_508C.pdf"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency call abuse, automated threats and TDoS"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Telephony Denial of Service Attacks: Lessons Learned from a Public Safety Answering Point

**Provenance.** Read complete three-page agency case study (downloads/3e9d1860a20a0b3d.txt). Footer says As of 2022; the 2024 upload path is not the issue date.

**Who is behind it.** CISA/SAFECOM recount an unnamed PSAP's experience; operator identity, logs and vendor are withheld. Foreign-actor attribution is explicitly a belief.

**As-of basis.** Unless an observation date is specified, the following describes the source as published or reaffirmed on 2022.

## Facts

- Daily attacks during 2020–2021 affected "ten-digit non-emergency lines" (Background, p.1). Original anonymized case as of 2022; it does not document a 911-trunk outage. ^f1
- Attacks occurred "upwards of 12 times per day" and involved "sometimes up to six personnel" (Impacts, p.1). Attackers conferenced staff together; ambiguous audio kept telecommunicators questioning and listening. These are burden counts, not missed-emergency totals. ^f2
- The PSAP installed screening before its call-handling equipment; matched calls were prevented "from being passed into the call handling system" (Response, p.2). Original implemented mitigation, as of 2022; no before/after effectiveness rate. ^f3

## Views

- CISA recommends nuisance-call procedures, provider coordination, mutual-aid arrangements, records and screening that includes administrative lines (Lessons Learned, pp.2–3). ^v1

## Summary

The attacker consumed human attention without needing a convincing completed emergency story: ringing, recordings and indistinct apparent speech encouraged staff to remain engaged. Hearing colleagues revealed conferencing abuse. Pattern-based screening was implemented, but provider enquiries could not trace the calls. No AI or cloned voice is established, and none is necessary for this observed resource drain.

## Methods and limits

Single anonymous operator retrospective. No total call-attempt series, false-positive measure, missed-911 count or duration of complete service loss.
