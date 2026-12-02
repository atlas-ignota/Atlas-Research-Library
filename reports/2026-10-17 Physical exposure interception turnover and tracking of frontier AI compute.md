---
type: research-report
source: chatgpt-deep-research
title: "Physical Exposure, Interception Risk, Hardware Turnover, and Observability of Frontier AI Compute"
issued: 2026-10-17
imported: 2026-10-17
areas: ["AI infrastructure security"]
agenda-prompt: 62
found-by: "codex-1"
written-by: "ChatGPT deep research; source check by gpt-6"
status: unreviewed
standing: noncanonical
---

# Physical Exposure, Interception Risk, Hardware Turnover, and Observability of Frontier AI Compute

## Source check

Matched to agenda/deep-research.md prompt 62, run 2026-10-17. Thirteen report claims checked against original sources, with parallel reading and root review. This is a sample of key claims, not verification of every sentence. Lost citation markers were removed; the recovered source inventory below replaces only identifiable references. Report conclusions remain the report's analysis.

### Verified, with attribution and scope

1. AWS's March direct-strike account and September single-zone UAE access-loss endpoint are supported by its [public event record](https://health.aws.amazon.com/public/currentevents). Bahrain also has a primary September regional access-loss assessment, stronger than the report's reliance on later secondary notices. See [[AWS Gulf drone strikes - Health Dashboard March to September 2026]]. Provider inability to restore access is not a count of physically destroyed media.
2. Ukraine's [December 2022 government release](https://www.kmu.gov.ua/en/news/amazon-web-services-nadaye-ukrayini-pidtrimki-na-75-mln-dolariv-na-hmarni-tehnologiyi-yaki-dopomagayut-stabilno-pracyuvati-cifrovij-derzhavi-ta-ekonomici) supports $75 million AWS assistance; not a quantified data-loss assessment. See [[Ukraine AWS migration and daily backups - Ministry December 2022]].
3. MUSCULAR private-link access is supported as contemporary document-based [Washington Post reporting](https://www.washingtonpost.com/world/national-security/nsa-infiltrates-links-to-yahoo-google-data-centers-worldwide-snowden-documents-say/2013/10/30/e51d661e-4166-11e3-8b74-d89d714ca4dd_story.html); see [[MUSCULAR - Washington Post disclosure October 2013]].
4. [IEEE MAC Privacy](https://1.ieee802.org/security/802-1aedk/) addresses traffic-correlation metadata beyond ordinary link confidentiality; the2023 amendment is a standard. See [[IEEE MAC Privacy - Metadata protections beyond basic MACsec]].
5. Meta's [2025 filing](https://www.sec.gov/Archives/edgar/data/1326801/000162828026003942/meta-20251231.htm) supports most server/network 5.5-year life and $2.92 billion depreciation reduction. It does not measure GPU mortality. See [[Meta Form 10-K 2025 - Five-to-five-and-a-half-year server lives]].
6. Amazon's [2024 filing](https://www.sec.gov/Archives/edgar/data/1018724/000101872425000004/amzn-20241231.htm) supports subset shortening to five years and about $920 million accelerated depreciation and related charges. See [[Amazon Form 10-K 2024 - Life extension reversal and early retirements]].
7. [Story of Two GPUs v4](https://arxiv.org/html/2503.11901v4) supports 1,056 GPUs / 11.7 million GPU-hours. Its5% spare result is a608-GPU / 2.2-hour-recovery simulation reaching99.9% job availability, not measured fleet retirement. See [[Story of Two GPUs - Resilience of Hopper H100 and Ampere A100]].
8. CoreWeave's [Q2 earnings transcript](https://s205.q4cdn.com/133937190/files/doc_financials/2026/q2/CRWV-US-CORRECTED-TRANSCRIPT-CoreWeave-Q2-2026-Earnings-Call-11August2026.pdf) supports an A100 contract into 2029; no evidence the same physical cards remain throughout. See [[CoreWeave Q2 2026 earnings call - A100 capacity contracted into 2029]].
9. Atoms's643 / approximately 37.9 GW values are its tracker estimates across lifecycle states, not measured operational load. See [[Atoms US Data Center Map - Footprint-estimated IT load]].
10. DC Atlas describes its figures as unaudited estimates; its commercial coverage claims do not validate recall. See [[DC Atlas Data Disclaimer - Capacity and evidence limits]].

### Partly supported or contradicted

11. **Saudi absence claim contradicted:** the [September 3 Semafor interview](https://www.semafor.com/article/09/03/2026/saudi-ai-firm-humain-to-launch-giant-global-vc-fund-this-year) attributes dispersal and hardening statements to HUMAIN CEO Tareq Amin. Engineering specifications and independent survival tests remain absent. See [[HUMAIN hardening and distributed facilities - Amin interview September 2026]].
12. **Epoch calibration claim incomplete:** [methodology](https://epoch.ai/data/data-centers-documentation/methodology) includes selected77–118% reference ratios and a model-derived80%-within-1.4× power bound. References partly tune/share model inputs; this does not establish blinded facility-discovery precision/recall. See [[AI data centers]].
13. **Compute Atlas historical count not authenticated:** live download snapshot is2,678 as ofOctober 17, while about-page/search snapshots differ. Scope includes mining and dedicated generation. See [[Compute Atlas - Public source-cited US facility dataset]].

### Sources retained and remaining limits

Three new tracker notes above; other checked works already held. Existing Yahoo commitments/completion, cloud MACsec scopes, company-life filings, chip-stock modelling, SAVRN, ERCOT and satellite-method notes cover many further references; duplicate works were skipped. Exact report references for customer news, several Gulf announcements, QKD, resale asking prices and CVE-2026-63925 could not be reconstructed or verified. The latter must remain unverified and distinct from held Linux nonce-wrap and Cisco MKA findings. Report's50/80/90% hardware-coverage dates are illustrative uniform-age assumptions, not observed bounds. Detailed source-by-source recovery inventory is in the lane log.

## Imported report

Answers deep-research prompt: 62. AI infrastructure security: strikes on data centres, interception between data centres, how long AI chips stay in service, and tracking data centres from outside

## Executive summary

This report follows the four research questions in the uploaded brief: military strikes on data centers, interception of traffic between data centers, accelerator service lives and fleet turnover, and the ability of outsiders to locate and characterize large AI facilities.  The strongest evidence comes from operators’ incident logs, SEC filings, government statements, standards bodies, technical papers, and trackers’ own documentation; where only press reporting or third-party estimates are available, that is identified explicitly.

The most important result is that **2026 provided a real-world demonstration that a hyperscale cloud region can suffer simultaneous physical damage to multiple facilities and, in at least one Availability Zone, permanent loss of access to resources and data that existed nowhere else**. AWS said drone strikes directly hit two facilities in its UAE region and that a nearby strike damaged a Bahrain facility, causing structural damage, power disruption, fires, and in some cases water damage from fire suppression. By September, AWS said it could not restore access to resources or data hosted exclusively in `mec1-az2`.  This is materially different from a conventional cloud outage: the chain ran from physical strike → loss of grid/generator power → facility impairment → regional service failures → months-long recovery → unrecoverable single-site data.

The Ukrainian experience provides an earlier state-on-state analogue. Microsoft says one of Russia’s early cruise-missile attacks targeted a Ukrainian government data center; Ukraine subsequently dispersed government workloads into public-cloud facilities elsewhere in Europe. Microsoft reported in 2022 that 16 of 17 Ukrainian ministries had migrated workloads outside the country, while Ukraine’s government said AWS had supplied $75 million in support to migrate state registers and other critical databases.  Public sources I found do **not** give a reliable server-by-server battle-damage assessment or prove that the March 2022 strike itself caused permanent government-data loss.

On interception, the 2013 Snowden disclosures remain the clearest precedent. Documents reported by *The Washington Post* and *The Guardian* showed NSA/GCHQ access to traffic on Google and Yahoo private inter-data-center links under MUSCULAR, while TEMPORA collected traffic from international fiber cables. Google had already begun accelerating encryption of its inter-data-center links after the first Snowden disclosures in September 2013; Yahoo said after the MUSCULAR story that it would encrypt all traffic between its data centers and reported that this had been completed by spring 2014.  Modern MACsec provides useful link confidentiality and integrity, but it is not equivalent to end-to-end application-layer protection of a model-weight object, and later IEEE work explicitly added privacy protection against metadata/traffic-correlation leakage.

On accelerator turnover, the public accounting evidence points to **roughly five-to-six-year depreciable lives for server-class infrastructure**, not a two-year wholesale replacement cycle. Microsoft moved servers/network equipment from four to six years; Alphabet moved servers from four to six and some network equipment from five to six; Meta now uses 5.5 years for most server/network assets; CoreWeave uses six years for technology equipment; Amazon is the important counterexample, having lengthened server life from five to six years in 2024 and then shortened a subset back to five in 2025 because of faster AI/ML technology development, while also taking about $920 million of accelerated depreciation for early server/network retirements in late 2024.  These are **accounting useful lives, not measured GPU physical lifetimes**.

Large-fleet studies establish that failures are frequent enough to matter operationally but do not establish typical retirement age. Meta says hardware failures accounted for more than 66% of Llama 3 training interruptions; a separate study of 1,056 A100/H100 GPUs over 11.7 million GPU-hours found substantial error-driven availability costs and estimated roughly 5% overprovisioning would be required in the modeled large-scale case.  Older accelerators also remain commercially useful: secondary markets actively list A100/H100 hardware in 2026, and reporting from CoreWeave’s earnings call says it has A100 capacity contracted into 2029.

Tracking is already good enough to identify and characterize many conspicuous frontier sites, but **the public evidence is much weaker on completeness and error rates than on individual-site estimation**. Epoch AI uses satellite imagery, cooling-equipment models, permits/regulatory filings, chip-availability assumptions, and operator disclosures to estimate operational IT load and H100-equivalent compute. Its current pages, for example, estimate Google Bristow at 238 MW of IT power and 210,000 H100-equivalents, Microsoft SAT40 at 75 MW and 65,000 H100-equivalents, and Meta Kuna at 152 MW and 173,000 H100-equivalents.  I found **no published Epoch precision/recall result, systematic “found/matched/missed” evaluation, or comparable error-rate benchmark**. Other open datasets explicitly warn that they are not censuses.

| Question | Best-supported answer | Important residual uncertainty |
|---|---|---|
| Can kinetic attacks materially compromise cloud/AI compute? | Yes. AWS documented structural damage, power loss, multi-AZ impairment and ultimately unrecoverable single-AZ data after the March 2026 Gulf strikes.  | Public reporting gives little detail about exact server destruction, storage-media survivability, or military hardening of most campuses. |
| Can private inter-data-center links be intercepted? | Yes. MUSCULAR and TEMPORA are documented precedents; major operators responded by encrypting links.  | Closed AI labs do not publicly document model-weight routes, transfer frequency, cryptographic protocol, or key custody in enough detail to audit them. |
| How quickly does a new chip-only control reach the fleet? | Public accounting lives imply a multi-year legacy tail—typically five to six years absent accelerated replacement.  | There is no good open global dataset separating shipped, installed, powered, and actively used accelerator stock by generation. |
| Can outsiders find frontier sites? | Many can be found and approximately sized by fusing satellite, permitting, power, and operator data.  | Public trackers lack a published, representative false-negative/false-positive benchmark; utility queues can be highly speculative. |

The event sequence relevant to all four questions is useful to keep in view:

```mermaid
timeline
    title Selected milestones in physical exposure and inter-data-center security
    2013-06 : TEMPORA cable-tapping disclosures
    2013-09 : Google accelerates encryption between data centers
    2013-10 : MUSCULAR interception of Google/Yahoo private links reported
    2014-03/04 : Yahoo reports inter-data-center encryption completed
    2022-03 : Russian missile attack reported against Ukrainian government data center
    2022 onward : Ukrainian state workloads dispersed into foreign cloud regions
    2026-03 : AWS facilities in UAE and Bahrain physically damaged
    2026-09 : AWS says some exclusively hosted UAE data cannot be restored
```

The timeline is based on the contemporary reporting and operator/government sources discussed below.

## Military strikes on data centers and the resulting failure modes

The AWS incident is unusually valuable because the operator’s status history distinguishes several stages that often get conflated: **a facility can be physically struck without immediate permanent data loss; power can be deliberately cut during firefighting; one Availability Zone can fail while the region continues serving traffic; a second zone failure can then push regional services past their design assumptions; and only months later can the operator determine which locally held resources are irrecoverable**.

| Time | Physical event | Power/cooling consequence | Service consequence | Data consequence |
|---|---|---|---|---|
| **March 1, 2026, approximately 4:30 a.m. PST** | AWS said objects struck the `mec1-az2` data-center facility in the UAE, causing sparks and fire.  | The fire department shut off both facility power and generators while fighting the fire.  | EC2 instances and zonal resources became unavailable; AWS initially directed customers toward the other UAE AZs.  | AWS did not initially report permanent data loss. |
| **March 1–2** | A second UAE Availability Zone became impaired; AWS later said two UAE facilities had been directly hit. A Bahrain facility suffered physical effects from a nearby drone strike.  | AWS reported structural damage and disrupted power; some fire-suppression operations caused additional water damage.  | EC2, S3, DynamoDB, Lambda, RDS, Kinesis, CloudWatch and management functions experienced degradation. AWS said S3 initially continued operating after `mec1-az2` was powered off but suffered high failure rates when the second UAE AZ was impaired.  | Still under assessment. AWS advised migration to another region for customers needing immediate recovery.  |
| **March 24** | Bahrain remained materially affected.  | AWS was still working around unavailable infrastructure.  | Amazon said it was helping customers migrate to alternate AWS regions and that many had already re-established operations elsewhere.  | No primary public Bahrain data-loss accounting was given in this March statement. |
| **April 30** | AWS described ME-CENTRAL-1 as having suffered conflict-related damage serious enough that it could not reliably support customer applications.  | Physical restoration was expected to take months.  | AWS strongly recommended moving all accessible resources elsewhere and restoring inaccessible resources from remote backups.  | The wording shows that not all local resources were accessible; recoverability was still being assessed. |
| **September 15** | Damage assessment had matured.  | — | Most affected customers, AWS said, had re-established operations elsewhere through backups or by copying still-accessible data.  | AWS said it was **unable to restore access to resources and data hosted exclusively in `mec1-az2`**.  |

There is a small timestamp inconsistency worth preserving rather than smoothing away: AWS’s later summary described `mec1-az2` as having been powered off at approximately 4:00 a.m. PST, while the detailed incident update says the objects struck at around 4:30 a.m. PST. The public record therefore supports the sequence and approximate time, but not minute-level chronology.

Secondary reporting identified customers including Careem, Hubpay, Alaan, Snowflake users, and several UAE banks as experiencing disruption.  I did **not** find a sufficiently detailed first-party incident report from those customers that independently reconstructs the AWS timeline or distinguishes local application failure from upstream telecom, payment-network, or regional infrastructure disruption. Those customer names should therefore be treated as reported outage observations, not as primary evidence that every failure was caused solely by AWS.

For Bahrain, Amazon’s March statement is primary and confirms migration activity, but later claims of unrecoverable exclusively hosted resources are most clearly available in press summaries of AWS’s subsequent status notices rather than in the March operator statement.  That distinction matters: permanent data loss should be attributed to AWS only where AWS explicitly says it cannot restore the data, rather than inferred from long downtime.

**Ukraine provides a different but complementary case.** Microsoft’s June 2022 lessons-from-Ukraine report says Russia targeted a Ukrainian governmental data center in an early cruise-missile attack and uses the incident to argue that concentrated on-premises computing was physically vulnerable. Microsoft says dispersing operations into public-cloud data centers across Europe helped the Ukrainian government maintain continuity under kinetic attack.  Microsoft separately said 16 of 17 Ukrainian ministries had migrated workloads outside the country by June 2022.  Ukraine’s Cabinet/Ministry of Digital Transformation said in December 2022 that AWS had provided $75 million in support for migration of state registers and critical databases to AWS cloud infrastructure.

| Ukraine source / link | Source type | What it establishes |
|---|---|---|
| **Microsoft, “Defending Ukraine: Early Lessons from the Cyber War”**  | Operator / technology partner | A Russian cruise-missile attack targeted a Ukrainian government data center; cloud dispersion abroad became a resilience measure. |
| **Microsoft follow-up on Ukraine resilience**  | Operator | Says cloud workloads distributed across Europe continued operating in the face of kinetic attacks on Ukrainian infrastructure. |
| **Microsoft EU account**  | Operator | Reports 16 of 17 ministries had migrated workloads outside Ukraine by mid-2022. |
| **Ukrainian government statement on AWS support**  | Government | Says AWS provided $75 million of support and assisted migration of state registers and vital databases. |
| **AFCEA account quoting Ukrainian cyber official Viktor Zhora**  | Secondary trade publication with named official source | Gives March 1, 2022 as the date of a cruise-missile strike on a data center and describes emergency movement/backups. This is useful corroboration but weaker than a contemporaneous battle-damage report. |

What is **not** in the public 2022 record I found is equally important: there is no authoritative inventory of how many physical servers were destroyed, how many storage devices survived, whether the strike caused any permanent loss of state data, or the exact restoration time for the struck government data center. The strongest documented outcome is therefore *continuity achieved through geographic migration*, not a quantified loss estimate.

The public record on the major Gulf AI campuses is much thinner on military engineering. Reuters reported in September 2026, citing people familiar with UAE planning, that the planned 5 GW Abu Dhabi AI campus was being reconsidered after the attacks, with options including a **network of more geographically dispersed facilities, underground or otherwise hardened elements, blast-resistant construction, electronic countermeasures, and drone/missile air-defense layers**. Reuters described these as options being considered, not a completed or officially specified defensive architecture. G42 told Reuters that project specifics were under continuing review against security, resilience and operational requirements.

The same reporting says the 1 GW Stargate UAE first phase, whose initial 200 MW was targeted for 2026, was likely to continue with modifications even as the broader 5 GW concept was reconsidered.  Because the hardening details come mainly from anonymous sources, they should be categorized as **reported planning**, not verified deployment.

For Saudi Arabia, the official material I found emphasizes scale, redundancy and ordinary data-center availability rather than protection against military attack. Saudi Arabia’s state news agency says stc/center3 and HUMAIN plan a joint platform of up to 1 GW for AI workloads; SDAIA’s Riyadh “Hexagon” development is described as a 480 MW, Tier-IV-oriented facility intended for high availability and operational readiness; PIF’s HUMAIN material describes large deployments of advanced NVIDIA GPUs and secure cloud infrastructure.  I found **no public Saudi government, HUMAIN, stc/center3 or Microsoft statement specifying missile interceptors, drone defense, blast walls, burial, or deliberate geographic dispersal as a military-resilience feature of those named AI deployments**. Microsoft’s Saudi Azure announcements similarly emphasize sovereign, secure and compliant regional infrastructure rather than kinetic hardening.

That leaves a clear evidentiary asymmetry: **UAE kinetic hardening is now discussed in credible reporting but has limited public engineering detail; Saudi AI-campus announcements provide substantial scale/availability information but essentially no specific military-hardening information in the sources reviewed.**

## Interception of inter-data-center traffic and protection of model weights

The MUSCULAR disclosures are particularly relevant to frontier-AI weight security because the reported intelligence access was not primarily an attack on a public-facing service endpoint. It exploited the fact that traffic on operators’ supposedly private backbone links was historically less protected than traffic crossing the public Internet. *The Washington Post* reported from Snowden documents that NSA and GCHQ collected data from internal Google and Yahoo data-center links under MUSCULAR; one document recorded 181,280,466 records sent for processing during a 30-day period.  The Post reported that the captured formats indicated collection *inside* the companies’ private clouds rather than ordinary interception of encrypted public-facing sessions.

Google’s security response predates publication of the specific MUSCULAR article. In September 2013, *The Washington Post* reported that Google was accelerating encryption of traffic moving among its data centers in response to the broader surveillance disclosures.  After MUSCULAR was published on October 30, Google chief legal officer David Drummond said Google had long been concerned about such interception, was extending encryption across more links and was outraged by reported interception of its private fiber.  Yahoo subsequently committed to encrypt all traffic between its data centers by March 2014, and reports in spring 2014 said inter-data-center traffic had been fully encrypted.

TEMPORA shows the wider layer at which interception can occur. *The Guardian* reported in June 2013 that GCHQ was tapping major fiber-optic cables, temporarily buffering content and retaining metadata longer, and sharing extracted material with the NSA. The reporting described large-scale collection from transatlantic and other international cable infrastructure rather than access limited to a single cloud operator.

| Source / link | Type | What was intercepted or changed |
|---|---|---|
| **Washington Post — MUSCULAR reporting**  | Contemporary reporting based on leaked intelligence documents | Traffic traversing internal Google/Yahoo data-center infrastructure; documents showed bulk content/metadata collection from private links. |
| **Guardian — MUSCULAR**  | Contemporary reporting based on leaked documents | Provides parallel account of collection and notes some ambiguity over whether “MUSCULAR” named the whole project or a processing component. |
| **Washington Post — Google encryption, September 2013**  | Contemporary reporting with company sources | Google accelerated encryption between its data centers after the surveillance disclosures. |
| **Google statement quoted after MUSCULAR**  | Named company statement | Google said it was expanding encryption on its links and denied providing governments routine access. |
| **Yahoo announcement / completion reporting**  | Company commitment plus contemporary verification/reporting | Yahoo committed to and then reported completion of encryption for inter-data-center traffic by spring 2014. |
| **Guardian — TEMPORA**  | Contemporary reporting based on leaked GCHQ documents | Large-scale interception from international fiber infrastructure, demonstrating that ownership or exclusivity of a terrestrial/subsea link does not remove physical-tap risk. |

MACsec is now one standard tool for protecting data-center interconnects. IEEE 802.1AE defines link-layer confidentiality, frame integrity and origin authenticity for Ethernet.  It is useful against passive interception on the protected Ethernet segment, but its protection boundary is the link/LAN architecture in which it is deployed; it does not by itself make a model checkpoint cryptographically end-to-end from the training process that writes it to the inference process that consumes it.

The evolution of the standard is also informative about residual information leakage. IEEE’s 2023 MAC Privacy Protection amendment adds mechanisms intended to obscure source/destination MAC information and reduce correlation based on frame characteristics such as size and timing.  Earlier MACsec confidentiality therefore should not be interpreted as concealing every useful traffic-analysis signal. The extended-packet-number amendment moved from the earlier 32-bit packet-number space to a 64-bit construction for very high-speed links.

Implementation and key management remain separate risks from the cryptographic primitive. NVD’s entry for CVE-2026-63925 describes a Linux MACsec/XPN replay-protection defect associated with lower packet-number wraparound that could permit captured frames to be replayed under the affected conditions.  A technical paper on securing high-speed link encryption also highlights dependence on the root-key provisioning/authentication system, including exposure from mishandled pre-shared credentials; the paper investigates QKD partly as an alternative key-distribution approach.  These are not demonstrations that properly implemented MACsec is cryptographically broken; they illustrate that **key custody, replay handling and metadata protection are part of the security boundary**.

For frontier-model weights, public disclosure is substantially less complete than it is for generic customer traffic.

CoreWeave’s 2025 Form 10-K is one of the more explicit infrastructure disclosures. It says its carrier-grade backbone connects data centers across North America and Europe over terrestrial and subsea fiber, supports **training, data replication and inference**, offers network access controls and encryption, and is used by large AI labs to connect multi-cloud inference infrastructure. It also describes storage systems intended for rapid model downloads and cross-cloud data movement.  What it does **not** say is whether a given frontier model’s weights are encrypted as a distinct object under keys controlled by the model developer, how checkpoints move between training and serving sites, or whether every transfer receives end-to-end application-layer authentication independent of backbone encryption.

OpenAI has publicly emphasized a different boundary: for its most capable proprietary models, model weights are not generally distributed to third parties; access is provided as a service, and OpenAI has described the weights as remaining within OpenAI and its technology-partner relationship with Microsoft rather than being supplied to ordinary API customers.  That materially reduces one dissemination channel but does not disclose the physical or cryptographic details of transfers *inside* the OpenAI/Microsoft deployment estate.

Anthropic has published confidential-inference research in which model weights can be stored encrypted and decrypted only into a trusted execution/loading environment.  The important qualification is that this is a **research architecture/proposal**, not a public attestation that every Anthropic production model weight currently travels and resides exactly that way.

Accordingly, the answer to the weight-transfer part of the research question is mainly a gap finding: **I found strong public disclosure that AI workloads, model downloads, data replication and inference traffic traverse inter-data-center and cross-cloud links, but no primary source from a leading closed frontier lab that publishes a hop-by-hop map of weight transfers among training clusters, inference regions and external partners together with the exact transport/application encryption and key-custody design.** CoreWeave’s filing is unusually informative about the network; OpenAI is informative about who receives weights; Anthropic is informative about what a stronger confidential-weight architecture could look like. None of them provides the complete chain needed for external verification.

For weight protection, this history favors a defense-in-depth interpretation: private fiber is not a sufficient trust boundary; MACsec can make link tapping much less useful; and the strongest design would additionally treat the weight file/checkpoint itself as a high-value cryptographic object requiring authenticated, ideally hardware-bound decryption at its destination. That last recommendation is an inference from the interception and confidential-inference evidence rather than a claim that current frontier operators uniformly follow it.

## Accelerator service lives, failures, resale, and turnover

The public-company filings are unusually useful because they put hard numbers on how operators expect server-class equipment to remain economically useful. They must not, however, be misread as measured GPU mortality curves. A useful-life estimate determines depreciation; a GPU can be retired before it is fully depreciated, remain productive after book depreciation, be transferred to another workload, or be resold.

| Company | Public accounting evidence | Change since 2022 | Interpretation |
|---|---|---|---|
| **Microsoft** | In July 2022 Microsoft changed estimated server and network-equipment lives from **4 to 6 years**, effective FY2023. It said the change increased FY2023 operating income by $3.7 billion.  | 4 → 6 years. Microsoft’s 2025 report still gives computer equipment a general range of 2–6 years.  | Strong evidence for a six-year accounting horizon for the server/network cohort; not GPU-specific. |
| **Alphabet** | In January 2023 Alphabet changed servers from **4 to 6 years** and certain network equipment from **5 to 6 years**. It expected about $3.4 billion lower 2023 depreciation on assets already in service.  | 4 → 6 for servers. | Accounting estimate covering servers generally, including but not isolating AI accelerators. |
| **Meta** | At end-2024, servers/network assets were generally **4–5 years**; Meta extended most to **5.5 years** effective January 1, 2025. Its 2025 filing says the change reduced 2025 depreciation by $2.92 billion.  | 4–5 → 5.5 years for most relevant assets. | Again server/network class, not a disclosed H100-specific retirement policy. |
| **Amazon** | Amazon moved servers from **5 to 6 years** in 2024, then moved a subset of servers/networking **6 → 5 years** effective 2025 because of the increased pace of technology development, particularly AI/ML. It also took about **$920 million** of accelerated depreciation/related charges in Q4 2024 for early retirement decisions.  Latest 2025 filing gives servers/network equipment **5–6 years**.  | First longer, then shorter for a subset. | Best public evidence that rapid AI technology turnover can cause retirement materially earlier than a previously extended accounting schedule. |
| **CoreWeave** | CoreWeave changed computing equipment used in data centers from **5 to 6 years** effective January 1, 2023; its 2025 filing gives “technology equipment” a six-year life.  | 5 → 6 years. | Particularly relevant because CoreWeave’s fleet is heavily AI/GPU-oriented, although the line item still covers “technology equipment,” not each accelerator SKU individually. |

The aggregate signal is therefore not “GPUs last exactly six years.” It is that the largest US cloud operators currently carry much of their server infrastructure on approximately five-to-six-year accounting schedules, while Amazon’s reversal demonstrates that AI-generation turnover can make some categories obsolete earlier.

The best fleet-reliability studies answer a different question: **how often installed GPUs or surrounding systems fail while they are still supposed to be in service**.

Meta’s 2025 engineering account says more than 66% of training interruptions observed in its Llama 3 experience resulted from hardware failures involving items such as SRAM, HBM, processing grids and network-switch hardware. Meta describes extensive fleet diagnostics, triage and proactive replacement as necessary because large synchronous training jobs can be interrupted by a single bad component.

A separate academic study of the NCSA Delta system analyzed A100 and H100 failures over roughly 11.7 million GPU-hours across 1,056 GPUs. It reports materially different failure behavior across GPU memory, GPU hardware and NVLink, and its large-scale availability modeling finds that roughly 5% overprovisioning can be necessary under the modeled reliability level.  An earlier Meta-led research study examined 11 months, roughly four million ML jobs and more than 150 million A100 GPU-hours across two clusters.

Crucially, these studies report **errors, node availability, job interruptions and repair/triage behavior—not a mean age at final GPU retirement**. A board that throws an HBM error and is replaced during training is not the same statistical event as an accelerator being permanently scrapped because its generation is economically obsolete. I found no open hyperscaler dataset that gives, by GPU generation, a Kaplan-Meier-like survival curve from installation through final retirement.

The secondary market confirms that economic retirement from a frontier cluster need not mean disappearance from the installed base. Clustermelt, which describes its figures as observed secondary-market asking ranges rather than binding offers, listed used H100 PCIe 80 GB cards at roughly **$28,000–$32,399** and A100 PCIe 80 GB at roughly **$9,951–$18,500** as of September 2026.  Other secondary-market trackers publish substantially different values depending on module form factor, provenance, lot size and whether the price is dealer, wholesale or public listing, which is why these figures should not be treated as a standardized depreciation index.  The robust conclusion is only that there is an active resale market for Ampere and Hopper accelerators in 2026.

There is also evidence of older-generation commercial service extending well beyond the front-line replacement cycle. Reporting from CoreWeave’s August 2026 earnings discussion says the company has an A100 contract running into 2029—nine years after the A100 generation’s introduction—and management said only a small portion of upcoming renewals concerned older hardware.  This is a reported management statement rather than fleet-wide measured life, but it is direct evidence against assuming that every A100 disappears once Hopper, Blackwell or Rubin becomes available.

The hardest part of the user’s question—**installed stock by chip generation**—remains poorly measured in open sources. Epoch AI does publish facility-level estimates derived from estimated IT power, chip efficiency, chip availability and known/estimated hardware deployments. Examples illustrate what such estimates can and cannot tell us:

| Facility | Epoch “current” estimate | Hardware attributed by Epoch | Metric meaning |
|---|---|---|---|
| **Google Bristow, Virginia** | **238 MW IT power; 210k H100-equivalents**.  | TPU v5e, v5p, v6e and v7.  | Estimated installed/operational AI compute at one site, not shipments. |
| **Microsoft SAT40, Texas** | **75 MW IT power; 65k H100-equivalents**.  | NVIDIA H100 and B300; Epoch’s page estimates about 32.4k H100 and 12.8k B300 units.  | Model-derived site inventory, not operator-certified chip count. |
| **Meta Kuna, Idaho** | **152 MW IT power; 173k H100-equivalents**.  | Epoch estimates roughly 68.6k B300 chips.  | Site-level estimate. |
| **Google Mesa** | **183 MW IT power; 290k H100-equivalents**.  | TPU v6e and v5p.  | Again operational-site estimate, with hardware assignment inferred rather than audited. |

I did **not** find an open primary dataset that reliably partitions the *global* accelerator base by generation while separately reporting **chips shipped, chips installed, chips powered, and chips actually in productive use**. Industry shipment estimates cannot safely substitute for installed stock because inventories, unenergized campuses, spares, resale, exports, retirement and utilization all intervene.

For a hardware verification mechanism that exists only in newly manufactured chips, the filings allow a transparent—but deliberately simple—turnover bound. Under an artificial steady-state fleet with uniformly distributed ages and no growth, a five-year physical replacement life would put 50% of units onto post-change hardware after about 2.5 years, 80% after four years, and 90% after 4.5 years; a six-year life would imply about three, 4.8 and 5.4 years respectively. The five-to-six-year input is grounded in the accounting disclosures above, but **this calculation is mine, not a published estimate of real accelerator replacement**.

| Assumed steady replacement life | 50% of units replaced | 80% | 90% |
|---|---:|---:|---:|
| 5 years | 2.5 years | 4.0 years | 4.5 years |
| 5.5 years | 2.75 years | 4.4 years | 4.95 years |
| 6 years | 3.0 years | 4.8 years | 5.4 years |

For verification policy, the real trajectory could be much faster in **FLOP/s share** than in chip count because newer chips contribute more compute and the total fleet is expanding; it could simultaneously be slower in terms of eliminating **uncontrolled physical chips** because A100s and H100s can remain useful, move into lower-tier service, or be resold after leaving frontier clusters. The first proposition is an inference from generational performance and rapid capacity expansion; the second is directly supported by the resale and long-lived A100 evidence.  A credible coverage model therefore needs generation-specific shipments, retirement/resale flows and utilization—not merely depreciation schedules.

## How well outsiders can track frontier AI data centers

The current tracking ecosystem uses four distinct observability channels: **remote sensing, public permitting/regulatory records, electricity-system information, and operator disclosures**. They are complementary. Satellite imagery can show that a building and its cooling/electrical plant exist but cannot directly read the model weights or chip serial numbers inside; permits can reveal planned scale long before operation but may be filed through affiliates; utility requests expose intended electrical demand but include projects that never materialize; operator disclosures can resolve ownership and scale but are selective.

Epoch AI is presently the most directly relevant public tracker for frontier AI facilities. Individual facility pages state that timelines of IT power and AI compute are estimated using combinations of satellite imagery, cooling-equipment power models, structural similarity to known data centers, regulatory filings, chip-availability assumptions and chip efficiency.  Its “Satellite Explorer” pages explicitly describe using imagery, permits and public disclosures to track facility capacity and performance.

A useful example is Meta’s Sarpy County site. Epoch cites a Meta information sheet, follows construction in satellite imagery, identifies when the shell/electrical/cooling equipment appears complete, and then assigns an estimated operational date and about 80 MW of current IT load.  That is a good example of **matching** a remotely observed facility to an operator-disclosed facility. It is not, however, a quantitative validation showing that an 80 MW estimate is within a known error interval of metered IT load.

The open trackers differ substantially in scope and in what their “MW” field means:

| Tracker / dataset | Coverage and method | Capacity metric | Stated limitations / validation |
|---|---|---|---|
| **Epoch AI frontier-data-center / GPU-cluster data** | Satellite imagery plus public disclosures, permits/regulatory records, cooling models, structural analogies, chip availability and efficiency.  | Primarily estimated **IT power** plus H100-equivalent compute and 8-bit OP/s on facility pages.  | I found no published representative precision/recall or MW-error distribution. Individual pages expose assumptions and sources, which permits case-by-case checking. |
| **Compute Atlas** | Open US dataset with **2,306 facilities as of October 1, 2026**, each intended to be backed by a public source such as a permit, press release, rate case or county agenda.  | Source-dependent facility/power attributes. | Explicitly says it is **“not a census”**, that absence is not evidence of nonexistence, and that coverage skews toward recent development because the public record is richer there.  |
| **Atoms / IM3-derived US map** | About **643 US facilities above 5 MW**, combining the PNNL/IM3 atlas and OpenStreetMap with public filings.  | About **37.9 GW estimated IT load**, derived chiefly from building footprint and assumed power density/PUE, not measured consumption.  | Explicitly excludes small enterprise sites, military/government sites and some very recent or obscured projects; says actual load may differ significantly, particularly for newer high-density AI sites.  |
| **SAVRN permits/power tracker** | Aggregates data-center and substation permits, ISO/RTO queues, EIA planned generation, NRC and EPA-related records; said it held **9,584 records from 16 public sources** in September 2026.  | Mix of permit values, generation MW and grid-request MW. | Many queue records have no coordinates; source categories cannot be treated as confirmed operational sites.  |
| **DC Atlas** | Commercial/open interface claiming thousands of facilities across 200+ markets and continuous status updates.  | Facility power plus grid utility and other design fields. | Public landing pages do not provide a representative false-positive/false-negative study or error bars comparable to what would be needed for treaty-grade verification. |

The largest measurement trap is to equate **requested grid capacity with existing compute**. Texas illustrates the scale of the problem. By June 2026, ERCOT was monitoring more than **438 GW** of large-load requests, with roughly 89% attributed to data centers, while introducing its “Batch Zero” framework for requests at or above 75 MW.  A queue containing hundreds of gigawatts plainly cannot be interpreted as hundreds of gigawatts of currently installed AI IT load; it includes overlapping, speculative, delayed and pre-construction projects. The appropriate use of such a queue is as a **lead generator and upper-bound indicator**, followed by permitting, construction and energization checks.

For verification work, four MW concepts should therefore remain separate:

| Metric | What it actually means | Suitable use |
|---|---|---|
| **Current IT load / IT power** | Power available to, or estimated for, computing/network/storage equipment inside an operational facility; Epoch and footprint-based trackers often try to estimate this.  | Closest public proxy for active compute, though still model-dependent. |
| **Grid connection / large-load request** | Requested service from a utility or system operator.  | Early-warning signal; **not proof of construction or operation**. |
| **Announced campus capacity** | Developer/operator target, often for a multi-year buildout. Epoch explicitly distinguishes current from projected power.  | Future-capacity forecast; should not be added to current load. |
| **Generator/on-site-generation MW** | Backup or primary electrical generation capability reported in air permits or energy filings. | Helpful for identifying high-power facilities and resilience architecture, but it is not automatically equal to IT load because redundancy, derating, cooling and non-IT loads intervene. |

The “found / matched / missed” evidence requested in the brief is incomplete.

**Found facilities** are easy to demonstrate: Epoch’s current directory contains specific sites whose construction state, cooling infrastructure and likely chip generation can be followed across satellite images. Google Bristow, Meta Aiken, Microsoft SAT40 and others have current images and model-derived power/compute estimates.

**Matched facilities** can also be demonstrated case-by-case where a tracker ties the imagery to a named operator announcement or permit. Meta Sarpy is one such example, because Epoch identifies Meta’s own information sheet among its sources.  Meta Bowling Green is another case where Epoch combines regulatory filings, imagery and structural analogues to characterize a specifically named Meta build.

**Missed facilities cannot be quantified from the public documentation I found.** Compute Atlas explicitly says its dataset is curated rather than census-like, and Atoms explicitly names classes it misses—military/government facilities, small sites, some recent builds, and facilities obscured through shell entities or insufficient public footprint data.  That is good methodological transparency, but it is not a measured recall rate.

This is the principal gap for agreement verification. A tracker can be impressive at estimating a known 100–500 MW project and still have unknown performance at discovering a deliberately undeclared facility. The open literature and tracker documentation reviewed here do not yet provide the kind of blinded evaluation one would want: a government/operator register frozen at date *t*, tracker predictions produced without access to that register, and subsequent scoring of true positives, false positives and missed sites across several jurisdictions.

## Implications for model-weight security and AI-agreement verification

The source record supports several fairly strong conclusions without requiring assumptions about classified capabilities.

First, **“multiple Availability Zones” should not be equated with immunity to military attack**. The UAE case showed two AZs in one AWS region becoming significantly impaired during the same conflict and eventually produced irrecoverable data in at least one zone. AWS’s own operational recommendation was cross-region migration and restoration from remote backups.  For frontier-model weights, that argues for geographically remote recoverability—but remote copies simultaneously enlarge the number of locations and transfers that must be defended against theft. Resilience and secrecy therefore pull in partly opposite directions.

Second, **private network ownership is not an adequate confidentiality argument**. MUSCULAR is a historical demonstration that traffic considered internal to large cloud operators can be accessed at fiber/interconnection points.  MACsec materially improves this situation on protected links, but the existence of later MAC-privacy extensions, key-management dependencies and implementation vulnerabilities supports treating it as defense in depth rather than as the sole weight-protection mechanism.  For particularly valuable model weights, an externally auditable architecture would ideally make the weight object itself unintelligible until authenticated hardware at the authorized destination releases or consumes it—conceptually closer to Anthropic’s confidential-inference research than to reliance solely on an encrypted backbone.

Third, **a verification mechanism added only to newly manufactured accelerators has a meaningful legacy-hardware tail**. Five-to-six-year accounting schedules across Microsoft, Alphabet, Meta, Amazon and CoreWeave, Amazon’s explicit early-retirement exception, a functioning secondary market and continued A100 commercial use all argue against assuming that existing unrestricted accelerators disappear within one or two product generations.  A policy depending on new-chip hardware roots should therefore either tolerate a multi-year transition or pair them with controls covering legacy chips.

Fourth, **compute-share coverage and chip-count coverage are different quantities**. A small number of much newer accelerators may provide a majority of effective training FLOP/s before they constitute a majority of physical devices, while old cards can persist in inference, smaller training jobs and resale markets. Epoch’s practice of converting heterogeneous hardware into H100-equivalent compute is useful precisely because raw chip counts can be misleading.  Any hardware-mechanism rollout forecast should report at least three denominators: physical devices, installed accelerator FLOP/s, and actually utilized accelerator FLOP/s.

Fifth, **open-source facility tracking is already strong enough to narrow a search space but not strong enough, on the public evidence, to certify absence**. Satellite trackers can find enormous cooling plants and building expansions; permits reveal generators, substations and construction; utility systems reveal requests for hundreds of megawatts; operator announcements resolve ownership.  Yet the trackers themselves acknowledge incomplete coverage, and no representative precision/recall benchmark was found.  For an agreement-monitoring regime, the defensible approach is therefore fusion rather than reliance on a single atlas: satellite imagery + local permits + generator/air filings + utility large-load records + corporate disclosures + any mandatory government register.

The research gaps are unusually concrete:

| Gap | What would materially improve the evidence |
|---|---|
| **AWS/customer-level incident reconstruction** | First-party customer postmortems stating outage start/restore times, which AZ/region their resources occupied, whether backups were available, and whether any customer data was permanently lost. |
| **Kinetic hardening of Gulf AI campuses** | Engineering or procurement documents specifying stand-off distances, blast design, underground construction, redundancy between campuses, counter-UAS systems and which entity owns the air-defense responsibility. Reuters currently provides the strongest UAE reporting, but much of it rests on anonymous sources.  |
| **Production model-weight transit** | Frontier-lab security architecture stating where checkpoints are written, how they are replicated to serving regions, who controls encryption keys, whether cloud partners can decrypt them, and whether transfers are cryptographically bound to authorized hardware. The surveyed operator documents do not disclose this end-to-end.  |
| **GPU physical retirement curves** | An operator study giving installation date, repair episodes, final decommission date, disposition/resale and reason for retirement by GPU SKU. Existing fleet studies measure failures/jobs rather than economic end of life.  |
| **Global installed stock by generation** | Reconciliation of manufacturer shipments with operator installations, inventories/spares, exports, secondary sales and retirements, with separate “shipped / installed / energized / in use” columns. Current public site-level estimates do not provide this globally. |
| **Tracker validation** | A blinded comparison between tracker outputs and a complete government/operator register, reporting facility-level precision, recall, geolocation error, status error and MW-estimation error. Current open datasets explicitly acknowledge incompleteness but do not quantify it.  |

Overall, the evidence is strongest on **what can go wrong once infrastructure is known and exposed**: AWS shows that modern hyperscale facilities can suffer physical damage, regional control/data-plane degradation and permanent local data loss; Ukraine shows the value of geographic cloud dispersion; MUSCULAR/TEMPORA show why “private” links should still be cryptographically protected; and company filings show why old, pre-mechanism chips will remain relevant for years.  It is weakest on the two quantities most important for verification design: **the true distribution and retirement rate of the world’s installed accelerator stock, and the false-negative rate of open methods for discovering intentionally undeclared large compute facilities**.
