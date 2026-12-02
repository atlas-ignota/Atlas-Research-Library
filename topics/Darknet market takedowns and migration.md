---
type: topic
title: "Darknet market takedowns and migration"
areas: ["AI infrastructure security"]
updated: 2026-10-13
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Darknet market takedowns and migration

**Scope.** This note covers how long takedowns of darknet drug markets held (AlphaBay and Hansa in Operation Bayonet, 2017; Hydra, 2022; Archetyp, 2025, and Abacus after it), how buyers and vendors migrated, how trust and reputation moved with them, and what happened to revenue. METR uses darknet takedowns as its comparison class for shutting down rogue AI replicators, so this bears on the defensive-equilibria step of AI infrastructure security. Related notes:
- [[Botnet and malware takedowns]]: botnets, and command channels moved onto blockchains (Glupteba, Kimwolf).
- [[Takedown and sinkhole infrastructure custodians]]: who runs takedown infrastructure.
- [[Autonomous replication and persistence of AI agents]]: the attacker and defender clocks this comparison is meant to inform.
- [[Catastrophe analyses of rogue AI deployments]] and [[Routes to a rogue AI deployment]]: where METR's assumption is used.

**Read this first.**
- **Agency releases give dates, not durability.** The FBI, BKA and Europol describe their own operations on the day. They supply investigation and action dates but no measured suppression.
- **Blockchain-analytics vendors supply most post-takedown figures.** Chainalysis and TRM measure Bitcoin flows using their own proprietary wallet labels, and both sell the product. Monero and off-chain payments are invisible to them.
- **Three academic studies share data and authors.** ElBahrawy (2020), Nadini (2022) and Fonseca dos Reis (2024) all use Chainalysis-attributed Bitcoin data and share authors. They are different analyses, not independent replications. None has ground truth for who an entity is.
- **"Recovery" means different things. Do not merge them** ([L12] in `lessons/AI infrastructure security.md`):
  - investigation time;
  - closure of one service;
  - rebound of aggregate trading;
  - recovery of supplier networks.
- **Most measurements end before 2021.** Hydra (2022) and Archetyp (2025) have only vendor and journal-synthesis evidence, with no migration cohort.
- **Closures are pooled.** ElBahrawy and Nadini pool police raids with exit scams and voluntary closures.

## Bottom line

- **Investigations take months to years; the action takes days.** METR's "close to a year or more" is the length of investigations, not of outages ([METR 2024 f12](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md)).
- **Seized services stayed down.** Hydra was still inoperable more than a year later. The original AlphaBay never returned, though a new version under the brand ran from 2021 to February 2023.
- **Trading moved within days.** Across 24 closure episodes from 2011 to 2019, aggregate traded volume rebounded after a median of 3 days. After Hydra, one successor held 65.2% of observed turnover 18 days later.
- **Some damage lasted years.** After Bayonet, cross-market sellers fell 99% and their network stayed fragmented through February 2021. Market revenue in 2023 was still below 2021.
- **Three things carried continuity:**
  - markets that were already running;
  - reputations tied to portable PGP keys;
  - direct buyer–seller relationships formed around the markets.
- **What this means for the AI analogy (organizer inference).** The markets' continuity rested on human trust, reputation and customers. Whether a rogue AI population depends on anything comparable is untested, so the analogy cuts both ways.

## Facts

**Investigation and action**

| Fact | Sources | How well established |
|---|---|---|
| **AlphaBay and Hansa: months of planning.** Coordinating the two takedowns "required months of planning". AlphaBay's servers were "seized worldwide" in early July 2017, and its administrator, Cazes, was arrested on 5 July 2017. | [FBI f1](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md) | Agency release, 20 July 2017; no start date for the investigation |
| **Hydra: about seven to eight months.** BKA and ZIT investigated "seit August 2021". German-hosted servers were seized on 5 April 2022, with 543 bitcoin worth about €23 million. | [BKA f1](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md) | Agency release; no exact start day |
| **Archetyp: years of investigation, a three-day action.** Action ran "Between 11 and 13 June" 2025 after "years of intensive investigative work". Dutch infrastructure went offline and the administrator was arrested in Barcelona. | [Europol f1](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md) | Agency release; Eurojust corroborates the dates and arrests |
| **METR's comparison class is investigation time.** METR says major darknet investigations (Onymous, Bayonet, DisrupTor, DarkMarket) "each lasted for close to a year or more" and "generally aimed to shut down only a few internet services". codex-1's reread confirms this is investigation length, not time to remove a newly found host or keep an ecosystem down. | [METR 2024 f9](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md), [f12](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md) | METR's summary; it cites no case documents |

