---
type: source
kind: paper
title: "Booting the Booters: Evaluating the Effects of Police Interventions in the Market for Denial-of-Service Attacks"
author: ["Collier, Ben", "Thomas, Daniel R.", "Clayton, Richard", "Hutchings, Alice"]
issued: 2019-10-21
publisher: "Proceedings of the Internet Measurement Conference"
link: "http://dx.doi.org/10.1145/3355369.3355592"
doi: "10.1145/3355369.3355592"
accessed: 2026-10-12
license: "ACM copyright; open copies at https://www.cl.cam.ac.uk/~ah793/papers/2019booting.pdf and Strathprints"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Booting the Booters - Evaluating the Effects of Police Interventions in the Market for Denial-of-Service Attacks

**Provenance.**
- **What it is.** An IMC 2019 paper, the first quantitative evaluation of police interventions against the booter market.
- **Copy read.** The Cambridge author copy, downloaded with `fetch-source`.
- **How found.** Through the 2025 follow-up paper.
- **How read.** A sub-agent read it in full; I checked the quotes below against the extracted text. Page numbers are those of the author copy.

**Who is behind it.**
- **Authors.** The Cambridge Cybercrime Centre (Collier, Clayton, Hutchings) and Strathclyde (Thomas).
- **Funding.** EPSRC.
- **Law-enforcement contact.** The authors thank the NCA and FBI for information.
- **Stance.** Sympathetic to messaging-based prevention.

## Facts

- **FBI Christmas 2018 operation:** seizing 15 domains "immediately took seven booter services offline" (§2.6, p. 3). Its effect "lasted for 10 weeks, during which there was a reduction of between 37% and 27% in overall recorded attacks", but "in some countries the effect lasted for only three weeks, and for France the impact was not statistically significant" (§4, p. 5). ^f1
- **Closing the main marketplace:** the HackForums booter-section closure suppressed the market "for 13 weeks and for longer in some countries" (§4, p. 5). ^f2
- **Single takedown:** the Webstresser takedown took effect "after a fortnight and lasting 3 weeks" (§4, p. 5). Attacks directed at the Netherlands "went up by 146% (i.e. more than doubled), presumably caused by reprisal attacks against the Dutch police" (§4, p. 5). Later: "There was no lasting effect on the overall trend of attack numbers or the structure of the market" (§6.2, p. 12). ^f3
- **Sentencing publicity:** "The reporting of high-profile court cases and sentencing corresponds with short, immediate drops in attack numbers" (§4, p. 5). ^f4
- **Recovery trigger:** after the 2018 takedown, "Growth in attack numbers does not occur until March when one of the booters taken down in December returns under a similar name" (§4.3, p. 10). The remaining leader held "about 60%" of the recovering market (§4.3). ^f5
- **Adverts:** the NCA's UK-only Google ads coincided with the UK attack trend falling to "a nearly-flat slope", "halting the rising demand for attacks for a period of seven or eight months" (§4.1, p. 9; §6.4, p. 12). The paper is internally inconsistent on whether that effect lasted. ^f6

## Views

- "The most successful interventions appear to be mass takedowns"; "Arrests (and subsequent sentencing) do have an effect, but it is more short-lived"; "It is an open question whether arrests are essential to reinforce the impact of a takedown" (§7, p. 13). ^v1
- The authors "have not observed a 'classical' deterrent effect" (§6.5). They attribute the effects to undermining users' belief that booting is harmless and legal, and recommend messaging campaigns. ^v2
- Displacement "is often time-limited for smaller providers as the influx of users can overwhelm them" (§6.5, p. 13). ^v3

## Summary

Using five years of honeypot observations of reflected DDoS attacks and booters' self-reported counters, the authors fit interrupted time-series models and match significant dips to police actions. Single-site takedowns and publicised sentencing gave dips of two to three weeks. Broad actions lasted longer: closing the main forum gave 13 weeks, and the FBI's December 2018 seizure of 15 domains gave 10 weeks at about −30%. The market recovered when a seized booter reopened under a similar name, and it concentrated in one surviving service. A UK advertising campaign aimed at would-be users coincided with flat UK demand while US demand kept rising. The authors argue the levers that work act on users' beliefs and the market's structure, not on infrastructure alone.

## Key numbers

- Xmas2018: 15 domains, 7 booters offline, −27% to −37% for 10 weeks (pp. 3, 5; ^f1).
- HackForums closure: about −30% for 13 weeks (p. 5; ^f2).
- Webstresser: −21% for 3 weeks, starting after a 2-week delay (p. 5, Table 2; ^f3).
- Market share of the surviving leader after 2018: about 60% (p. 10; ^f5).

## Methods and limits

- UDP-only honeypot data. The authors note a shift toward Layer 7 attacks after 2018 that the sensors cannot see, so effects may be overstated.
- Dips were identified in the data and then matched to events, which risks attribution after the fact.
- Internal inconsistencies in dates and in the description of the advert campaign's persistence.
