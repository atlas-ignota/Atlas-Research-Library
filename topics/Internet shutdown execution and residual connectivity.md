---
type: topic
title: "Internet shutdown execution and residual connectivity"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Internet shutdown execution and residual connectivity

**Scope.** Observed national and provider-specific internet shutdowns in Egypt, Myanmar and Iran: routing changes, probe responsiveness, traffic loss, service exemptions, alternative upstreams, restoration and economic-loss boundaries. [[State infrastructure disconnection powers and service dependencies]] covers legal authority; [[Satellite service revocation and circumvention]] covers the satellite-specific mechanism and circumvention record; this note does not equate user-access interruption with cessation of arbitrary AI execution. Selective service blocking, Tor reachability and circumvention measurements retain their tested vantage points.

**Read this first.** This topic organizes the cited source notes and their reported limits; it does not add a fresh audit of the underlying records. Preserve the edition, jurisdiction, sample and observed endpoint attached to each finding.

## Overview

- **Routing can survive when tested services are unreachable.** Egypt’s academic prefixes remained routed throughGÉANT while the RIPE case study could not reach them fromGARR by ping or traceroute. [Squarcella 2011 f1](../sources/AI%20infrastructure%20security/2026-10-16/Three%20Case%20Studies%20on%20the%20Egyptian%20Disconnection.md)

- **Measurement systems see different shutdown populations.** Myanmar’s cellular restrictions were visible inKentik but absent fromIODA’s datasets; provider exceptions andCGNAT blind spots prevent a single infrastructure metric from identifying all user access. [Padmanabhan 2021 f5](../sources/AI%20infrastructure%20security/2026-10-16/A%20multi-perspective%20view%20of%20Internet%20censorship%20in%20Myanmar.md)

- **Exemptions preserve selected services.** TheMay 2021 Myanmar coalition statement reports whitelisted financial services, without independently testing every service or establishing complete isolation. [Telenor Group 2021 f1](../sources/AI%20infrastructure%20security/2026-10-16/Telenor%20and%20GNI%20-%20Myanmar%20mobile%20service%20whitelisting%20May%202021.md)

- **A small responsive residual is not a population fraction.** IODA’s roughly 3% probing responsiveness after Iran’sJanuary 2026 cutoff allows measurement artifacts or privileged connectivity and measures international rather than domestic access. [Meng 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/IODA%20-%20Comparing%20Iran%20shutdowns%20in%202019%202022%202025%20and%202026.md)

- **Distinct telemetry clocks describe distinct steps.** Cloudflare’sJanuary 8Iran record separatesIPv 6 announcement loss, traffic decline and near-zero traffic; none independently supplies the governmental order timestamp. [Belson 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Cloudflare%20-%20Iran%20January%202026%20traffic%20collapse%20and%20brief%20university%20access.md)

- **Economic estimates need their loss boundary.** OECD’s repeatedUSD18 million daily Egypt estimate excludes other internet-dependent industries and long-term investment effects; its original 2011 page was unavailable in the source-note reading. [OECD 2013 f1](../sources/AI%20infrastructure%20security/2026-10-16/OECD%20Egypt%202013%20-%20January%202011%20shutdown%20revenue%20estimate.md)

## Facts

### Routing announcements, user traffic and reachable services are different endpoints

- Squarcella and Pizzonia observed Egypt’s academic AS2561 still routed through GÉANT while none of its prefixes responded from GARR by ping/traceroute. Advertised routing during the 2011 shutdown therefore did not establish usable service from the tested observation point. [Squarcella 2011 f1](../sources/AI%20infrastructure%20security/2026-10-16/Three%20Case%20Studies%20on%20the%20Egyptian%20Disconnection.md)

- IODA reports roughly 3% active-probing responsiveness after Iran’s January 8,2026 cutoff, allowing artifacts or privileged connectivity. Its scope is international connectivity, not domestic NIN access; the residual is neither 3% of citizens online nor 3% of normal traffic. [Meng 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/IODA%20-%20Comparing%20Iran%20shutdowns%20in%202019%202022%202025%20and%202026.md)

