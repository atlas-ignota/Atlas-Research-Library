---
type: source
kind: post
title: "Avalanche 1,2,3…"
author: ["The Shadowserver Foundation"]
issued: 2018-12-02
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/news/avalanche-123/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Durability and rebound after botnet takedowns","Sinkhole custody, renewal and residual infections"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Avalanche 1,2,3 (Shadowserver)

**Provenance.** Shadowserver's report on the third annual renewal of the Avalanche takedown. Found while following up the 2016 operation. Read in full (downloaded with `fetch-source`).

**Who is behind it.** The Shadowserver Foundation, which coordinated the domain seizures and ran the sinkholes. It is a participant's account.

## Facts

- **Year 1 scope:** the Fraunhofer Institute (FKIE) identified "all of the potentially viable domain names that might be utilized during the coming year". Shadowserver coordinated seizing or blocking them: "some 832,000 domain names across 60 Top Level Domains (TLDs) in 57 jurisdictions". Shadowserver calls it "possibly the most ambitious botnet takedown operation ever undertaken by Law Enforcement". ^f1
- **Legal patchwork:** "Success was achieved through a matrix of court orders (for jurisdictions where they were available) and with the cooperation of DNS registries around the globe, in the cases where judicial pathways were not possible." The nonprofit Registrar of Last Resort, which Shadowserver created in 2014, helped broker this. ^f2
- **It had to be renewed every year:**
  - In Year 2 (November 2017) the job grew "from 832,000 to 840,000 domains, due to the addition of the Andromeda botnet". Some 2.5 million unique IPs a day hit the sinkholes.
  - The hope that Year 3 "would not be necessary" failed: a single .ru domain that had escaped the sinkhole came back on sale. Shadowserver bought it in August 2018, and "we recorded an additional 2 million+ unique IP addresses of victim bots trying to connect to that C2 individual domain".
  ^f3
- **Legal basis shifted:** in Year 3 "it was not possible to get court orders generated in Germany, so the US DoJ/FBI stepped up and only court orders issued in the US were available to use". ^f4
- **Cumulative scale:** Year 3 covered "a further 854,000 domains – bringing the total number of blocked or seized and sinkholed domains to over 2.4 million domains over the three years of effort", across 78 TLDs. ^f5
- **A lapse:** the rediscovered .ru domain was "temporarily lost Oct-Nov 2018 due to erroneous Russian abuse report". ^f6
- **Remediation is slow:** "Andromeda bot infection counts remain high and the decay curve or remediation disappointingly slow". About 1.6 million victim IPs a day were still hitting the sinkholes in December 2018. ^f7

## Views

- Shadowserver: "for at least 3 years now we have been able to deprive criminals of access to the malware strains previously deployed and operated through the Avalanche platform." The post's subtitle reads: "the work quietly goes on even though the limelight has moved on." ^v1
