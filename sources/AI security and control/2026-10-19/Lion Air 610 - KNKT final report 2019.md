---
type: "source"
kind: "report"
title: "Aircraft Accident Investigation Report: PT. Lion Mentari Airlines, Boeing 737-8 (MAX); PK-LQP, Tanjung Karawang, West Java, Republic of Indonesia, 29 October 2018"
author: ["Komite Nasional Keselamatan Transportasi"]
issued: "2019"
publisher: "Komite Nasional Keselamatan Transportasi, Republic of Indonesia"
link: "https://knkt.go.id/Repo/Files/Laporan/Penerbangan/2018/KNKT.18.10.33.04-Final-Report.pdf"
report-number: "KNKT.18.10.35.04"
accessed: "2026-10-19"
license: "Report expressly encourages copying or reprinting with KNKT acknowledgement"
tier: 1
areas: ["AI security and control"]
topics: ["737 MAX MCAS override and recovery evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Aircraft Accident Investigation Report: PT. Lion Mentari Airlines, Boeing 737-8 (MAX); PK-LQP, Tanjung Karawang, West Java, Republic of Indonesia, 29 October 2018

**Provenance.** Indonesian occurrence-state final safety investigation, found through official KNKT searches and citations in JATR/House materials. Read the accident chronology, system description, crew-information and MCAS analyses, conclusions and reproduction notice. The publication page says October 2019; no day is assigned here. The URL's report number differs from the cover. Lion Air 610 - KNKT final report 2019 - Full text.

**Who is behind it.** KNKT conducted an Annex 13 safety investigation with international accredited participants and technical advisers, using recorders, interviews, maintenance evidence, certification materials and simulator work. Its publication notice explicitly disclaims blame/liability determination. Some engineering descriptions and simulator work came from Boeing; these are inputs to the investigation, not an independent randomized recovery trial.

## Facts

- Original MCAS used one sensor: "The MCAS software uses input from a single AOA sensor only" (§2.5.1.3, p.195). As reconstructed October 2019; original investigation finding. Two installed sensors did not mean both were checked by active MCAS. ^f1
- Each activation could be interrupted: "the stabilizer inputs could be stopped or reversed by the pilots using their yoke-mounted electric stabilizer trim switches" (§1.6.5.4, p.49). The same passage says this reset MCAS after a five-second delay; persistent erroneous high AOA could cause another command. As reconstructed 2019; original system description. ^f2
- Pulling the column aft did not cut out active MCAS: the switching module was modified "to inhibit the aft column cutout switch while MCAS is active" (p.50). As reconstructed 2019; original system description. This is separate from the pedestal STAB TRIM CUTOUT switches. ^f3
- Pedestal cutout removed both sources of powered trim: "neither main electric trim nor automatic trim can move the stabilizer" when either switch is at CUTOUT (p.48). Manual trim wheels remained available (p.47). As reconstructed 2019; original system description. ^f4
- Authority expanded: the original design permitted "0.6° of stabilizer movement" and was increased to "2.5°" for low-speed/high-AOA operation (§2.5.1.5, p.198). As reconstructed 2019; original investigation analysis of design history. These are stabilizer-travel angles, not airplane pitch attitudes. ^f5
- "No information about MCAS was given in the flight crew manuals" and it was absent from training (p.181). The runaway response was nevertheless "a trained flight crew memory item in 737-NG" that was not reintroduced in transition training (p.191). As reconstructed 2019; original findings. Omitted MCAS information is not evidence that cutout switches or the established runaway procedure were secret. ^f6
- The failure pattern differed from the familiar cue: "erroneous MCAS activation does not look like a typical stabilizer runaway" (p.197). Commands were bounded, interruptible and repeated after a pause. As reconstructed 2019; investigator characterization explaining recognition difficulty, not a claim that no recovery control existed. ^f7

### Chronology: distinct endpoints

- First automatic nose-down activation began "At 23:22:33 UTC" with flaps fully retracted and lasted about ten seconds (p.21); the recorder analysis identifies the early flaps-up commands as MCAS (p.78). Electric nose-up trim followed at 23:22:44 for five seconds (p.21). Original recorder reconstruction. Events below are October 28 UTC, October 29 local; the report states "The Local Time (LT) is UTC +7 hours" (p.19, note 3). ^f8
- Control transferred late in the sequence: Captain requested takeover at 23:30:48; FO replied "I have control" at 23:30:54 (p.26). As reconstructed 2019; original CVR/FDR chronology, separate from first activation or the final descent. ^f9
- Final deterioration: at 23:31:27 an eight-second MCAS input brought trim to 1.3 units; at 23:31:33 the FO reported descent, with approximately 1,920 feet/minute recorded; at 23:31:46 descent exceeded "10,000 feet/minute" (p.27). Original recorder reconstruction. The earlier descent at 23:22:45 was followed by continued controlled flight and is not the start of one uninterrupted final dive. ^f10
- Recording endpoints differ: "the DFDR stopped recording at 23:31:54 UTC and the CVR stopped recording 1 second later" (p.27). Original investigation chronology. First activation to DFDR end is **9 minutes 21 seconds**, and to CVR end **9 minutes 22 seconds**, calculated from ^f8. First activation to the 23:31:33 final-descent report is **9 minutes**. These are derived intervals, not a demonstrated recoverable window, an exact impact time or a uniquely identified instant of loss of control. Radar disappearance at 23:32:20 is yet another endpoint (p.27). ^f11
- On the preceding flight LNI043, crews used cutout "around 3 minutes and 40 seconds after 12 MCAS activations" (p.199). Its maintenance report omitted stick-shaker activation and the runaway/cutout response (contributing factor 8, p.215). As reconstructed 2019; original preceding-flight investigation. This was a different crew and a different successful outcome. ^f12

## Views

- KNKT lists nine contributing factors in chronological order, rather than ranking a single cause (p.215). They encompass assumptions, single-sensor dependence, missing MCAS information, AOA alert functionality, sensor repair/installation, prior-flight reporting and crew/workload factors. This is the investigation's causal assessment. ^v1
- KNKT argues "The aircraft design should not have allowed this situation" (p.197), reasoning from accumulated mistrim and excessive forces when crews did not respond exactly as assumed. It also describes alternative responses on p.194, including sufficiently long electric counter-trim and cutout/manual trim; it does not establish that cutout was the only physically conceivable intervention. ^v2

## Summary

The report explains why several nominal pilot controls did not amount to a readily executed, durable override. Electric trim could stop and reverse MCAS during an activation, but its release reset the system, permitting another nose-down input after five seconds if erroneous AOA persisted. Aft-column cutout was intentionally inhibited during MCAS activity. Pedestal cutout disabled the automated trim, while also removing electric counter-trim and leaving the manual wheel as the means of repositioning the stabilizer.

KNKT connects this architecture to incomplete crew information and unrealistic response assumptions. MCAS was not in the manuals or transition training, and its intermittent pattern could fail to resemble the familiar continuous runaway. The existence of an established memory procedure therefore cannot be equated with recognition that it applied. The preceding crew eventually used cutout successfully, but its reporting did not pass that experience to maintenance and the accident crew.

The chronology also limits common shorthand. First MCAS activation preceded recording end by more than nine minutes, with repeated electric counter-trimming and continued flight between. Control transfer and the final accumulation of mistrim came much later. No quoted passage demonstrates that the entire interval was available for recovery, and recording cessation is not an exact impact timestamp. The investigation supports a combined account of system authority, information, physical control and crew response; the 2020 mandated changes are documented separately.

## Key numbers

- Original/increased per-activation stabilizer authority: 0.6° / 2.5° (p.198; ^f5).
- Reset following electric trim: five seconds (p.49; ^f2).
- First activation 23:22:33 UTC; DFDR end 23:31:54; CVR end 23:31:55. Derived intervals 9m21s / 9m22s (^f8, ^f11).
- Preceding LNI043 cutout: about 3m40s after 12 activations (p.199; ^f12); not the accident flight's cutout time.

## Methods and limits

Targeted reading of factual chronology, design description, human-factors analysis and final findings, with quotes checked against extracted source text. Some raster checklists are unavailable in extraction and are not quoted. Engineering simulator cases and assumed reaction times must not be mistaken for actual recovery deadlines. This note retains KNKT's findings separately from the later Ethiopian investigation and FAA redesign approval.
