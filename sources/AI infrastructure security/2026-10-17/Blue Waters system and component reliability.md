---
type: "source"
kind: "paper"
title: "Blue Waters system and component reliability"
author: ["Bode, Brett", "King, David", "Mendes, Celso L.", "Kramer, William T.", "Jha, Saurabh", "Ford, Roger", "Davis, Justin", "Dramstad, Steven"]
issued: "2023-12-13"
publisher: "Concurrency and Computation: Practice and Experience"
link: "http://dx.doi.org/10.1002/cpe.7978"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1002/cpe.7978"
license: "http://creativecommons.org/licenses/by/4.0/"
status: "unreviewed"
standing: "noncanonical"
---

# Blue Waters system and component reliability

**Provenance.** Primary operator reliability study, read in its [CUG 2021 edition](https://cug.org/proceedings/cug2021_proceedings/includes/files/pap102s2-file1.pdf). The later journal version is *Concurrency and Computation: Practice and Experience*, DOI 10.1002/cpe.7978, published December 13, 2023; bib verified its title, authors and journal metadata. The title’s XML styling was normalized to plain text. Journal metadata below does not change the read edition’s 2021 observation endpoint. Blue Waters system and component reliability - Full text.

**Who is behind it.** NCSA/University of Illinois operators and HPE/Cray staff report on their system. NSF, the National Geospatial-Intelligence Agency and Illinois supported Blue Waters. Authors have direct operational knowledge and an institutional interest in demonstrating reliable operation. Its HPC workloads and older NVIDIA K20X boards differ from current high-power AI training fleets.

## Facts

- The system has "4,228 GPUs" (§II, p. 2). As of the CUG 2021 edition; original installed-configuration count of NVIDIA K20X devices. The text later uses the rounded denominator of more than 4,200 parts. ^f1
- Across the reported roughly eight production years, GPU replacements were "only 123 in more than 4,200 parts, or less than 3%" (§III.C, p. 5). As of 2021; original cumulative **replacement** count, not annual failure probability or worldwide retirement share. ^f2
- "Nearly one third of the failures required replacement of the GPUs", while others could be managed by node reboot (§III.C, p. 5). As of the observed production period; original distinction between GPU fault incidents and replacement. ^f3
- "The average GPU utilization was high and steady through the end of 2019 but dropped substantially after the start of 2020" (§III.C, p. 4). As of 2021; original workload qualification. The long observation period should not be treated as eight years of continuous modern-AI training load. ^f4
- HPE/Cray placed "multiple complete racks of equipment retired from other customers at NCSA to use as spare parts" (§VI, p. 7). As of 2021; original record of secondary reuse of retired systems, not an observed resale-price dataset. ^f5

## Views

- Bode and colleagues judge shutdown due to power efficiency or aging software more likely than shutdown due to reliability (§VII, p. 7). This is an operator assessment, not a subsequently observed shutdown cause or survival guarantee. ^v1

## Summary

Blue Waters provides a useful counterpoint to Titan because it used the same broad K20X-era GPU architecture but did not suffer the same large board-corrosion rework. The paper covers approximately eight years of production, analyzing component faults, actual replacements, node interruptions and system outages separately. Its GPU section reports only 123 replacements among more than 4,200 parts, below three percent cumulatively.

The distinction between fault and replacement is explicit. Nearly a third of recorded GPU failures required a new GPU; the rest were handled by reboot. A job interruption or GPU error is therefore a poor proxy for permanent hardware attrition even in this older system. Replacement itself is still not a documented downstream disposal decision. The source records no serial-number-level resale history for removed devices.

Operating conditions matter. GPU utilization was high through 2019 and fell substantially in 2020, while parts continued to age. Maintenance and spare-parts access also extended the fleet’s practical life: racks retired at other sites supplied replacements when the manufacturer no longer stocked new parts. The authors considered software age and energy economics more likely to end operation than physical reliability.

These observations support the possibility of long maintained service in a large GPU system. They do not estimate the survival of H100/B200 fleets under different thermal loads, software stacks or replacement economics.

## Key numbers

- 4,228 installed GPUs; replacement paragraph denominator more than 4,200 (pp. 2, 5; f1–f2).
- 123 replacements, below 3%, over the reported roughly eight production years (p. 5; f2).
- Nearly one-third of GPU fault incidents required replacement (p. 5; f3).

## Methods and limits

Longitudinal component and maintenance records, with a deliberate distinction between recoverable faults and hardware replacements. Single legacy HPC installation; changing workloads, cooling and spare-parts practices limit transfer. Counts are from prose, not reconstructed plot/table alignment. The journal full text was blocked by the publisher fetch route; the openly posted CUG edition was read instead.
