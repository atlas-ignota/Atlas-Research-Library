---
type: source
kind: report
title: "Conficker Working Group: Lessons Learned"
author: ["The Rendon Group"]
issued: 2011-01
publisher: "Conficker Working Group"
link: "http://www.confickerworkinggroup.org/wiki/uploads/Conficker_Working_Group_Lessons_Learned_17_June_2010_final.pdf"
archived: "http://web.archive.org/web/20190417052914/http://www.confickerworkinggroup.org/wiki/uploads/Conficker_Working_Group_Lessons_Learned_17_June_2010_final.pdf"
accessed: 2026-10-12
license: "No copyright or licence statement printed; DHS-funded report 'published in the interest of scientific and technical information exchange'"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Sinkhole custody, renewal and residual infections"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Conficker Working Group - Lessons Learned

**Provenance.** A 50-page after-action report on the 2008–2010 effort to contain the Conficker worm. The cover is dated "June 2010 (Published January 2011)". The canonical copy on confickerworkinggroup.org refused HTTPS on 2026-10-12; a Wayback snapshot from 2019 exists. I read the mirror at `cyberwar.nl/d/Conficker_Working_Group_Lessons_Learned_17_June_2010_final.pdf`, downloaded with `fetch-source`. Found by web search. A sub-agent read the whole report against page images to fix printed page numbers. I checked every quote below against the extracted text. Full text: Conficker Working Group - Lessons Learned - Full text.

**Who is behind it.**
- **Author and funder.** The disclaimer says it was "produced by The Rendon Group based upon work supported by the Department of Homeland Security under Air Force Research Laboratory Contract No. FA8750-08-2-0141". The DHS Science and Technology Directorate commissioned it.
- **Method.** "in depth interviews with 15 members of the Working Group" (p. 2). Core CWG members co-wrote the recommendations (p. iii). It is effectively a self-assessment by the group's core.
- **Missing voices.** The interviewees named on p. 44 include no ccTLD operators, ISPs, law-enforcement officers or government officials. Their views reach the report only second-hand.
- **Sponsor-friendly framing.** The glossary (p. 48) says the FBI "worked closely with DHS, the private sector, and other US agencies"; the body text contradicts this (^f9).
- **Rendon.** The Rendon Group is a strategic-communications firm. This is background knowledge, not stated in the report.

## Facts

- **The rendezvous scheme:** "With early versions of Conficker, the infected computer would reach out to 250 pseudo-randomly generated domains per day from eight Top Level Domains (TLDs) to attempt to update with new code or new instructions" (p. i). Variant A used five TLDs and variant B eight (pp. 5–6). ^f1
- **The algorithm was easy to break, the botnet was not:** "Numerous researchers broke the domain generation algorithm with relative ease. However, the author of Conficker used encryption to prevent the botnet from being hijacked by someone who registered a domain" (p. 5). Defenders could block the update channel but could not take the botnet over. ^f2
- **Coordination was the bottleneck:** "Technologically, pre-registering (infected, affected, suspicious?) domains was not that hard." … "The difficulty lied in the coordination of efforts and associated legal frameworks" (p. 18). ^f3
- **The fees were waived:** "According to ICANN, this was the first time they had received such a request. ICANN agreed to waive the fee and later agreed to waive all fees related to registering Conficker domains." Also: "Most registrars cooperating with the Conficker Working Group did not charge the group for registering the domains" (p. 17). ^f4
- **Timeline of formation:**
  - Conficker A appeared in November 2008 (p. i). Early on, "several researchers were paying for and registering the vulnerable domains by hand, one-by-one" (p. 16).
  - Shadowserver set up the Conficker mailing list on 28 January 2009 (p. 17).
  - The group took shape at a DNS security symposium in Atlanta on 3–4 February 2009 (p. 18) and was announced on 12 February with Microsoft's $250,000 reward (p. 19).
  - On that day, quoting Microsoft's Security Intelligence Report, "the group had successfully registered every Conficker domain name for the next 10 days, a genuine—if temporary—victory over the Conficker operators" (p. 20).
  ^f5
- **Variant C's escalation, met in under three weeks:** "Starting on April 1, 2009, the C version of the code would generate 50,000 pseudorandom domains per day from over 116 domains all over the world". The group faced "the challenge of organizing in less than three weeks to coordinate with over 100 countries and block over 50,000 domains per day" (p. i). ^f6
- **Never done before, and no formal authority:** "Never before had ICANN attempted to coordinate an emergency effort with all the ccTLDs." "Some claimed they needed court orders if they were to block a domain that had already been registered" (p. 20). "Some might question the authority of the Working Group members and registries in general to take down domains without any regulatory oversight but it was essential to the containment of the botnet" (p. 21). ^f7
- **One miss was enough:** "On March 10 and 17, by mistake two domains that should have been registered were not and more machines were upgraded" (p. 22). Interviewees concluded "They needed near perfection to prevent the botnet from updating" (p. 35). Variant C nonetheless "managed to update nearly a million computers from Conficker A/B to Conficker C" (p. i). ^f8
- **Law enforcement and government were largely absent:** law-enforcement agencies from several countries joined the mailing lists, "but these agencies were unable or unwilling to formally contribute to the group" (p. 19). One interviewee described US government involvement as "zero involvement, zero activity, zero knowledge" (p. 34). ^f9
- **April 1 and after:** "Despite the media hype, nothing happened on April 1. All of the domains were successfully blocked" (p. 24). Later, "Nearly all of the ccTLDs agreed to continue blocking domains through the end of 2009, but did so with a mixed level of enthusiasm and concern" (p. 25). ^f10
- **The cost fell on volunteers and registries:** "There was no central financial structure for the Conficker Working Group. Various individuals and organizations provided resources" (p. 47). "Many worked on nights and weekends to accomplish these tasks" (p. 22). Some TLD operators "feel that they bore high costs in the time and resources they spent blocking domains and investigating "collisions," even though ICANN had waved the fees" (p. 27, n. 40). The report gives no total cost. ^f11
- **Outcome:** "at least five million infected computers continue to exist and the author was never captured or even identified. For those who mentioned remediation as a goal, the words "absolute failure," "complete failure" and "barely even touched" were used" (p. 31). Also: "remediation efforts do not appear to be making a dent in the number of infected computers" (p. 10). ^f12
- **A precedent that failed for lack of money:** FireEye's earlier attempt to block Srizbi's domains "was successful for about two weeks, but proved difficult for FireEye to sustain indefinitely due to lack of funding" (p. 15). This repeats a Computerworld account. ^f13
- **Opportunity cost:** an interviewee said, "One reason Zeus got so big was we were all working on Conficker" (pp. 41–42). ^f14

