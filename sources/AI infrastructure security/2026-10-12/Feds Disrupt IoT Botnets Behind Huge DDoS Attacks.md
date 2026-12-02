---
type: source
kind: article
title: "Feds Disrupt IoT Botnets Behind Huge DDoS Attacks"
author: ["Krebs, Brian"]
issued: 2026-03-19
publisher: "KrebsOnSecurity"
link: "https://krebsonsecurity.com/2026/03/feds-disrupt-iot-botnets-behind-huge-ddos-attacks/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns", "Legal authorities to take down a rogue AI deployment"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Feds Disrupt IoT Botnets Behind Huge DDoS Attacks

**Provenance.**
- **What it is.** Brian Krebs's report on the 19 March 2026 disruption of four IoT DDoS botnets (Aisuru, Kimwolf, JackSkid, Mossad), quoting the DOJ release.
- **Why this source.** The DOJ release (`justice.gov/usao-ak/pr/authorities-disrupt-worlds-largest-iot-ddos-botnets-responsible-record-breaking-attacks`) returned a bot-challenge page to `fetch-source`, including from the Wayback Machine. The German BKA release timed out.
- **How found and read.** Found by web search; a sub-agent downloaded the article with `fetch-source`. I checked the quotes against that text and ignored reader comments.

**Who is behind it.** An investigative security journalist who had himself identified a suspected Kimwolf operator weeks before. Secondary for the DOJ facts, original for his own reporting.

## Facts

- **Scale and parties:** "The U.S. Justice Department joined authorities in Canada and Germany in dismantling the online infrastructure behind four highly disruptive botnets that compromised more than three million Internet of Things (IoT) devices, such as routers and web cameras." ^f1
- **Legal hook, attacks on Defense Department addresses:** the DOJ said the Defense Criminal Investigative Service (DCIS) "executed seizure warrants targeting multiple U.S.-registered domains, virtual servers, and other infrastructure involved in DDoS attacks against Internet addresses owned by the DoD." ^f2
- **Purpose as stated:** "The DOJ said the law enforcement action was designed to prevent further infection to victim devices and to limit or eliminate the ability of the botnets to launch future attacks." The DOJ statement "credits nearly two dozen technology companies with assisting in the operation". ^f3
- **Activity levels:** "Aisuru — issued more than 200,000 attacks commands, while JackSkid hurled at least 90,000 attacks. Kimwolf issued more than 25,000 attack commands". ^f4
- **Timeline:** "Aisuru emerged in late 2024"; "In October 2025, Aisuru was used to seed Kimwolf". After a security firm disclosed Kimwolf's spreading vulnerability on 2 January 2026, "several other IoT botnets have emerged that effectively copy Kimwolf's spreading methods while competing for the same pool of vulnerable devices." So the action came about five months after Kimwolf appeared. ^f5
- **Operators:** Krebs had identified "a 22-year-old Canadian man as a core operator of the Kimwolf botnet" in late February. His sources named a 15-year-old in Germany as the other prime suspect (Krebs's own reporting, unnamed sources). ^f6

## Views

- FBI Anchorage Special Agent in Charge Rebecca Day: "By working closely with DCIS and our international law enforcement partners, we collectively identified and disrupted criminal infrastructure used to carry out large-scale DDoS attacks." ^v1