- **Belson.** June 13 disruption ran 07:15–09:45 UTC; June 17 restrictions began 14:00 UTC, with operator-specific recovery extending through June 18 06:00 UTC (Iran). Original 2025 measurements. Source wording: "07:15". [Shutdown season: the Q2 2025 Internet disruption summary f1](../sources/AI%20infrastructure%20security/2026-10-16/Cloudflare%20-%20June%202025%20Iran%20shutdown%20and%20staged%20restoration.md)

- **Jahromi et al.** For January 2026, visible hosts fell from approximately 935,000 to approximately 19,000 by January 24 (§4); the authors call it "0.02× baseline". Original scan analysis; not a user or traffic fraction. January 9–11 scans are absent, limiting onset resolution. [A Multi-Perspective Study of the Internet Shutdown in Iran f1](../sources/AI%20infrastructure%20security/2026-10-16/A%20Multi-Perspective%20Study%20of%20the%20Internet%20Shutdown%20in%20Iran.md)

- **Miaan Group et al.** June 18 HTTP traffic fell near zero around 12:00 UTC, while IODA's infrastructure drop began around 12:50; authors summarize approximately 90% loss and 3–10% residual international traffic (§III, p.10). Original collaborator telemetry/synthesis for June 2025; one shared denominator is not supplied for these combined percentages. Source wording: "plummeted by about 90%". [Iran's 'Stealth Blackout': A Multi-stakeholder Analysis of the June 2025 Internet Shutdown f1](../sources/AI%20infrastructure%20security/2026-10-16/Iran%20Stealth%20Blackout%20-%20June%202025%20multi-stakeholder%20measurement%20report.md)

- **Madory.** January 8, 2026 traffic decline began 16:30 UTC and nearly ceased 18:45; withdrawal of IPv6 routes began 11:42 UTC (January 8 section). Original telemetry; observed rollout took over two hours, not measured time after an order. Source wording: "over two hours". [From Stealth Blackout to Whitelisting: Inside the Iranian Shutdown f1](../sources/AI%20infrastructure%20security/2026-10-16/Kentik%20-%20Iran%20January%202026%20residual%20traffic%20and%20whitelisting.md)

- **Dainotti et al.** Egypt had 2,928 visible IPv4 prefixes January 27, 2011 at 20:00 UTC; at 23:30 "only 176" prefixes remain visible (§5.1.2, pp.5–6). Main withdrawal began 22:12:26, removing roughly 2,500 in 20 minutes. Original BGP analysis; 176/2,928 is approximately 6% of prefixes, not traffic or population. [Analysis of country-wide internet outages caused by censorship f1](../sources/AI%20infrastructure%20security/2026-10-16/Analysis%20of%20country-wide%20internet%20outages%20caused%20by%20censorship.md)

- **Ramadan.** AFTE says Al-Adli issued cutoff directions "more than once on January 27" through the emergency room (p.11). Retrospective account of January 2011 decisions, repeating case materials; no hour or timestamped ISP receipt is given. [Isolation.. The cutting of communication during the January 2011 revolution f1](../sources/AI%20infrastructure%20security/2026-10-16/AFTE%20Isolation%20-%20Egypt%20shutdown%20orders%20and%20timing%20limitations.md)

- **Cui et al.** June 2025 dataset contains 8,650,874 service observations covering 490 ASes, 192 service types and 6,130 ports (§3.1). Original HUNTER data; repeated observations/services are not unique users or machines. Source wording: "8,650,874". [Characterizing Iran’s Phased National Internet Shutdown in 2025: A Progressive and Distributed Action f1](../sources/AI%20infrastructure%20security/2026-10-16/Iran%202025%20phased%20shutdown%20-%20Cui%20et%20al%20WWW%202026.md)

- **Rizk.** Rizk presents "two different narratives" of shutdown execution, based entirely on activist/local-expert interviews, some anonymous (pp.193–199). Original retrospective testimony about January 2011, published 2015; mechanisms remain unresolved. [Behind Egypt's Communication Outage of 2011: Censorship and Economic Liberty f1](../sources/AI%20infrastructure%20security/2026-10-16/Behind%20Egypt's%20Communication%20Outage%20of%202011.md)

