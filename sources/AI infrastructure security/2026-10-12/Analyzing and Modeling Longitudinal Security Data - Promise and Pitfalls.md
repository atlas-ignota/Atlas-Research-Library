---
type: source
kind: paper
title: "Analyzing and Modeling Longitudinal Security Data: Promise and Pitfalls"
author: ["Edwards, Benjamin", "Hofmeyr, Steven", "Forrest, Stephanie", "van Eeten, Michel"]
issued: 2015-12-07
publisher: "Proceedings of the 31st Annual Computer Security Applications Conference"
link: "http://dx.doi.org/10.1145/2818000.2818010"
doi: "10.1145/2818000.2818010"
accessed: 2026-10-12
license: "ACM copyright (publication rights licensed to ACM); authors' copy at https://www.cs.unm.edu/~bedwards/data/EdwardsACSAC2015.pdf"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Analyzing and Modeling Longitudinal Security Data - Promise and Pitfalls

**Provenance.** An ACSAC 2015 paper. It is the only study found that statistically tests the effect of a set of historical botnet takedowns on global malicious activity. Found through reference [25] of [[Marked for Disruption - Tracing the Evolution of Malware Delivery Operations Targeted for Takedown]]. Read from the authors' PDF (downloaded with `fetch-source`): abstract, introduction, §2.1 (data), §5 (takedowns), related work, discussion and conclusion. The extraction has no page numbers, so locations are by section and table.

**Who is behind it.** Benjamin Edwards and Stephanie Forrest (University of New Mexico; Forrest also at the Santa Fe Institute), Steven Hofmeyr (Lawrence Berkeley National Laboratory) and Michel van Eeten (TU Delft, a leading researcher on the economics of botnet mitigation and ISPs as control points). It is an academic statistical study with no commercial data provider named. The spam trap continues van Eeten's earlier dataset.

## Facts

- **Data:** a single spam trap that received "more than 127 billion spam messages, sent from 440 million unique IP addresses" over about a decade. The senders were mapped to 260 ISPs in 60 countries (§2.1). Spam-sending IPs stand in for bot-infected machines; the paper calls their concentration "wickedness". ^f1
- **Twelve takedowns modelled,** from McColo (11 November 2008) to Virut (22 January 2013). They include Mariposa, Waledac, Bredolab, Rustock, Coreflood, Kelihos (twice), Hermes-Carberp and Grum. Each is coded by method: communication disruption, C&C takeover, seizure, arrest or self-shutdown (Table 2). ^f2
- **Effects last at most six weeks:** "Beyond this time, we find no further statistically significant changes that can be attributed to the takedown, implying that the time horizon for the effect of a takedown is at most six weeks" (§5.1). ^f3
- **Most effects were short-lived:** "Some takedowns were effective in the short run (6 out of 12), but over the six-week window only three showed any persistent significant decrease in spam" (§5.1). ^f4
- **Physical seizure did best:** Bredolab and Rustock "had a relatively large long-term impact"; "Both the Bredolab and Rustock takedowns involved physical seizure of infrastructure by law enforcement" (§5.1). Table 2 gives six-week changes of −17.2% for Bredolab/Spamit.com (seizure and arrest) and −13.9% for Rustock (seizure). ^f5
- **Communication disruption backfired:** four takedowns that used communication disruption (McColo, Coreflood, Grum and Virut) "reduced spam concentration in the short-term" but were "followed by long-term increases in wickedness" (§5.1). Table 2's six-week values for these are +44.6%, +13.8%, +49.4% and +113.8%. ^f6
- **Mariposa:** "Shortly after the original takedown in December, during which control of command-and-control servers was obtained, attackers managed to regain control of the botnet" (§5.1). This repeats Corrons [9]. ^f7
- **Geographic displacement:** "Takedowns that are successful globally can be detrimental in specific countries" (§1). After the Bredolab/Spamit.com takedowns, wickedness in the Czech Republic "nearly doubled after six weeks" (§5.2). ^f8

## Views

- The authors conclude that "takedowns are only marginally effective in many cases, and in fact may be harmful to certain countries and ISPs" (§8). They say the results provide "evidence that other interventions were likely the main driver of the decline in overall spam volumes, not botnet takedowns" (§5.1). In the introduction they name filtering, payment-processor interventions, arrests and cleanup tools. The evidence is statistical, from one dataset. ^v1
- They suggest botnets may move: "by reducing the number of infected hosts in one region, a takedown creates incentives for botnets to find new vulnerable hosts, thus moving the problem elsewhere." They flag this as a hypothesis for further modelling (§5.2). ^v2
- They contrast their findings with [[Beheading Hydras - Performing Effective Botnet Takedowns]]: that paper's results "rely on relatively short time scales (two weeks)" and consider only DNS, "which may not be sufficient to identify rebounds once attackers establish new communication channels" (§6). ^v3
- They suggest that government help aimed at peripheral, under-resourced ISPs "might prove more cost-effective than existing methods" (§7). This is speculative. ^v4

## Summary

The authors model a decade of weekly spam-trap data as a proxy for how concentrated bot infections are at 260 ISPs. They then add one dummy variable for each of the weeks after each of 12 well-known botnet takedowns from 2008–2013, which lets them test whether a takedown changed global wickedness beyond the series' own momentum and other factors. The result is sobering. Half the takedowns had a significant immediate effect, but only three (Bredolab, Rustock and, slightly, Waledac) left a significant decrease after six weeks. Beyond six weeks no takedown had a detectable effect at all. The two that lasted involved physical seizure of servers by law enforcement. Several takedowns that only cut communications (the McColo hosting cut-off, Grum and Virut) were followed by higher spam than before. Regional models show uneven effects: a takedown that helps globally can make some countries worse, which suggests that botnets migrate or that other operators fill the gap. The authors conclude that the long-run fall in spam came mainly from other interventions (filtering, payment-processor pressure) rather than takedowns.

## Key numbers

- Data: 127 billion spam messages, 440 million IPs, 260 ISPs, 60 countries, 520 weeks (§2.1, §3).
- 12 takedowns; 6 effective at first; 3 with a lasting decrease at six weeks (§5.1; ^f4).
- Six-week change in global wickedness (Table 2): McColo +44.6; Mariposa +34.8; Waledac −3.5; Spamit.com +6.1; Bredolab/Spamit.com −17.2; Rustock −13.9; Coreflood/Rustock +13.8; Kelihos +31.6; Kelihos variant +30.1; Hermes-Carberp +9.0; Grum/Hermes-Carberp +49.4; Virut +113.8. The extraction does not show which of these are statistically significant, so read individual positive values with care.
- Longest horizon of any effect: six weeks (^f3).

## Methods and limits

- Spam is the only outcome. Botnets used for fraud, DDoS or ransomware delivery are not measured, and a botnet can be taken down without spam falling if other spammers fill in.
- There is one spam trap, which the authors admit may reflect "only a few unsophisticated spam gangs" (§2.1).
- The design is correlational. The authors say the model "cannot determine causality" (§7). When takedowns fall within six weeks of each other their effects are merged.
- Method labels come from news and blog accounts (the bracketed citations in Table 2), not from case files.
- The study ends in 2013, before the shift to ransomware, dropper ecosystems and multi-phase operations such as Endgame.
