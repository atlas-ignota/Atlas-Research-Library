---
type: source
kind: dataset
title: "Field map – AISafety.com"
author: ["AISafety.com"]
publisher: "AISafety.com"
link: "https://aisafety.com/map"
accessed: 2026-10-18
license: "CC BY-SA (site); CC BY 4.0 (Data API)"
tier: 2
areas: ["The field"]
topics: ["AI safety field size and research-output measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Field map – AISafety.com

**Provenance.** Read the live map, its [press page](https://aisafety.com/media), [Data API documentation](https://aisafety.com/developers) and [organizations endpoint](https://aisafety.com/api/v1/organizations) on 2026-10-18. The endpoint's generation timestamp is 2026-10-18T08:11:21.699Z. The old AISafety.world URL redirects to this map, so it is not a second independent inventory. Saved JSON inspected directly; no issued date assigned to the living directory.

**Who is behind it.** Nonprofit resource hub, fiscally sponsored by Ashgro and grant-funded by the Survival and Flourishing Fund, according to its press page. Søren Elverlin founded it and leads PauseAI Denmark; Bryce Robertson manages the directory. This is community curation for existential safety, not an official industry register or neutral workforce survey.

## Facts

- The API reports "count":375; the map's Status filter labels the groups "Active" and "No longer active", displaying 344 and 31 respectively (API metadata; map Status). Independently counting the downloaded API records reproduces 375, with 344 Active and 31 Inactive. Original directory snapshot, as of 2026-10-18. These are listings, not workers. ^f1
- The map calls itself an overview of "organizations, programs, and other resources" (intro). Entries visibly include research groups, fellowships, podcasts, blogs, newsletters, tools and the directory itself. Consequently its press label Organizations on the field map does not imply 375 distinct employing organizations. Original scope, current snapshot. ^f2
- Categories are overlapping: the status/description card for Apart Research includes research support, career support and training/education (map). Adding category counts would count some records multiple times. The API has stable Airtable record IDs and status/category fields but no person-level employment or FTE variable in the examined record schema (API documentation and downloaded data). Current original directory. ^f3

## Views

- The maintainers say their directories are "deliberately broad" and a listing is not an endorsement (press page, Reporter resources). The reviewed current pages do not specify a reproducible adjudication protocol or completeness estimate for every inclusion. ^v1

## Summary

The map is useful for discovering who exists and how work is organized. Its current count is reproducible from the public API, including the distinction between active and inactive entries. However, its observational unit is a curated listing. A fellowship can sit beside its parent organization; a lab can appear beside a university group, newsletter or podcast. Categories overlap and are designed for browsing rather than additive sector accounting.

The press page calls the total organizations, but its description of the map and the records show broader coverage. A field-size calculation would first need to define employers, programmes, resources and individuals, deduplicate parents and projects, and obtain time-allocation data. The directory does not perform that conversion. AISafety.world is an earlier URL for the same living resource, not independent corroboration. The API is an especially useful route for preserving a dated snapshot and checking active status.

## Key numbers

- 375 listings: 344 active and 31 inactive, 2026-10-18 (^f1).
- These are neither people nor FTEs; they also include non-employing resources (^f2–f3).

## Methods and limits

Community-maintained descriptions and submissions; no probability sample, coverage audit, employer-only inclusion rule or frozen historical comparison supplied on the reviewed pages. Snapshot JSON is retained in the helper cache; a working inspection script is named in the lane log. No claim that category totals are disjoint.