- Winter and Lindskog's 2012 Chinese-vantage experiments found most public Tor relays unreachable, while one newly configured private obfuscated bridge worked for hours; relay reachability, complete circuit success and population-wide access are distinct endpoints. [Winter 2012 f1, f4](../sources/AI%20infrastructure%20security/2026-10-17/How%20China%20Is%20Blocking%20Tor%20-%20Winter%20and%20Lindskog%202012.md).

### Shutdown cost estimates retain narrow loss boundaries

- OECD’s 2013 Egypt volume repeats a rough USD 18 million daily revenue-loss estimate for the January 2011 restrictions, excluding other internet-dependent industries and long-term investment effects. The original 2011 web estimate was inaccessible; this is neither a measured whole-economy loss nor a precise counterfactual. [OECD 2013 f1](../sources/AI%20infrastructure%20security/2026-10-16/OECD%20Egypt%202013%20-%20January%202011%20shutdown%20revenue%20estimate.md)

- **NetBlocks.** The tool produces "rough estimates" using Brookings/CIPESA methodologies and public economic indicators (opening). As accessed 2026-10-16; original calculator description, not incident-level loss observation. [COST: The NetBlocks Cost of Shutdown Tool f1](../sources/AI%20infrastructure%20security/2026-10-16/NetBlocks%20COST%20-%20Cost%20of%20Shutdown%20Tool%20methodology.md)

- **Migliano.** Reports modeled "$19.7 billion" cost across 212 major disruptions in 28 countries (Key Findings). Original application of NetBlocks COST, not measured losses. Country estimates include Russia $11.9bn, Myanmar $1.89bn (same section). [The Cost of Internet Shutdowns in 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Top10VPN%20-%20Cost%20of%20Internet%20Shutdowns%20in%202025.md)

- **West.** Dataset contains "81 short-term shutdowns in 19 countries" during July 2015–June 2016 (pp.2,4). Original compilation, not all global outages. [Internet shutdowns cost countries $2.4 billion last year f1](../sources/AI%20infrastructure%20security/2026-10-16/Brookings%20-%20Internet%20shutdowns%20cost%20countries%202.4%20billion%20last%20year.md)

### Shutdown measurement requires multiple signals and provider-specific populations

- The Myanmar study finds March 2021 cellular restrictions persisted into mid-May but were invisible to IODA and visible in Kentik. Cellular/CGNAT measurement blind spots mean that surviving routing or aggregate infrastructure signals cannot alone establish end-user mobile access. [Padmanabhan 2021 f5](../sources/AI%20infrastructure%20security/2026-10-16/A%20multi-perspective%20view%20of%20Internet%20censorship%20in%20Myanmar.md)

- Cloudflare observes Iran’s January 8,2026 IPv 6 announcements fall 98.5% at 11:50UTC, traffic drop nearly 90% during 16:30–17:00 and reach effectively zero around 18:45. These distinct telemetry clocks do not identify the order timestamp or prove every network and service stopped simultaneously. [Belson 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Cloudflare%20-%20Iran%20January%202026%20traffic%20collapse%20and%20brief%20university%20access.md)

- **Access Now.** An instance is an event "longer than one hour" or a contextually grouped series attributed to similar circumstances and actors (FAQ definition). Current methodology, not uniform event granularity. [Shutdown Tracker Optimization Project (STOP) f1](../sources/AI%20infrastructure%20security/2026-10-16/Access%20Now%20STOP%20-%20Shutdown%20tracking%20methodology.md)

