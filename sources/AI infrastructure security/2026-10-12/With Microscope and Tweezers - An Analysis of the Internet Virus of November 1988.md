---
type: source
kind: paper
title: "With microscope and tweezers: an analysis of the Internet virus of November 1988"
author: ["Eichin, M.W.", "Rochlis, J.A."]
issued: 1989-02-09
publisher: "Proceedings. 1989 IEEE Symposium on Security and Privacy"
link: "http://dx.doi.org/10.1109/SECPRI.1989.36307"
doi: "10.1109/secpri.1989.36307"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# With Microscope and Tweezers - An Analysis of the Internet Virus of November 1988

**Provenance.**
- **What it is.** MIT's hour-by-hour account of the response to the Morris worm.
- **Date.** The text is dated February 9, 1989 and notes that a version would appear at the 1989 IEEE Symposium. `bib` gives no issue date, so the date above is the one printed on the paper.
- **Copy read.** A PDF mirror at the University of Edinburgh (`dcs.ed.ac.uk/home/rah/Resources/Security/microscope.pdf`), downloaded with `fetch-source`. The canonical MIT HTML (`web.mit.edu/eichin/www/virus/main.html`) was not fetched.
- **How found and read.** Found by a sub-agent. I checked the quotes against the text. Ligatures are normalised.

**Who is behind it.** Mark Eichin and Jon Rochlis of MIT, who took part in the response. A first-hand participant account.

## Facts

- **Spread:** the worm "was tested or launched at 5:01:59pm" on 2 November 1988; "Stanford was infected at 9:00pm" (§3.1). ^f1
- **The warning arrived too late:** the first warning message "did almost no good". "There was a 20 hour delay before the message escaped from relay.cs.net". "Another 6 hours went by before the message was received by athena.mit.edu" (§3.2.3). ^f2
- **The worm hit the defenders' channel:** by attacking sendmail, "the virus indirectly attacked the flow of information that was the only real defense against its spread" (§2.1). ^f3
- **A key finding was lost:** a fix found around 8:00am "went unread until after the crisis had passed" (§3.2.4). ^f4
- **Improvised coordination:** "At 9:20pm Gene Spafford created the mailing list phage@purdue.edu", which "seemed to work in near real time despite all the network outages" (§3.4.1). ^f5
- **Analysis speed:** capturing a specimen and decompiling it, "The first two steps were completed by the morning of 4 November 1988" (§1.3), about a day and a half after launch. ^f6
- **The worm's own bug gave it away:** "reinfection drove up the load of many machines, causing it to be noticed and thus counterattacked" (§2.3.1). ^f7

## Views

- Eichin and Rochlis's lessons (§4.1): "Connectivity was important. Sites which disconnected from the network at the first sign of trouble hurt themselves and the community." "The "old boy network" worked." "Whom do you call?" "Late night authentication is an interesting problem." "The academic sites performed best." ^v1
- §4.2: "A central security fix repository may be a good idea. Vendors must participate." "Knee-jerk reactions should be avoided." ^v2
