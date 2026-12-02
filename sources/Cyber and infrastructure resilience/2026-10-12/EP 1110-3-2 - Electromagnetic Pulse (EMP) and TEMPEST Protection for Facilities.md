---
type: source
kind: report
title: "EP 1110-3-2: Engineering and Design – Electromagnetic Pulse (EMP) and TEMPEST Protection for Facilities"
author: ["U.S. Army Corps of Engineers"]
issued: 1990-12-31
publisher: "U.S. Army Corps of Engineers"
link: "https://everyspec.com/ARMY/ARMY-General/EP_1110-3-2_1990_18942/"
report-number: "EP 1110-3-2"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# EP 1110-3-2: Electromagnetic Pulse (EMP) and TEMPEST Protection for Facilities (USACE, 1990)

**Provenance.** A U.S. Army Corps of Engineers engineering pamphlet: an unclassified design reference on EMP and TEMPEST protection for fixed ground facilities, assembled by the Construction Engineering Research Laboratory (CERL). It is listed as inactive on everyspec. I found it searching for HEMP hardness-maintenance and cost evidence. I read the OCR text of the everyspec scan (`https://everyspec.com/ARMY/ARMY-General/download.php?spec=EP_1110-3-2_1990.029318.pdf`): chapter 3 on shielded doors, chapter 5 on gaskets, chapter 7 on HM/HS, and chapter 12 on TEMPEST shielding costs. HM/HS means hardness maintenance and hardness surveillance. The OCR is uneven, so some quotes are rejoined from split lines. Where the OCR reads "RF1", "EM1" or "loo-decibel" I have written "RFI", "EMI" or "100-decibel"; the rest of the wording is as printed.

**Who is behind it.** Army engineers writing design guidance from 1970s–80s programme experience (e.g. SAFEGUARD). It is not a measurement study. Its claims about life-cycle shielding performance rest on what it calls "sparse" data.

## Facts

- Sources of degradation listed for hardened facilities: "Door gasket corrosion", "Seam corrosion", "Door gasket contamination", "Deformation of door or other penetration gaskets", "Shield corrosion that produces openings", "Loss of proper grounding connection", shield degradation from retrofitted penetrating conductors, "Failure of surge arrester or filter components", "Cracks in welded seams" and "Defects in disconnect switching" (§7-3b, pp. 7-2 to 7-3). Environmental drivers include "Normal aging", "Routine wear", "Changes in design configuration" and "Changes in equipment used or operated in the facility" (§7-3a). ^f1
- Doors: "Currently available gasket and fingerstock doors require regularly scheduled maintenance and/or replacement to maintain required shielding levels. The gaskets are relatively easily damaged and also require replacement" (ch. 3, p. 3-7). A specification guide requires door attenuation "at least 10dB higher than the facility because doors degrade quickly" (ch. 11, p. 11-10). ^f2
- Life-cycle shielding: modular shielded enclosures "will initially provide 100 decibels (nominal) performance. The sparse amount of data on life-cycle attenuation indicate the performance may quickly drop below the 100-decibel level, but (with the possible exception of the doors) should remain above the 50-decibel (nominal) requirement for many years with a program of reasonable maintenance" (§12-4c(2)). ^f3
- Cost anchor: modular shielded enclosures up to about 93 m² cost, "at 1985 price levels ... about $28/square foot (total shield surface area), or $90/square foot of floor area", including doors. Custom designs can raise the cost per unit area "as much as 40 percent" (§12-4c). "Shielding costs are approximately proportional to the shield surface area" (§12-4a). ^f4
- Maintenance tasks: preventive maintenance "may involve replacing RFI gaskets, applying cleaners and lubricants to gaskets, cleaning door surfaces that mate with gaskets, dismantling and cleaning seams of demountable shielded enclosures, replacing gaskets in equipment cabinets, replating critical surfaces by brush-electroplating, cleaning air-duct filters, and replacing RFI tape when necessary" (§7-6b(5), p. 7-9). ^f5
- Interval rule: "The maximum allowable time interval between maintenance events is based on the environment, susceptibility of the protective element, severity of element usage, wear, and all other factors related to degradation" (§7-6b(5)(a)). Some tests are event-triggered, e.g. "after a thunderstorm" (§7-7b). ^f6
- Precedent: the SAFEGUARD ABM maintenance programme tested doors, membranes, seams and penetrations "at 200 kilohertz using loop antennas and at 3 gigahertz using horn antennas. Data were compared with acceptance test data to show deterioration trends" (§7-7b(5)(b), p. 7-13). ^f7

## Views

- USACE: "a properly developed HM/HS/TSM plan can reduce facility life cycle costs". Hardness maintenance should be designed in, because "The choice of design can greatly impact HM/HS/TSM requirements" (§§7-5, 7-6). TSM means TEMPEST shielding maintenance. ^v1
- USACE: a single global shield "minimizes the number of interfaces that require protection; this reduces HM/HS/TSM activities" (§7-5a(2)). A waveguide entry tunnel is "attractive from a life-cycle cost standpoint" because its doors face less demanding maintenance (ch. 3). ^v2

## Summary

The pamphlet is the most concrete public engineering account of how HEMP and TEMPEST shielding decays and what keeping it costs. Doors and their gaskets or fingerstock are the weak point: they wear and corrode, are easily damaged, and must be maintained or replaced on a schedule. Specifications therefore require doors to start 10 dB better than the wall. Seams corrode, welds crack, grounds loosen, surge arresters and filters fail, and later modifications breach the barrier. On life-cycle performance, the Corps' reading of sparse data is sobering: enclosures that start at about 100 dB may soon fall below 100 dB, though with reasonable maintenance they can hold about 50 dB for many years.

The pamphlet gives a 1985 price anchor for modular shielded rooms (about $90 per square foot of floor area). It describes maintenance intervals as set case by case, by environment, use and experience, not by a universal rule. Later standards then capped re-verification at seven years ([[MIL-STD-188-125-1 - HEMP Protection for Ground-Based C4I Facilities - Part 1 Fixed Facilities]]).

## Key numbers

- Doors specified at least 10 dB above the facility requirement because they "degrade quickly" (p. 11-10).
- Modular enclosure, about 100 dB at start; above about 50 dB "for many years" with maintenance (§12-4c(2)).
- 1985 cost: about $28/ft² of shield surface, or $90/ft² of floor area; custom designs up to +40% (§12-4c).

## Methods and limits

- Design guidance from 1990, drawing on 1970s–80s programmes. The life-cycle attenuation data are not given.
- The cost figures are in 1985 dollars, cover modular TEMPEST-class enclosures, and exclude HM/HS running costs.
- OCR errors in the scan. Quotes were checked against the extracted text but not against page images.
