---
type: source
kind: paper
title: "Resilience in the Face of Disruption: Viewpoint on the CrowdStrike Incident in July 2024"
author: ["Dennis, Christopher R","Evans, Christopher S","Duckworth, Kathleen","Skinner, Misty McLawhorn","Hanna, John","Thompson, Tanya","Herring, Donette","Medford, Richard J"]
issued: 2025-09-02
publisher: "JMIR Medical Informatics"
link: "http://dx.doi.org/10.2196/69958"
doi: "10.2196/69958"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure", "Corporate cyberattack disruption and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Resilience in the Face of Disruption: Viewpoint on the CrowdStrike Incident in July 2024

**Provenance.** Published operator viewpoint, found through CrowdStrike recovery searches. DOI verified with bib. Read complete Europe PMC XML after publisher PDF returned empty and PMC HTML returned a browser challenge. Published article: https://medinform.jmir.org/2025/1/e69958/ ; earlier version: https://preprints.jmir.org/preprint/69958 (first posted December 12, 2024, per publisher). Full text: Resilience in the Face of Disruption - CrowdStrike at ECU Health - Full text.

**Who is behind it.** ECU Health information-services and clinical leaders, including pharmacists, nurses, physicians and executives, describing their own system. No conflicts declared. Timeline accuracy was validated by coauthor Tanya Thompson, not by external replication; no research dataset supplied.

## Facts
- Initial device reports arrived at 1:30 a.m. July 19; executive escalation at 3:40 a.m.; systemwide command opened 5:30 a.m. (Table 2). It closed at 8:18 a.m. July 20, about 30 hours 48 minutes after first reports (derived). The text calls this "approximately 30 hours later". Original operator chronology, as of published September 2025; all clocks are local. ^f1
- Frontline managers were called across units and asked to self-report machines, intended to "expedite the discovery process" (Role of Clinical Informatics). Original account; no timestamp for the last affected device discovered. ^f2
- Clinical informaticists labeled reported devices with sticky notes to "avoid duplicate reporting" (same section). Original workflow description; not a measured recall comparison. ^f3
- The authors report 8,647 BSOD events across roughly 14,500 endpoints, 729 devices needing hands-on work, and recovery of "most devices within 24 hours" (Timeline; Key Lessons Learned). Original operator counts; events, devices and complete restoration are different endpoints. ^f4

## Views
- The authors credit cross-trained informaticists and clinical relationships with recovery capacity, while acknowledging delayed executive escalation and proposing clearer roles, alerting and exercises (Key Lessons Learned; Changes Going Forward). No causal estimate or SBOM attribution. ^v1

## Summary
The case records how a geographically dispersed hospital system found and prioritized visible device failures. Operational teams used a parent incident with child tickets, phone calls to unit managers, embedded informaticists and physical labels. These methods supplemented technical recovery with a human discovery network. They matter for identifying which clinical workflows remain impaired even when core infrastructure appears available: the electronic health record itself stayed operational, but some endpoints and servers needed repair.

The documented clocks describe escalation, command-center operation and recovery of most devices. None establishes when the last affected endpoint entered the inventory or the fraction still missing from it. No initial dashboard export is compared with the final repaired-device list. A useful future evaluation would preserve those successive lists and independently inspect omitted devices.

## Key numbers
- First reports 1:30 a.m.; executive escalation 3:40 a.m.; command 5:30 a.m. July 19 to 8:18 a.m. July 20 (Table 2; f1).
- Approximately 14,500 endpoints; 8,647 BSOD events; 729 hands-on repairs (Timeline; f4).
- Existing clinical-informatics staff: 19 informaticists and 7 education specialists (Background). Staffing capacity, not additional incident hires.

## Methods and limits
Retrospective single-system viewpoint. The authors declare that no datasets were generated or analyzed for the article. It gives no independent completeness check, SBOM use, inventory comparator or discovery-time distribution. Its conversion of event count to about 60% of devices is not independently reconciled here.

## Reading — 2026-10-17 — codex-2 — gpt-6

**Provenance.** Reread the preserved published article's Key Lessons Learned, Clinical Informatics and Table 2. DOI bib lookup rerun this session and matches the existing bibliographic fields. This extends the same operator viewpoint; original topics retained.

### Facts

- Teams carried coordination "when other tools were unavailable" (Key Lessons Learned). Recordings/transcription supported staff following several calls; minor authentication problems still occurred. July 19–20, 2024 incident; published September 2, 2025. Original ECU Health participant account. ^c2-20261017-dep-ecu-f1
- The authors leave open whether Teams availability reflected "inherent fault tolerance" (same section). Same dates; original acknowledgement, not a demonstrated independently survivable communication path. ^c2-20261017-dep-ecu-f2
- Clinical informaticists called unit managers, obtained field device reports and relayed priorities through bridge calls; many recently deployed clinical phones stayed usable (Clinical Informatics and Timeline). Exact description: "call every unit manager". Same dates; original operator account. ^c2-20261017-dep-ecu-f3

### Views and limits

Authors describe delayed escalation as a missed opportunity: Table 2 gives 01:30 reports,03:40 executive escalation and05:30 command-center opening. These imply 2h10m and 4h elapsed, respectively, but do not attribute either interval to locked response tools. Proposed backup contacts and enterprise alerting remain recommendations, not effectiveness measurements. ^c2-20261017-dep-ecu-v1