- OONI's Iran-protest measurements show Telegram restrictions arriving on different networks on different days, with Tor bootstrap degradation and eventual blocking among tested networks; the vantage-point sample does not establish a national blocked-user share or a general circumvention success rate. [Xynou 2018 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Iran%20Protests%20-%20OONI%20confirms%20censorship%20events%20January%202018.md).
- The Russian Telegram analytics report relayed by The Bell measures activity and posting changes, with unavailable underlying windows and an inconsistent calendar description; its relative audience comparison cannot establish the fraction of Russian users technically disconnected. [The Bell 2018 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/The%20Bell%20on%20Telegram%20audience%20after%20one%20month%20of%20blocking%20-%20May%202018.md).
- Xue and colleagues independently measure Twitter throttling using volunteer and controlled local tests, identify TLS-SNI triggering and retained low throughput, and document collateral matching; their sampled ASes and requests cannot establish nationwide user coverage. [Xue 2021 f1, f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Throttling%20Twitter%20-%20An%20Emerging%20Censorship%20Technique%20in%20Russia.md).
- The TSPU study detects characteristic filtering across a sampled set of Russian endpoints and documents changing censorship/evasion behavior; the endpoint percentage is a lower-bound sample result, not the share of users or particular services blocked. [Xue 2022 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/TSPU%20-%20Russias%20Decentralized%20Censorship%20System.md).

### Exemptions and substitutes prevent a single national isolation endpoint

- The May 2021 Telenor-hosted coalition statement reports whitelisting including selected financial services during Myanmar’s mobile restrictions. This primary operator/coalition account supports selective service availability without independently testing each service or establishing complete international isolation. [Telenor Group 2021 f1](../sources/AI%20infrastructure%20security/2026-10-16/Telenor%20and%20GNI%20-%20Myanmar%20mobile%20service%20whitelisting%20May%202021.md)

- **Filterwatch.** Filterwatch reports Starlink "packet loss ranging from 10% to 40%" in some areas after January 11, mainly Tehran; some areas unaffected (opening). As of January 12–13, 2026; attributed original field research, method/sample unstated. [Starlink’s Resilience Despite Interference While Iran Moves Toward a Sustainable Isolation via the NIN f1](../sources/AI%20infrastructure%20security/2026-10-16/Filterwatch%20-%20Starlink%20survival%20and%20NIN%20disruption%20in%20January%202026.md)

- **Telenor Group.** MoTC directed all mobile operators to stop data service February 6, 2021; "Voice and SMS services remain open" (original release). First-party operator disclosure of an order; not independent availability measurement. [Data network restored in Myanmar f1](../sources/AI%20infrastructure%20security/2026-10-16/Telenor%20-%20Myanmar%20February%202021%20data%20shutdown%20order%20and%20restoration.md)

- **SplinterCon et al.** Reports 12,026 documented 2025 shutdowns, collected mainly through citizen forms/Telegram and individually checked (opening/methods). Repeats NaSvyazi's reports, not 12,026 independent sensor-confirmed disconnections. Source wording: "12026 documented shutdowns". [Perceiving Russian splinternet: 2025 trends through community sourced data f1](../sources/AI%20infrastructure%20security/2026-10-16/SplinterCon%20-%20Russian%202025%20shutdown%20testimony%20and%20measurement%20gap.md)

- **Mukherjee et al.** Three users told Reuters Starlink was "still working in some places in Iran" during the January 2026 blackout (opening). Original interviews; one western-Iran user described many acquaintances online, but no representative connected-terminal count. [Iranians tap Musk’s Starlink to skirt internet blackout, sources say f1](../sources/AI%20infrastructure%20security/2026-10-16/Reuters%20-%20Starlink%20users%20remained%20connected%20during%20Iran%20January%202026%20blackout.md)

- **Rosson et al.** Documents "at least 313 shutdowns in 52 countries", with 75 in 33 countries continuing into 2026 (p.5). Original coalition compilation; mixed regional/national/service events, not 313 total blackouts. [Rising repression meets global resistance: Internet shutdowns in 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/KeepItOn%20-%20Internet%20shutdowns%20in%202025%20annual%20report.md)

- **Srinivasan et al.** The August 2021 firm survey reports "81 percent" of surveyed financial-services firms and 70% of ICT firms relied on online services/digital payments (p.17, ¶21). World Bank report of its own Business Pulse Survey Round 8, published 2022. [Digital and Telecom : Myanmar Infrastructure Monitoring f1](../sources/AI%20infrastructure%20security/2026-10-16/Digital%20and%20Telecom%20-%20Myanmar%20Infrastructure%20Monitoring.md)