## Views

- **What succeeded.** The CWG "sees its biggest success as preventing the author of Conficker from gaining control of the botnet" (p. i). The report credits "their ability to obtain cooperation from ICANN and the ccTLDs" (p. ii). One interviewee: "the cooperation from the ccTLDs and ICANN's decision to waive the fees tipped the chess board over and told them the game was over" (p. 31). ^v1
- **What failed.** The CWG "sees its biggest failure as the inability to remediate infected computers and eliminate the threat of the botnet" (p. ii). Some members said "total remediation may not have been a realistic goal" (p. ii). ^v2
- **Recommendations** (written with the CWG core):
  - "Assign (hire) a small accountable staff of 2-3 people" (p. iv).
  - "House collected data at a trusted neutral sinkhole" (p. iv).
  - Adopt a "long term battle" mindset (p. iii).
  - Paid staff "never exceeding 4-5 paid full time staff" (p. 38).
  The reasoning is that ad hoc volunteer coordination was effective but fragile and exhausting. ^v3
- **Law reform.** Rodney Joffe (Neustar), quoted from the National Post (p. 41): "Finally, we must recognize that our laws are woefully inadequate and out of date." He says Canada's law on unauthorized code "has actually blocked computer scientists and government from releasing countermeasures — the equivalent of vaccines". ^v4
- **Industry cannot finish the job alone.** An unnamed interviewee: "Industry is essential, but can only keep a lid on the problem... law enforcement activity is essential to solving these threats" (p. 39). ^v5

## Summary

Conficker was a self-spreading Windows worm. From November 2008 it infected millions of machines that had not installed Microsoft's MS08-067 patch. Its bots looked for updates at domains generated daily by an algorithm. Researchers reverse-engineered the algorithm quickly, but the author signed and encrypted updates, so the only defence was to make sure the author could never register any of the day's domains. That turned a technical problem into a coordination problem. Microsoft, Neustar, VeriSign, Afilias, Shadowserver, academic researchers and ICANN improvised a working group. Registries pre-registered or blocked every generated domain, every day, with no formal legal authority. ICANN waived its fees for the first time, and most registrars charged nothing.

The group came together within about two months of the worm's appearance. When variant C raised the load to 50,000 domains a day across more than 100 TLDs, it reached over 100 country-code registries through ICANN in under three weeks. Most complied; some cited court-order requirements. The defence needed near perfection: two missed domains in March let nearly a million bots upgrade to variant C, which added peer-to-peer updating. The feared 1 April activation passed quietly.

The outcome was containment without cure. The author never regained full use of the botnet and was never identified. Millions of machines stayed infected, remediation was called an "absolute failure", and law enforcement and the US government contributed little formally. Volunteers burned out, ccTLDs grew reluctant, and other botnets (Zeus) grew while attention was elsewhere. The report recommends small paid staff, neutral sinkholes, institutional support and long-term planning.

## Key numbers

- Variants A and B: 250 domains a day across 5, then 8, TLDs (pp. i, 5–6; ^f1).
- Variant C: 50,000 domains a day (of which a bot tries 500) across "over 100" to 116 TLDs. The report gives 110 and 116 in different places (pp. i, 7, 9, 22; ^f6).
- Time to organise for variant C: "less than three weeks", with "over 100 countries" (p. i; ^f6).
- Formation: worm appears November 2008; mailing list 28 January 2009; group formed 3–4 February; announced 12 February. That is under three months from first infection to an organised global response (pp. 16–19; ^f5).
- Bots upgraded to variant C because of two missed domains: "nearly a million" (p. i; ^f8).
- Still infected after the campaign: "at least five million" (p. 31; ^f12). Estimates elsewhere in the report run from 5 to 13 million after one year (p. 10) and 15 million at peak (F-Secure, p. 11).
- Scale of the defence: at least 300 people on the mailing list by late March 2009 (p. 21); about a dozen in core management (p. 44); 30 member organisations (p. 43).
- Money: a $250,000 Microsoft reward (p. 19). There are no other cost figures.

## Methods and limits

- Interviews with 15 core members, reviewed by them. Expect a favourable account of the group and little on the cost borne by registries, ISPs or users.
- The report is internally inconsistent on some details: TLD counts (110, 116, "over 100"), two versus three missed domains (pp. 22, 35), variant dates and naming (Microsoft's versus SRI's labels), and FBI involvement (glossary versus body).
- It does not measure remediation; for that see [[Post-Mortem of a Zombie - Conficker Cleanup After Six Years]].
- The domain-blocking defence worked because the worm had one central rendezvous channel. Variant C's peer-to-peer channel was not countered by blocking domains, and the report says little about how it was handled.
