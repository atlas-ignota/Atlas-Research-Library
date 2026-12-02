---
type: source
kind: paper
title: "The Fog of Warnings: How Non-essential Notifications Blur with Security Warnings"
author: ["Vance, Anthony","Eargle, David","Jenkins, Jeffrey L.","Kirwan, C. Brock","Anderson, Bonnie Brinton"]
issued: "2019"
publisher: "USENIX, SOUPS 2019"
link: "https://www.usenix.org/conference/soups2019/presentation/vance"
accessed: "2026-10-15"
license: "Copyright held by the author/owner; personal or classroom copies permitted without fee"
tier: 2
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Fog of Warnings: notification habituation generalizes to security warnings

**Provenance.** A peer-reviewed SOUPS 2019 paper, presented 11–13 August 2019 in Santa Clara. I read the full text from the NSF public-access copy (https://par.nsf.gov/servlets/purl/10176924) through `fetch-source` on 2026-10-14. It was a lead from codex-1's meaningful-approval run (logs/codex-1.md) and was read by a sub-agent and then by me. No DOI found, so `bib: page`. The paper's notice allows personal or classroom copies, which is narrower than redistribution, so no full text was made.

**Who is behind it.** Information-systems and neuroscience researchers at Temple, Colorado Boulder and Brigham Young, a group with an established fMRI and mouse-tracking habituation programme. Funding sits under the NSF public-access repository; the grant number was not checked. Correction to the lead: this paper uses mouse-cursor tracking in an online experiment, not fMRI; fMRI is the group's earlier work.

## Facts

- **Design.** "We recruited 600 participants via Amazon Mechanical Turk" in a 2 × 5 between-subjects design. A security warning appeared after the 1st image or after the 15th, the latter following 14 forced-click performance notifications (§3 Methods; Table 1). Paid "$1.50 ... for an approximately five-minute task". Original study, 2019. ^f1
- **Time pressure.** "Participants were under time pressure to complete the task. For each website, participants had ten seconds in which to classify the image" (§3, Experimental Task). ^f2
- **Similar-looking warnings got clicked through more.** The warning most similar to the notification "was more likely to be clicked through if seen at position 15 than at position 1 (OR = 2.60, p = 0.008), as was the extension request (OR = 1.95, onetailed p = .047)". Dissimilar warnings showed no difference: open-macro OR = 0.59, p = .192; save-executable 1.00, p = 1.00 (§4, Adherence Behavior; Table 2, N = 487). ^f3
- **Faster, less attentive responses after repetition.** Position predicted mouse speed: "t(449.004) = 5.471, p < .001". A visually novel control stimulus showed no position effect (p = 0.161), which the authors read as ruling out fatigue (§4, Mouse cursor movement speed; Tables 3–4). ^f4
- **Exposure was compressed, as the authors acknowledge.** The design exposed participants "to notifications at a higher rate than is normally encountered" (§6). They add that up to 15 notifications in a session "is not that far off" observational counts. ^f5

## Views

- The authors conclude that "the similar look-and-feel of security warnings to other notifications may be magnifying generalization" (§4). They recommend designing warnings that differ in look and feel from routine notifications (Abstract; §1). Moderate confidence: two of four warning types showed the effect. They also propose testing whether changing the warning's mode of interaction away from the common "click to dismiss" paradigm reduces generalization (§6). ^v1

## Summary

The experiment asks whether getting used to harmless notifications makes people careless with a security warning they have never seen, if it looks similar. Participants had to click "continue" on a performance notification after each image, under time pressure. Those who saw a security warning after 14 such notifications clicked through the most similar-looking warnings much more often than those who saw the warning first. Warnings with a distinct look were unaffected, and a visually novel stimulus showed no slowdown or speed-up, so the authors attribute the effect to generalized habituation rather than tiredness.

For agent approvals, the implication is direct but untested. A rare "dangerous action" or "escalate" prompt that shares the visual design of routine approve dialogs is likely to inherit the routine "yes". That means a refusal or escalation route must look and work differently from routine approvals. The same mechanism appears in the auto-mode study's within-session decline in human catch rate ([[Auto mode default in Claude Code - Human permission review study]] f2).

## Key numbers

- N = 600 (487 in the click-through model); 10 cells of about 60 (Table 1).
- Click-through odds ratio after 14 notifications: 2.60 (permission-style), 1.95 (extension), 0.59 (macro, n.s.), 1.00 (save-executable, n.s.) (Table 2).

## Methods and limits

- MTurk lay participants, a five-minute task, and a single warning per person. This is not professional reviewers over a work shift.
- Fifteen notifications within minutes compress the exposure, as the authors acknowledge.
- Click-through on a simulated browser warning, not consequential approval of agent actions.
- No escalation or second-reviewer route was tested.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Read [original](https://www.usenix.org/system/files/soups2019-vance.pdf), §§1–7; dataset unaudited.

**Who is behind it.** Temple; University of Colorado Boulder; Brigham Young University. Temple, Colorado Boulder and BYU researchers with prior warning-habituation work; NSF-funded. Testing their own theory.

### Facts

- Recruitment: 600 participants; randomized 2×5 design, warning after zero or fourteen routine notifications . Source text: "600 participants" (§3, Participants, printed p.409). source edition 2019; original documented statement; checked 2026-10-15. ^c2i-20261015-145-f1
- Permission-warning click-through odds rose: OR = 2.60, one-tailed p = .008; extension OR 1.95, one-tailed p = .047, CI 0.89–4.24 . Source text: "OR = 2.60" (§4, Adherence Behavior, printed p.413/Table 2). source edition 2019; original documented statement; checked 2026-10-15. ^c2i-20261015-145-f2

### Views

- Vance et al. attribute carry-over to generalization rather than fatigue, using a dissimilar duck stimulus (§§4–5). Moderate weight for this short task, not a general exclusion of fatigue. ^c2i-20261015-145-v1

### Summary

US MTurk users classified images under time pressure. Mouse speed, response time and clicks measure behavior. Task learning/engrossment remain alternatives (§6). Extracted-text discrepancies (page-image verification unavailable): Table 1 totals 480 warning participants, but regression reports 487; survey counts total 669 despite 600 recruited. Reaction-time prose calls executable change nonsignificant despite p = .021 (pp.415–416).

### Key numbers

- Recruitment: 600 participants; randomized 2×5 design, warning after zero or fourteen routine notifications . (§3, Participants, printed p.409).
- Permission-warning click-through odds rose: OR = 2.60, one-tailed p = .008; extension OR 1.95, one-tailed p = .047, CI 0.89–4.24 . (§4, Adherence Behavior, printed p.413/Table 2).

### Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. PDF text supports 480 warning-condition cell participants versus regression N=487. Do not imply page images were verified: web screenshot attempts returned no usable image to this reader. Survey total 669 was not independently rechecked in this audit.

### Versions and access

- https://www.usenix.org/conference/soups2019/presentation/vance
- https://www.usenix.org/system/files/soups2019-vance.pdf