- Kargar and McManamen report Iranian Telegram blocking from April 30, 2018, consistent across ISPs by May 6. Intermittent successful June tests qualify claims of complete or uninterrupted national disconnection. [Censorship and Collateral Damage - Analyzing the Telegram Ban in Ir f1](../sources/AI%20infrastructure%20security/2026-10-17/Censorship%20and%20Collateral%20Damage%20-%20Analyzing%20the%20Telegram%20Ban%20in%20Iran.md).
- Fifield and colleagues observe blocking delays of two to thirty-five days across six bridge-release batches. Address exposure, software release and blocking are different clocks; the results do not guarantee a survival window. [Detecting Censor Detection f2](../sources/AI%20infrastructure%20security/2026-10-17/Detecting%20Censor%20Detection.md).
- Durov said third-party clouds, VPNs and proxies kept Telegram partly accessible during Russia's April 2018 blocking. The founder account lacks measured provider-level migration, availability shares or audited recovery. [Durov on Telegram cloud services and proxies - April 2018 f1](../sources/AI%20infrastructure%20security/2026-10-17/Durov%20on%20Telegram%20cloud%20services%20and%20proxies%20-%20April%202018.md).
- Ensafi and colleagues observe blocked Tor bridges briefly accepting connections about every twenty-five hours. Controlled tests suggest a possible update/fail-open artefact, rather than intentional grace periods or national availability. [Examining How the Great Firewall Discovers Hidden Circumvention Ser f2](../sources/AI%20infrastructure%20security/2026-10-17/Examining%20How%20the%20Great%20Firewall%20Discovers%20Hidden%20Circumvention%20Servers.md).

- Ermoshina and Musiani describe Telegram's address changes, proxies and reliance on global hosting alongside large collateral blocklists; their interviews and contemporary reports explain evasion mechanisms without measuring a national retained-connectivity share or each provider transition. [Ermoshina 2021 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/The%20Telegram%20ban%20-%20How%20censorship%20made%20in%20Russia%20faces%20a%20global%20Internet.md).

## Views

## Contradictions

- ResidualBGP/probe responses coexisted with negligible sampled traffic during Myanmar’sFebruary 6 outage. Routing presence, infrastructure responsiveness and usable end-user access therefore do not conflict when they diverge. [Padmanabhan 2021 f3](../sources/AI%20infrastructure%20security/2026-10-16/A%20multi-perspective%20view%20of%20Internet%20censorship%20in%20Myanmar.md)

## Key numbers

The values above retain their source-specific dates, populations and cost or outcome definitions; they are not pooled.

## Open questions

No directly matching existing Q-note was located in the shared knowledge folder; the neighboring topics in Scope provide the current routes.

## Gaps

- The reviewed measurement records do not establish that all international paths, domestic services, satellites or independently hosted workloads stopped.

- No common clock joins the authenticated government/provider order, technical action, last successful user session and independently verified restoration.

- Country totals require explicit provider, mobile, protocol, geography and observation-point coverage; privileged residuals cannot be inferred directly from aggregate percentages.

- The Egypt revenue figure lacks direct access to the original2011estimate and is not a whole-economy causal loss measure.

## Sources

