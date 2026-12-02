---
type: source
kind: paper
title: "How China Is Blocking Tor"
author: ["Winter, Philipp", "Lindskog, Stefan"]
issued: 2012-04-02
publisher: "arXiv"
link: "https://arxiv.org/abs/1204.0447"
arxiv: "1204.0447"
accessed: 2026-10-17
license: "USENIX educational/research noncommercial reproduction terms for conference edition"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How China Is Blocking Tor

**Provenance.** Read the [FOCI 2012 conference paper](https://www.usenix.org/system/files/conference/foci12/foci12-final2.pdf), titled *How the Great Firewall of China is Blocking Tor*. `bib` verifies the same work's April arXiv preprint under the shorter title retained above. The [USENIX record](https://www.usenix.org/conference/foci12/workshop-program/presentation/winter) dates the conference edition August 2012. Results mostly concern March 2012; §4.3 uses the 23 February consensus. Found by following active-probing citations.

**Who is behind it.** Karlstad University researchers working with Tor developers. Lindskog's work was supported by C-BIC 3, partly ERDF-funded. Circumvention research, with openly acknowledged uncertainty about public proxy operators and possible measurement bias.

## Facts
- From their Chinese VPS, a TCP-connection test reached “47 out of all 2819 (1.6%)” public relays in the 23 February 2012 08:00 UTC consensus (§4.3); after three days only one of those 47 remained reachable. Original measurement. The paper's 1.6% is reported as printed; relay counts are not traffic-weighted, and this is not a 98.4% user-loss estimate or a full Tor-circuit success rate. ^f1
- Seven of eight directory authorities were unreachable at the IP layer; blocked relay/bridge SYN-ACKs were dropped, while other ports and ping could remain reachable (§4.1). Exact unit: “IP:port tuples”. Original 2012 tests; the claim that this minimizes collateral damage is the authors' interpretation. ^f2
- In a two-port bridge experiment, a port that stopped accepting censor probes became reachable after “approximately 12 hours”, while the comparison port remained blocked (§4.2). Original controlled experiment, March 2012; this is a demonstrated expiry behavior, not a general maximum blocking duration. ^f3
- As of 24 March 2012, no TCP connection to the 13 bundled obfsproxy bridges succeeded: one appeared offline and 12 returned forged resets. A newly configured private obfsproxy bridge did establish circuits over several hours (§5.1). The authors describe “private obfsproxy bridges” as still undetected in this experiment. Original tests; not evidence that all private bridges were safe. ^f4
- Fragmenting the recognizable TLS cipher list avoided observed active scans in the tested setup (§5.2). They also deployed a server-side window-size tool to several bridges, which continued receiving Chinese users. Their description says “no performance implications” for the server-side approach, but gives no measured throughput distribution or sustained success percentage. Original experiments/operation account, 2012. ^f5

## Views
- Winter and Lindskog argue that fingerprint resistance matters in addition to secret addresses. A single recognizable client's connection could expose a bridge used by others; they present server-side fragmentation as easier to deploy than requiring every client to change (§5.2). Snapshot-specific reasoning, superseded in part by later studies. ^v1

## Summary
The study tests both public relay reachability and discovery of non-public bridges. Public entry infrastructure was heavily restricted from the main Chinese test site, while active scanning could turn a previously unknown bridge into a blocked IP:port after use. A controlled experiment showed that preventing the censor's confirming probes could allow a block to expire. Obfuscation also produced different outcomes for public bundled bridges and a newly created private bridge.

The key result is not a national user count: it is that endpoint discovery, protocol recognition and filtering granularity interacted. Shared ports could survive a port-specific block, and protocol fragmentation defeated the implementation then observed. The main vantage point was a data-center VPS in AS4808, supplemented by 32 public SOCKS proxies in 12 ASes; their ownership and representativeness were uncertain. Later papers document faster probing, changed protocol handling and eventual whole-address blocking, so the 2012 bypass should remain dated.

## Key numbers
- 47/2,819 public relays initially TCP-reachable; one of those 47 three days later: §4.3.
- About 12 hours until one protected port became reachable: §4.2.
- 13 bundled obfsproxy bridges failed TCP tests; one private bridge worked: §5.1.

## Methods and limits
TCP reachability and actual Tor circuits are distinguished above. February consensus time is explicit, but a separate precise scan date is not supplied. No national user/traffic fraction or total collateral-service count. See [[Examining How the Great Firewall Discovers Hidden Circumvention Servers]] and [[Detecting Censor Detection]].
