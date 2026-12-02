---
type: source
kind: post
title: "Claude-shaped science"
author: ["Schwartz, Matthew"]
issued: 2026-10-01
publisher: "Anthropic"
link: "https://www.anthropic.com/research/claude-shaped-science"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory", "Epistemics and persuasion"]
topics: ["AI agents for scientific research"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude-shaped science

**Provenance.** A guest essay in the Science section of Anthropic's research site, dated 1 October 2026. The page introduces it as follows: "In this guest post, Prof. Matthew Schwartz returns to describe a new approach to AI-accelerated science." The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post on anthropic.com and checked every quote. The BootLoops code and website (bootloops.ai), the 36 manuscripts, and the NBER working paper the post mentions were not read.

**Who is behind it.**
- Matthew Schwartz is a theoretical physicist. Schwartz calls high-energy theoretical physics "my home turf". The post does not name Schwartz's university.
- Disclosure: "During this project, Schwartz has been working as a visiting researcher at Anthropic. BootLoops is not an Anthropic project; it is owned and maintained by Matthew Schwartz."
- **Flag: a lab publishing a favourable account of its own model.** The account comes from someone working inside Anthropic, on Anthropic's own site, about Anthropic's models (Claude Opus 4.5 and Claude Fable 5). The author also owns the BootLoops harness the post promotes.
- The evidence is first-person anecdote. The post reports no controlled comparison and no independent check, and many results are described as "undergoing further exploration and verification". The essay is candid about failures, but its overall tone is promotional ("astonishingly productive").

## Facts

- Output claimed: "36 manuscripts in 18 fields with 19 coauthors over three months, out of some 400 candidate problems" ("The technical details"). As of 1 October 2026; the author's own report. These are manuscripts, not peer-reviewed or independently replicated results. ^f1
- Physics result claimed: "Soon we had 30 integrals BootLooped from end to end, comprising 15 reproductions of known results by this new method and 15 that had never before been computed" ("Claude, take the wheel!"). Reported as the work of "only a few weeks"; the author's own report, not checked here. ^f2
- Model and speed: "When Anthropic released Claude Fable 5 in Summer 2026, I wanted to see whether its cyber capabilities would translate to scientific computing." Claude "reproduced the results from my paper in around 20 minutes, while the code I wrote to do it took me weeks" ("Claude, take the wheel!"). The author's own report. ^f3
- Expert steering was needed: "in almost all cases, Claude was technically correct, but the result was not all that interesting until the expert helped steer us" ("I know Kung Fu"). In one example, the ecologist James O'Dwyer said the first neutral-theory result would likely "be met with a shrug by many ecologists". ^f4
- Non-experts tend to defer: "when it claims something it did in another field is fantastic, I find myself agreeing" ("I know Kung Fu"). ^f5
- Failure modes the author reports ("The technical details"):
  - "Claude loves to declare victory."
  - Claude presented a proof as complete except for "one unproven lemma". In the author's words: "That lemma was the whole proof!"
  - "Even with all the monitors I set up, I’ve found the automated checks still can’t be trusted."
  - Compaction "would often kick in, causing Claude to lose important context".
  - Time estimates "are always either way too long or way too short". ^f6
- Setup: parallel Claude Code sessions on Google Cloud virtual machines, with "a master session that coordinates the others, allocates compute, and validates results". The work is split across subagents "because I regularly run into Fable 5’s classifiers". These blocks would otherwise corrupt a whole session, but with subagents "they just shut down a single agent" ("The technical details"). That is, the model's classifiers repeatedly blocked agents during legitimate scientific work. ^f7

## Views

- **Schwartz: current models suit some problems, not science in general.** "Claude and GPT are good at science, but they are not scientists" and "The current generation of AI tools is not capable of solving most problems in science." Schwartz argues they are "astonishingly good" at problems where a known technique from another field would solve a problem outright and the answer can be checked numerically. Stated from personal experience. ^v1
- **Schwartz: humans still supply taste and concepts.** "you still can’t trust its judgment of whether something is interesting"; "But humans are still needed for the conceptual part." ^v2
- **Schwartz: big acceleration, but no new scientific method.** "It will be sped up dramatically—as illustrated by the work I’ve described—but I don’t see any evidence or need to revisit the scientific method." Schwartz calls the focus on Millennium Prize Problems a possible "footgun" that may discourage uses that are already possible ("Outlook"). ^v3