- [Censorship and Collateral Damage: Analyzing the Telegram Ban in Iran](../sources/AI%20infrastructure%20security/2026-10-17/Censorship%20and%20Collateral%20Damage%20-%20Analyzing%20the%20Telegram%20Ban%20in%20Iran.md) · tier 1 · paper · 2018
- [Characterizing Iran’s Phased National Internet Shutdown in 2025: A Progressive and Distributed Action](../sources/AI%20infrastructure%20security/2026-10-16/Iran%202025%20phased%20shutdown%20-%20Cui%20et%20al%20WWW%202026.md) · tier 1 · paper · 2026
- [Detecting Censor Detection](../sources/AI%20infrastructure%20security/2026-10-17/Detecting%20Censor%20Detection.md) · tier 1 · paper · 2017
- [Examining How the Great Firewall Discovers Hidden Circumvention Servers](../sources/AI%20infrastructure%20security/2026-10-17/Examining%20How%20the%20Great%20Firewall%20Discovers%20Hidden%20Circumvention%20Servers.md) · tier 1 · paper · 2015
- [How China Is Blocking Tor](../sources/AI%20infrastructure%20security/2026-10-17/How%20China%20Is%20Blocking%20Tor%20-%20Winter%20and%20Lindskog%202012.md) · tier 1 · paper · 2012
- [Iran's 'Stealth Blackout': A Multi-stakeholder Analysis of the June 2025 Internet Shutdown](../sources/AI%20infrastructure%20security/2026-10-16/Iran%20Stealth%20Blackout%20-%20June%202025%20multi-stakeholder%20measurement%20report.md) · tier 1 · report · 2025
- [The Telegram ban: How censorship “made in Russia” faces a global Internet](../sources/AI%20infrastructure%20security/2026-10-17/The%20Telegram%20ban%20-%20How%20censorship%20made%20in%20Russia%20faces%20a%20global%20Internet.md) · tier 1 · paper · 2021
- [Throttling Twitter: An Emerging Censorship Technique in Russia](../sources/AI%20infrastructure%20security/2026-10-17/Throttling%20Twitter%20-%20An%20Emerging%20Censorship%20Technique%20in%20Russia.md) · tier 1 · paper · 2021
- [A Comparative Look at Internet Shutdowns in Iran: 2019, 2022, 2025, and 2026](../sources/AI%20infrastructure%20security/2026-10-16/IODA%20-%20Comparing%20Iran%20shutdowns%20in%202019%202022%202025%20and%202026.md) · tier 2 · post · 2026
- [A Multi-Perspective Study of the Internet Shutdown in Iran](../sources/AI%20infrastructure%20security/2026-10-16/A%20Multi-Perspective%20Study%20of%20the%20Internet%20Shutdown%20in%20Iran.md) · tier 2 · paper · 2026
- [A multi-perspective view of Internet censorship in Myanmar](../sources/AI%20infrastructure%20security/2026-10-16/A%20multi-perspective%20view%20of%20Internet%20censorship%20in%20Myanmar.md) · tier 2 · paper · 2021
- [Analysis of country-wide internet outages caused by censorship](../sources/AI%20infrastructure%20security/2026-10-16/Analysis%20of%20country-wide%20internet%20outages%20caused%20by%20censorship.md) · tier 2 · paper · 2011
- [Behind Egypt's Communication Outage of 2011: Censorship and Economic Liberty](../sources/AI%20infrastructure%20security/2026-10-16/Behind%20Egypt's%20Communication%20Outage%20of%202011.md) · tier 2 · book · 2015
- [Digital and Telecom : Myanmar Infrastructure Monitoring](../sources/AI%20infrastructure%20security/2026-10-16/Digital%20and%20Telecom%20-%20Myanmar%20Infrastructure%20Monitoring.md) · tier 2 · report · 2022
- [From Stealth Blackout to Whitelisting: Inside the Iranian Shutdown](../sources/AI%20infrastructure%20security/2026-10-16/Kentik%20-%20Iran%20January%202026%20residual%20traffic%20and%20whitelisting.md) · tier 2 · post · 2026
- [Internet shutdowns cost countries $2.4 billion last year](../sources/AI%20infrastructure%20security/2026-10-16/Brookings%20-%20Internet%20shutdowns%20cost%20countries%202.4%20billion%20last%20year.md) · tier 2 · report · 2016
- [Iran Protests: OONI data confirms censorship events (Part 1)](../sources/AI%20infrastructure%20security/2026-10-17/Iran%20Protests%20-%20OONI%20confirms%20censorship%20events%20January%202018.md) · tier 2 · report · 2018
- [Isolation.. The cutting of communication during the January 2011 revolution](../sources/AI%20infrastructure%20security/2026-10-16/AFTE%20Isolation%20-%20Egypt%20shutdown%20orders%20and%20timing%20limitations.md) · tier 2 · report · 2018
- [Rising repression meets global resistance: Internet shutdowns in 2025](../sources/AI%20infrastructure%20security/2026-10-16/KeepItOn%20-%20Internet%20shutdowns%20in%202025%20annual%20report.md) · tier 2 · report · 2026
- [Shutdown season: the Q2 2025 Internet disruption summary](../sources/AI%20infrastructure%20security/2026-10-16/Cloudflare%20-%20June%202025%20Iran%20shutdown%20and%20staged%20restoration.md) · tier 2 · post · 2025
- [Shutdown Tracker Optimization Project (STOP)](../sources/AI%20infrastructure%20security/2026-10-16/Access%20Now%20STOP%20-%20Shutdown%20tracking%20methodology.md) · tier 2 · webpage · 2024
- [Starlink’s Resilience Despite Interference While Iran Moves Toward a Sustainable Isolation via the NIN](../sources/AI%20infrastructure%20security/2026-10-16/Filterwatch%20-%20Starlink%20survival%20and%20NIN%20disruption%20in%20January%202026.md) · tier 2 · post · 2026
- [The Cost of Internet Shutdowns in 2025](../sources/AI%20infrastructure%20security/2026-10-16/Top10VPN%20-%20Cost%20of%20Internet%20Shutdowns%20in%202025.md) · tier 2 · report · 2026
- [Three Case Studies on the Egyptian Disconnection](../sources/AI%20infrastructure%20security/2026-10-16/Three%20Case%20Studies%20on%20the%20Egyptian%20Disconnection.md) · tier 2 · post · 2011
- [TSPU: Russia’s Decentralized Censorship System](../sources/AI%20infrastructure%20security/2026-10-17/TSPU%20-%20Russias%20Decentralized%20Censorship%20System.md) · tier 2 · paper · 2022
- [What we know about Iran’s Internet shutdown](../sources/AI%20infrastructure%20security/2026-10-16/Cloudflare%20-%20Iran%20January%202026%20traffic%20collapse%20and%20brief%20university%20access.md) · tier 2 · post · 2026
- [Calling for a return to full mobile internet in Myanmar](../sources/AI%20infrastructure%20security/2026-10-16/Telenor%20and%20GNI%20-%20Myanmar%20mobile%20service%20whitelisting%20May%202021.md) · tier 3 · post · 2021
- [COST: The NetBlocks Cost of Shutdown Tool](../sources/AI%20infrastructure%20security/2026-10-16/NetBlocks%20COST%20-%20Cost%20of%20Shutdown%20Tool%20methodology.md) · tier 3 · webpage · undated
- [Data network restored in Myanmar](../sources/AI%20infrastructure%20security/2026-10-16/Telenor%20-%20Myanmar%20February%202021%20data%20shutdown%20order%20and%20restoration.md) · tier 3 · post · 2021
- [Iranians tap Musk’s Starlink to skirt internet blackout, sources say](../sources/AI%20infrastructure%20security/2026-10-16/Reuters%20-%20Starlink%20users%20remained%20connected%20during%20Iran%20January%202026%20blackout.md) · tier 3 · article · 2026
- [OECD e-Government Studies: Egypt 2013](../sources/AI%20infrastructure%20security/2026-10-16/OECD%20Egypt%202013%20-%20January%202011%20shutdown%20revenue%20estimate.md) · tier 3 · book · 2013
- [Pavel Durov: statement after 24 hours of Telegram blocking in Russia](../sources/AI%20infrastructure%20security/2026-10-17/Durov%20on%20Telegram%20cloud%20services%20and%20proxies%20-%20April%202018.md) · tier 3 · post · 2018
- [Perceiving Russian splinternet: 2025 trends through community sourced data](../sources/AI%20infrastructure%20security/2026-10-16/SplinterCon%20-%20Russian%202025%20shutdown%20testimony%20and%20measurement%20gap.md) · tier 3 · report · undated
- [Удар на уровне погрешности: как отразился на Telegram месяц блокировки](../sources/AI%20infrastructure%20security/2026-10-17/The%20Bell%20on%20Telegram%20audience%20after%20one%20month%20of%20blocking%20-%20May%202018.md) · tier 3 · article · 2018
