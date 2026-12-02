---
type: source
kind: webpage
title: "Incident de sécurité ciblant les contrôleurs à distance des installations de réfrigération"
author: ["CERT-FR","Agence nationale de la sécurité des systèmes d’information"]
issued: 2026-10-12
publisher: "ANSSI / CERT-FR"
link: "https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-012/"
accessed: 2026-10-18
license: "Licence Ouverte / Open Licence Etalab 2.0 (site content)"
report-number: "CERTFR-2026-ALE-012"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident de sécurité ciblant les contrôleurs à distance des installations de réfrigération

**Provenance.** Read the complete official alert, last updated 16 October 2026, including its version history and site licence. Original ssi.gouv.fr address redirects to the canonical cyber.gouv.fr URL. Found by checking recent European exposed-controller incidents. Full text: Refrigeration controller compromises - CERT-FR October 2026 - Full text.

**Who is behind it.** France's government CERT within ANSSI. Direct incident awareness, but this alert provides mitigations without publishing incident telemetry, victim counts or attribution.

## Facts

- CERT-FR reports "de nombreuses compromissions" of remote refrigeration controllers: Danfoss AK-SM/AK-SC, Copeland XWEB and Dixell XWEB (Résumé; Systèmes affectés). As of 16 October 2026; original government observation of compromises, not a count of supermarkets or verified physical damage. ^f1
- Version history separates initial publication on 12 October, added equipment on 13 October and revised recommendations on 16 October 2026 ("Version initiale"; "Ajout d'autres équipements ciblés"; "Mise à jour des recommandations"). Original document dates, not exact intrusion dates. ^f2

## Views

- CERT-FR recommends removing internet exposure, checking the complete configuration including defrost schedules, restoring access only through secure VPN/protected networks, and applying vendor hardening. Reset alone is insufficient for exposed end-of-life equipment without fixes (Solutions). ^v1
- It assesses attack campaigns are probably continuing; keeping unpatched end-of-life equipment exposed creates a very high likelihood of compromise (warning paragraph). This is an agency risk assessment, not a measured reinfection probability. ^v2

## Summary

The alert confirms multiple refrigeration-controller compromises in the October 2026 European incident wave. It names four product families but supplies no store list, country-by-country denominator, measured food losses, fires or customer consequences. It also supplies no actor or motive attribution. It belongs as an adjacent exposed-OT case whose compromise is officially confirmed; it should not be counted as a pro-Russian hacktivist operation on this source alone.

The response advice distinguishes equipment believed uncompromised from compromised equipment. Both require removal of direct public access and controlled restoration of access. For compromised units it recommends restarting the Danfoss unit or factory reset, then reconfiguration and vendor hardening. It warns that factory reset removes persistence from the current compromise while leaving unsupported exposed equipment vulnerable to another attack.

The version history is material: the alert broadened beyond Danfoss on 13 October and changed recommendations again on 16 October. Neither update date establishes a new attack day or a separate campaign.

## Key numbers

- Initial alert 12 October; scope update 13 October; recommendation update 16 October 2026 (f2).
- Four affected product families; no confirmed victim or physical-effect count.

## Methods and limits

Government incident awareness, no public case-level evidence or attribution. Defrost checks are prescribed mitigations, not proof of the exact changes at every victim.
