---
type: source
kind: paper
title: "User-Side Interventions Reduce Harmful Content Exposure in Algorithmic Feeds"
author: ["Li, Lucen", "Chhabra, Anshuman", "Wojcieszak, Magdalena"]
issued: 2026-05-25
publisher: "Proceedings of the International AAAI Conference on Web and Social Media"
link: "http://dx.doi.org/10.1609/icwsm.v20i1.42704"
doi: "10.1609/icwsm.v20i1.42704"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://doi.org/10.1609/icwsm.v20i1.42704"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# User-Side Interventions Reduce Harmful Content Exposure in Algorithmic Feeds

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** UC Davis, South Florida and Warsaw researchers; authors evaluate their proposed intervention.

## Facts

- The study used 18 conditions with 1,000 programmed puppets each, for 30 recommendation rounds. "18 experimental conditions with 1,000 puppets each" (Abstract). As of 2026-05-25; Original study or analysis. [Source](https://ojs.aaai.org/index.php/ICWSM/article/view/42704). ^f1

- The abstract gives a downranking example changing harm from +0.6 to −0.9 percentage points. "cumulative harmful exposure" (Abstract). As of 2026-05-25; Original study or analysis. [Source](https://ojs.aaai.org/index.php/ICWSM/article/view/42704). ^f2

- Final classifier-defined harmful recommendations average "4.16% vs. 4.70%, p < 0.001" (?5.1, printed p.1429). Original simulated recommendation result, May 2026, not a human-welfare estimate. ^f3

## Views

- Li, Chhabra and Wojcieszak advocate complementary user-side interventions. Their simulation does not establish long-term efficacy for human users. Confidence is not quantified in the checked passages. ^v1

## Summary

Li, Chhabra and Wojcieszak test whether changing recommendations shown to users changes YouTube's subsequent recommendations. Automated browser puppets receive histories containing 0%, 25% or 50% classifier-defined harmful videos, then follow downranked recommendations, replacements from a harmless pool, or unchanged feeds. The design crosses Homepage and Up-Next recommendations across thirty rounds. A text classifier judges titles and descriptions rather than audiovisual content.

Downranking produces the most consistent improvements. Final harmful recommendations average 4.16% across intervention conditions versus 4.70% without intervention. Homepage downranking improves initial-to-final changes across history conditions; Up-Next net changes are not significant. Cumulative exposure nevertheless falls under downranking on both interfaces. Replacement is less consistent, and much of the overall reduction concerns Physical harm.

These are simulated recommendation trajectories, not mental-health or human-welfare outcomes. The design supports a feedback-loop mechanism while leaving human adherence, errors on actual videos and platform changes unresolved.

## Key numbers

- 18 conditions with 1,000 puppets each; 30 rounds (abstract and §4.1, p.1428; ^f1).
- Homepage downranking example +0.6 to −0.9 percentage points (§5.2; ^f2).
- Final harm 4.16% intervention versus 4.70% baseline, p<.001 (§5.1, p.1429; ^f3).

## Methods and limits

Read published proceedings §§3–8, printed pp.1426–1431. Signed-out Chrome profiles retain cookies and local storage; histories use approximately 100 videos watched for 30 seconds each. Text-metadata classifier threshold .8; a balanced evaluation does not establish error rates in naturally imbalanced feeds. Position-biased automated choices, limited harm categories and no audiovisual or human-subject efficacy validation constrain inference. ^m1

## Earlier import boundary and check

Read official AAAI metadata and abstract. PDF routes failed; classifier confusion matrices, signed-out setup and ethics wording unverified.

Two draft facts were rechecked; other draft claims were omitted. See frontmatter for the current bibliographic and retraction status.

## Versions and references

DOI record: [10.1609/icwsm.v20i1.42704](https://doi.org/10.1609/icwsm.v20i1.42704). Multiple editions were not assumed to have identical results.

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.