**How long the seized services stayed down**

| Fact | Sources | How well established |
|---|---|---|
| **Hydra stayed down.** As of October 2023, Hydra had been "inoperable for more than a year". | [Goonetilleke f1](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) | Journal synthesis; not monitored uptime |
| **AlphaBay's brand came back after four years.** AlphaBay closed in 2017, "reopened in 2021" and operated until "February of 2023". The relaunch is a new iteration, not the seized servers. | [Chainalysis 2024 f2](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) | Vendor's historical account; Flashpoint treats continuity of the administrator as claimed |
| **Abacus, the main successor to Archetyp, failed within weeks.** Abacus had its "largest ever monthly sales volume" of $6.3 million in June 2025, after Archetyp's seizure. Daily Bitcoin deposits then fell from an average of $230,000 (1–27 June) to $13,000 (28 June–10 July), and its infrastructure disappeared in early July. | [TRM f1](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md) | Vendor; Bitcoin only. TRM estimates Monero was two-thirds to three-quarters of volume |

**How fast activity moved**

| Fact | Sources | How well established |
|---|---|---|
| **Aggregate trading rebounded in days.** The study covers 31 Bitcoin markets and 24 closure episodes, June 2011–July 2019. Aggregate traded volume rebounded after a mean of nine days and a median of three days, measured as a trend reversal (MACD), not a return to the exact earlier level. 75% of closure events rebounded in under ten days; the longest took 69 days (Silk Road). | [ElBahrawy f1](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) | Peer-reviewed; Chainalysis data; pools raids, scams and voluntary closures; full text and supplement in library |
| **Migrants were the heavy traders, and they converged.** Five days after closure, the median normalised returning-user statistic was 0.85; this is not 85% of customers returning. Migrants had about ten times the observed volume of non-migrants. In week one, one market absorbed 66.1% ± 16.1 of migrants on average; 4% went to several. | [ElBahrawy f4](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [f5](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [f6](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) | Same study; migrants exclude users already at the destination |
| **AlphaBay users went to Hansa, then to Dream.** After AlphaBay closed, "users and vendors flocked to Hansa Market". Dream's forum registrations rose from about 20 a day to "more than 60" from July 2017, with peaks of 180. 220 new Dream vendors registered between 1 July and 1 September 2017. | [FBI f3](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md), [van Wegberg f1](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md) | Agency observation; workshop paper; registrations are not sales |
| **Hydra: revenue collapsed at once; a successor dominated within 18 days.** All-market daily revenue fell "from $4.2 million" to $447,000 right after the closure (an 89.4% fall). OMG reached "65.2% on April 23", 18 days after the seizure, and "several Hydra vendors migrated to OMG". | [Chainalysis Hydra f1](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md) | Vendor; share of observed turnover, not customer retention |
| **Hydra: forums in days, small markets in weeks.** Trading moved to forums in the "initial days", and small markets grew over "the following weeks". | [Goonetilleke f2](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) | Journal synthesis repeating journalism and Chainalysis |

**What lasted: suppliers, trust and revenue**

| Fact | Sources | How well established |
|---|---|---|
| **Cross-market sellers never recovered within the data.** After Bayonet, sellers active on several markets fell 99% by the end of Q1 2018 and stayed low; "only two survive by the end of the second quarter of 2018". In their network, links between markets "almost vanished", a change that "persists until the end of the observed period" (February 2021). | [Fonseca dos Reis f1](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md) | Peer-reviewed; roles inferred with "no ground truth" ([f5](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md)); disappearing is not proof of retiring; full text in library |
| **Buyers recovered faster than sellers.** The network of buyers using several markets had "fully recovered by 2019". Direct seller-to-seller links recovered during 2019–2020. | [Fonseca dos Reis f4](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md) | Same study |
| **Hansa's covert takeover hit vendor identities.** 40% of new Dream vendors were traced to AlphaBay; the identifiable Hansa-only flow was "near absent" at 2%. Of linked migrants, "two-thirds" kept their identifiers; 20% changed a PGP key, 8% a username and 6% both. | [van Wegberg f3](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md), [f4](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md) | Workshop paper; shares of new Dream vendors, not of all Hansa vendors; denominators inconsistent |
| **Trust shifted toward reputable vendors.** On Dream (2,122 vendors), Hansa's closure raised the revenue gap between five-star and four-star vendors by an estimated 32.5 percentage points. Dream's volumes "more than doubled" over the next year without more vendors. | [Chua f1](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md) | Single-author workshop paper; feedback dates backdated by assumed shipping delays; data gap Oct 2017–Apr 2018 |
| **Revenue stayed below the Hydra-era peak.** Markets and fraud shops received "$1.7 billion" in 2023, still below 2021. | [Chainalysis 2024 f1](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) | Vendor; annual totals give no recovery date |
| **Hydra's recovery is disputed.** TRM and Chainalysis give conflicting recovery estimates, and wallet attribution is uncertain. The "24% more Bitcoin deposits" figure repeats TRM. | [Goonetilleke f3](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) | Journal endnote; not independently measured |

**What carried continuity**

| Fact | Sources | How well established |
|---|---|---|
| **Reputation travelled with PGP keys.** Grams linked accounts through "PGP keys". After the 2015 closures of Agora and Abraxas, 53% of 2,392 sellers reappeared with the same key. Prior reputation predicted same-identity migration (odds ratio 1.689, p < .001). AlphaBay data: 7,593 sellers, scraped June–July 2017 before the seizure. | [Norbutas f1](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md) | Peer-reviewed; association; covers "38.2%" of historical listings ([f4](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md)); selects sellers who kept keys |
| **Direct relationships survived closures.** 137,667 stable pairs (106,648 entities) exchanged $1.5 billion: 1.7% of pairs and 5% of direct user-to-user volume. Across "33 closure events", stable pairs' volume was "only marginally affected" while other pairs' activity stopped; within weeks stable pairs carried more volume. | [Nadini f1](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md) | Peer-reviewed; products and roles unknown; closures not all police actions |

## Five clocks, not one

codex-1 proposed recording five endpoints separately (logs/codex-1.md, 2026-10-12): investigation, action, closure of the service, rebound of activity and lasting suppression. Arranged that way, the record reads:

| Clock | What the record shows | Sources |
|---|---|---|
| Investigation and preparation | Months (AlphaBay–Hansa; Hydra about 7–8 months) to years (Archetyp) | [FBI f2](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md), [BKA f1](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md), [Europol f2](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md) |
| Action | Days: 5 July 2017; 5 April 2022; 11–13 June 2025 | [FBI f1](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md), [BKA f2](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md), [Europol f1](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md) |
| Closure of the seized service | Over a year (Hydra); original AlphaBay never back; brand relaunched after four years | [Goonetilleke f1](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md), [Chainalysis 2024 f2](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) |
| Rebound of aggregate activity | Days to weeks: median 3 days (2011–19); successor at 65.2% in 18 days (Hydra) | [ElBahrawy f2](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [Chainalysis Hydra f2](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md) |
| Lasting suppression | Partial: seller network fragmented to 2021; 2023 revenue below 2021 | [Fonseca dos Reis f3](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md), [Chainalysis 2024 f1](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) |

METR's "about a year" belongs to the first row only. codex-1's reading (lane inference, logs/codex-1.md 2026-10-12): the studies "do not make enforcement pointless". They find lost participation, identity rebuilding, concentrated suppliers and lasting network damage alongside growing successor activity. None measures eliminating every useful copy of an independently operating model.

Organizer inference: the continuity mechanisms above (alternatives already running, portable identities, direct relationships) are human-market assets. The van Wegberg note's own reading is that trust damage from a covert takeover "cannot be assumed to affect software replicas that can copy state and credentials cheaply". The darknet record therefore bounds the AI case only loosely: it supports fast rebound of activity and long closure of individual services, not any particular time to suppress a replicating AI population.

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| ElBahrawy et al. | The ecosystem is resilient because relatively active users migrate in a coordinated way. Destinations follow market size and shared users, within language boundaries. | Peer-reviewed; observational; Chainalysis co-authors | [ElBahrawy v1](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) |
| Fonseca dos Reis et al. | Aggregate resilience can hide lasting structural change. Demand supports continuity more than suppliers' quick response. | Peer-reviewed; heuristic roles | [Fonseca dos Reis v1](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md) |
| Nadini et al. | Durable direct relationships form a decentralised backbone beyond the markets, so enforcement analysis should look at users as well as services. | Peer-reviewed; goods traded unknown | [Nadini v1](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md) |
| Norbutas, Ruiter, Corten | Portable reputation gives experienced migrants an advantage and helps markets recover; a stable cryptographic identity lets cooperation outlast a market's failure. | Peer-reviewed; no post-takedown durations | [Norbutas v1](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md) |
| van Wegberg and Verburgh | Unlinked new identities after Hansa may be vendors abandoning reputations for fear of police; they could also be real newcomers. Stronger disruption than a simple closure is a preliminary claim. | Workshop paper; TNO, law-enforcement framing | [van Wegberg v1](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md) |
| Chua | Covert impersonation damaged trust and concentrated sales among reputable vendors more than a simple closure would. | Single workshop paper; alternatives remain | [Chua v1](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md) |
| Goonetilleke, Knorre, Kuriksha | Fragmentation imposes search, trust and administrative costs; enforcement can limit dominant platforms without eliminating trade. | Journal; historical interpretation | [Goonetilleke v1](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) |
| Chainalysis | Hydra and OMG operators may overlap (not confirmed). No successor has matched Hydra's dominance; markets are fragmenting and specialising. | Vendor with proprietary attribution | [Chainalysis Hydra v1](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md), [Chainalysis 2024 v1](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) |
| TRM | Abacus probably ran an exit scam; a covert seizure remains possible. | Vendor | [TRM v1](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md) |
| FBI (McCabe); Europol (Lecouffe) | AlphaBay was a landmark operation; Archetyp's takedown disrupted a major drug supply line. | Agencies grading their own operations; no measured endpoint | [FBI v1](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md), [Europol v1](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md) |
| METR (2024) | Against "a typical darknet takedown", rogue agents can likely stay hidden using Tor. Against a counterterrorism-scale effort they would need their own fast-replacing proxy networks. | Evaluator; unnamed specialists; no data | [METR 2024 v6](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md) |

**Where they agree.**
- Closing a market does not end the trade; activity moves quickly to markets already running.
- Takedowns still impose costs: lost participants, rebuilt identities, damaged trust, fragmentation.
- Identity and relationships that outlive a platform are what carry continuity.

**Where they disagree.**
- **What "recovered" means.** ElBahrawy stresses quick resilience; Fonseca dos Reis, from the same group, stresses years-long structural damage. The two measure different endpoints.
- **Hydra's recovery.** Chainalysis and TRM give conflicting estimates.
- **Covert takeover versus closure.** Van Wegberg and Chua read the Hansa takeover as more damaging than a plain closure. Both papers call this preliminary or open to other explanations.

## Contradictions

- **Fast or slow recovery after Bayonet.** Aggregate volume rebounded in a median of three days ([ElBahrawy f2](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md)). The multiseller network stayed fragmented through February 2021 ([Fonseca dos Reis f3](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md)). Both can hold: they measure different things.
- **Hydra's recovery.** Chainalysis: drug-market revenue approached earlier levels later in 2022 without fully recovering ([Chainalysis Hydra f1](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md)). TRM: "24% more Bitcoin deposits" ([Goonetilleke f3](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md)). codex-1 read TRM's post and found its five-month comparison describes Hydra's first five months of 2022 as live, though Hydra closed on 5 April; Goonetilleke normalises it to five months before and after (logs/codex-1.md, 2026-10-12).
- **How METR's "year" is used.** METR's footnote is about investigations ([METR 2024 f12](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md)). [[Catastrophe analyses of rogue AI deployments]] earlier listed it as a takedown duration; that is now corrected.
- **Abacus: exit scam or seizure.** TRM leans to exit scam but does not rule out a covert seizure ([TRM v1](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md)).
- **AlphaBay's closure date.** Flashpoint dates it to June 2017; the FBI gives early July ([FBI f1](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md)). Use the FBI dates (logs/codex-1.md, 2026-10-12).
- **Inconsistencies inside single sources:**
  - Lost in the Dream: 40% AlphaBay, 2% Hansa and 8% both imply about 110 migrants, but the text says 131. It also gives 5 and 21 July in §1 and 4 and 20 July in §3. The final paper's 220-vendor cohort also differs from the 195 in preliminary 2017 coverage.
  - Reputation transferability: the prior-reputation incidence-rate ratio is 1.198 in the results prose and 1.138 in Appendix A2.
  - Emergence of decentralised trade networks: the market-meeting count is 37,192 in prose and 37,129 in Table 2.
  - Collective dynamics: the article counts 12 exit scams, 9 raids and 3 voluntary closures, while Supplementary Table S1 lists 11 scams and 10 raids ([ElBahrawy f1](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md); note's Methods and limits).
- Corrected 2026-10-12 after the fulltext pass: this note said "only two" links between markets survived in the multiseller network by Q2 2018. In the paper, "only two" counts the multisellers left at the end of Q2 2018; the links between markets "almost vanished" ([Fonseca dos Reis f3](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md)). The Facts row and Key numbers are fixed.
- Corrected 2026-10-12 after the fulltext pass: Gaps listed full texts for ElBahrawy et al. (2020) and Fonseca dos Reis et al. (2024) as wanted; both are now in the library, ElBahrawy with its supplement.

## Key numbers

| Measure | Value | Source |
|---|---|---|
| Aggregate rebound after closure (2011–19) | Mean 9 days, median 3 days; 75% < 10 days; max 69 days | [ElBahrawy f2](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) |
| Migrants absorbed by one market, week one | 66.1% ± 16.1 | [ElBahrawy f6](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) |
| Hydra investigation | Since August 2021 (about 7–8 months to seizure) | [BKA f1](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md) |
| Hydra seizure | 543 BTC, about €23 million | [BKA f2](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md) |
| All-market daily revenue after Hydra | $4.2 million → $447,000 (89.4% fall) | [Chainalysis Hydra f1](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md) |
| OMG's turnover share 18 days after Hydra | 65.2% | [Chainalysis Hydra f2](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md) |
| Hydra closure | Inoperable > 1 year (as of Oct 2023) | [Goonetilleke f1](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) |
| Multisellers after Bayonet | −99% by end of Q1 2018; 2 multisellers left by end of Q2 2018 | [Fonseca dos Reis f2](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md) |
| New Dream vendors, Jul–Sep 2017 | 220 | [van Wegberg f1](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md) |
| Same-key migration, Agora/Abraxas | 53% of 2,392 sellers | [Norbutas f2](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md) |
| Stable direct pairs | 137,667; $1.5 billion | [Nadini f2](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md) |
| Five-star vs four-star revenue gap after Hansa | +32.5 percentage points | [Chua f2](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md) |
| Abacus after Archetyp | $6.3M record June 2025; daily deposits $230,000 → $13,000 | [TRM f1](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md) |
| Market and fraud-shop revenue, 2023 | $1.7 billion (below 2021) | [Chainalysis 2024 f1](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) |
| METR's darknet investigation length | "close to a year or more" each | [METR 2024 f9](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md) |

## Open questions

- Agenda item (AI infrastructure security): "How long did takedowns of dark-web markets and censorship-resistant services hold (AlphaBay and Hansa, Hydra, Archetyp, blockchain-hosted command channels), and what do studies of user and vendor migration show?" (covered 2026-10-12). The blockchain command-channel half is in [[Botnet and malware takedowns]].
- codex-1 follow-ups (logs/codex-1.md, 2026-10-12):
  - Which market-continuity mechanisms have close analogues in rogue-AI inference, and which can defenders remove faster than they are rebuilt?
  - Can independent data reconcile the Hydra recovery estimates, and measure migration into Monero or messaging apps after Archetyp?
- No `Q-` note in `20 knowledge/` bears directly on this.

## Gaps

- No migration cohort for Hydra or Archetyp. Archetyp took Monero only (BKA, linked from the TRM note), so Bitcoin-based measurement misses it.
- No count of vendors permanently deterred, as opposed to vendors who changed identity.
- No independent uptime monitoring of seized services; all closure durations are from syntheses.
- Every study is of human markets. None tests a takedown against a service run by software.
- Full texts: ElBahrawy et al. (2020, with its supplement) and Fonseca dos Reis et al. (2024) are in the library since 2026-10-12. Norbutas, Nadini and Goonetilleke still have none.
- Leads not read in full (logs/codex-1.md):
  - Van Buskirk et al. (2017), "The recovery of online drug markets following law enforcement and other disruptions";
  - Blais et al. (2025), on a police crackdown on online drug sales;
  - Décary-Hétu and Giommoni on Operation Onymous;
  - Soska and Christin (USENIX Security 2015);
  - TRM's "Eight Months After Hydra Shutdown" (read but not kept as a note).

## Sources

- [Collective dynamics of dark web marketplaces](../sources/AI%20infrastructure%20security/2026-10-12/Collective%20dynamics%20of%20dark%20web%20marketplaces.md) · tier 1 · paper · 2020
- [Identifying key players in dark web marketplaces through Bitcoin transaction networks](../sources/AI%20infrastructure%20security/2026-10-12/Identifying%20key%20players%20in%20dark%20web%20marketplaces%20through%20Bitcoin%20transaction%20networks.md) · tier 1 · paper · 2024
- [The Rogue Replication Threat Model](../sources/AI%20infrastructure%20security/2026-10-13/The%20Rogue%20Replication%20Threat%20Model.md) · tier 1 · "post" · 2024
- [Emergence and structure of decentralised trade networks around dark web marketplaces](../sources/AI%20infrastructure%20security/2026-10-12/Emergence%20and%20structure%20of%20decentralised%20trade%20networks%20around%20dark%20web%20marketplaces.md) · tier 2 · paper · 2022
- [Lost in the Dream? Measuring the effects of Operation Bayonet on vendors migrating to Dream Market](../sources/AI%20infrastructure%20security/2026-10-12/Lost%20in%20the%20Dream%20-%20Measuring%20the%20effects%20of%20Operation%20Bayonet%20on%20vendors%20migrating%20to%20Dream%20Market.md) · tier 2 · paper · 2018
- [Reputation transferability across contexts: Maintaining cooperation among anonymous cryptomarket actors when moving between markets](../sources/AI%20infrastructure%20security/2026-10-12/Reputation%20transferability%20across%20contexts%20-%20Maintaining%20cooperation%20among%20anonymous%20cryptomarket%20actors%20when%20moving%20between%20markets.md) · tier 2 · paper · 2020
- [Abacus Market Conducts Likely Exit Scam Amid Increasingly Unstable Western Darknet Marketplace Landscape](../sources/AI%20infrastructure%20security/2026-10-12/Abacus%20Market%20Conducts%20Likely%20Exit%20Scam%20Amid%20Increasingly%20Unstable%20Western%20Darknet%20Marketplace%20Landscape.md) · tier 3 · post · 2025
- [AlphaBay Takedown](../sources/AI%20infrastructure%20security/2026-10-12/AlphaBay%20Takedown%20-%20FBI.md) · tier 3 · article · 2017
- [Darknet Market Revenues Rise In 2023 As Markets Develop Role Specialization](../sources/AI%20infrastructure%20security/2026-10-12/Darknet%20Market%20Revenues%20Rise%20In%202023%20As%20Markets%20Develop%20Role%20Specialization.md) · tier 3 · post · 2024
- [Europe-wide takedown hits longest-standing dark web drug market](../sources/AI%20infrastructure%20security/2026-10-12/Europe-wide%20takedown%20hits%20longest-standing%20dark%20web%20drug%20market.md) · tier 3 · report · 2025
- [How Darknet Markets and Fraud Shops Fought for Users In the Wake of Hydra's Collapse](../sources/AI%20infrastructure%20security/2026-10-12/How%20Darknet%20Markets%20and%20Fraud%20Shops%20Fought%20for%20Users%20In%20the%20Wake%20of%20Hydra's%20Collapse.md) · tier 3 · post · 2023
- [Hydra: Lessons from the world's largest darknet market](../sources/AI%20infrastructure%20security/2026-10-12/Hydra%20-%20Lessons%20from%20the%20world's%20largest%20darknet%20market.md) · tier 3 · paper · 2023
- [Illegaler Darknet-Marktplatz ‘Hydra Market’ abgeschaltet](../sources/AI%20infrastructure%20security/2026-10-12/Illegaler%20Darknet-Marktplatz%20Hydra%20Market%20abgeschaltet.md) · tier 3 · report · 2022
- [Measuring the Deterioration of Trust on the Dark Web: Evidence from Operation Bayonet](../sources/AI%20infrastructure%20security/2026-10-12/Measuring%20the%20Deterioration%20of%20Trust%20on%20the%20Dark%20Web%20-%20Evidence%20from%20Operation%20Bayonet.md) · tier 3 · paper · 2021
