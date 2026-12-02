---
type: source
kind: testimony
title: "Statement of Leslie R. Caldwell, Assistant Attorney General, Criminal Division, Before the Committee on the Judiciary Subcommittee on Crime and Terrorism, United States Senate, at a Hearing Entitled \"Taking Down Botnets: Public and Private Efforts to Disrupt and Dismantle Cybercriminal Networks\""
author: ["Caldwell, Leslie R.", "U.S. Department of Justice"]
issued: 2014-07-15
publisher: "U.S. Senate Committee on the Judiciary"
link: "https://www.judiciary.senate.gov/imo/media/doc/07-15-14CaldwellTestimony.pdf"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns", "Takedown and sinkhole infrastructure custodians", "Legal authorities to take down a rogue AI deployment"]
found-by: "claude-1"
written-by: "claude-opus-5-5; post-2014 follow-up by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Statement of Leslie R. Caldwell - Taking Down Botnets (2014)

**Provenance.** The Justice Department's written statement to the 15 July 2014 Senate hearing on botnet takedowns. Found by a sub-agent alongside the Microsoft testimony and downloaded with `fetch-source`. I read pp. 1–11. Page numbers are printed pages.

**Who is behind it.** Leslie Caldwell, head of the DOJ Criminal Division. It is official testimony and argues for new legal authorities and resources.

## Facts

- **Two tracks:** arrests "are not always sufficient to counter the threat, particularly given the transnational nature of cybercrime", so DOJ also uses "seizures, forfeitures, restraining orders, and other civil and criminal legal process to dismantle criminal infrastructure" (p. 5). ^f1
- **GameOver Zeus was built for this fight:** "In response to previous efforts to disable botnets, the creators of the Gameover Zeus botnet designed a novel and resilient structure, including three distinct layers of command and control infrastructure". "The operation simultaneously targeted all three command and control layers" (p. 7). ^f2
- **Civil-injunction authority depends on the type of crime:** 18 U.S.C. §§ 1345 and 2521 let the Attorney General sue to stop ongoing fraud or wiretapping, and they were used against Coreflood (2011) and GameOver Zeus (2014) because those botnets violated "statutes against fraud and wiretapping" (pp. 10–11). But "No analogous statutory authority exists, however, for violations of the CFAA that do not involve fraud or the interception of communications". As a result "the law does not provide a clear statutory remedy for the government to use against botnets or other types of malware that criminals employ for other purposes, such as DDOS attacks" (p. 11). ^f3
- **Slow cross-border evidence:** DOJ's relationships with foreign police have been harmed by "our inability to rapidly respond to foreign requests for electronic evidence located in the United States". The FY2015 budget aimed to "cut MLAT response times in half by the end of 2015 and reduce the amount of time to comply with legally sufficient requests to a matter of weeks" (p. 8). ^f4
- **Private-sector dependence:** "Because the vast majority of the internet is owned and operated by the private sector, we simply could not conduct anti-botnet operations without the firm commitment of network service providers to protecting their customers" (p. 8). ^f5

## Views

- "I cannot emphasize enough the importance to our anti-botnet efforts of the cooperation of foreign governments and our U.S. government and private-sector partners" (p. 7). ^v1
- DOJ asks Congress to extend civil-injunction authority to non-fraud computer crimes and to amend CFAA section 1030(a)(6) (pp. 9–11). The post-2014 follow-up below checks the later legal position. ^v2

## Post-2014 follow-up — codex-1, 2026-10-12

The specific civil-injunction gap is still reflected in the enacted [[18 USC 1345 - Injunctions against fraud]] text read this session; the 2021 S.2139 expansion remained a proposal in the records checked. [[18 USC 1030 - Computer Fraud and Abuse Act]] still retains fraud intent in its password-trafficking subsection (a)(6); its 2020 amendment added voting systems, not a general botnet injunction.

The broader inference that all non-fraud/non-wiretap deployments lack a takedown route needs qualification. [[Federal Rule of Criminal Procedure 41 - Search and Seizure]] changed warrant venue in 2016. [[KV Botnet remote search and seizure affidavit]] subsequently used unauthorized integrity damage and conspiracy as predicates for remote deletion. Private injured-party CFAA relief and provider suspension are separate tracks.

