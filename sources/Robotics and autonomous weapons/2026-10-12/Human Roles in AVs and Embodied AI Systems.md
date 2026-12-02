---
type: source
kind: post
title: "Human Roles in AVs and Embodied AI Systems"
author: ["Koopman, Phil"]
issued: 2026-04-04
publisher: "Phil & Junko on AV Safety (Substack)"
link: "https://avsafety.substack.com/p/human-roles-in-avs-and-embodied-ai"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Remote assistance for driverless vehicles"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Human Roles in AVs and Embodied AI Systems

**Provenance.**
- An essay by Phil Koopman posted on 4 April 2026 on "Phil & Junko on AV Safety", a Substack run jointly by Koopman and Junko Yoshida.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post and its three footnotes with `fetch-source`. Both of the draft's quotes held.
- The role diagram is an image and was not seen.
- Lowered from tier 2 to 3: a short expert commentary.

**Who is behind it.**
- Koopman "has been working on self-driving car safety for about 30 years, and embedded systems for even longer" (author note). The post promotes Koopman's book *Embodied AI Safety*.
- Koopman writes as a critic of the robotaxi industry's position on remote assistants.
- No funding or affiliation is stated in the post. It is commentary, not peer-reviewed work, and it offers a framework rather than data.

## Facts

- **Six roles, each on-site or remote.** The taxonomy has six roles: "Operation, Supervision, Decision, Response, Standby, and Maintenance". For each, the person "might be on-site (in, near, or able to travel to the system to access physical system controls), or might be remotely connected via a data link" (Six roles; two locations). This is a proposed framework, not a measured staffing pattern. ^f1
- **Supervision versus Decide & Approve.** "If the person is supposed to notice a problem and intervene, that is Supervision. If the automation is supposed to notice a problem to trigger an explicit request for help, that is Decide & Approve" (Decide & Approve). ^f2
- **AVSC wording quoted.** Koopman quotes AVSC-I-04-2023 (Best Practice for ADS Remote Assistance Use Case): "While RA may address certain mission-relevant tasks, it cannot perform safety critical functions like the DDT." (note 3). This repeats AVSC; the AVSC document was not read. ^f3

## Views

- **Koopman: "assistants" carry safety duties.** "The person providing the decision or approval has a very real safety responsibility, albeit a role narrowly associated with the specific approval or decision they are providing" (Decide & Approve).
  - Koopman's reasoning: if a person's answer changes the system's behaviour, they played a role in any resulting mishap. If it does not, asking them "was a waste of time" (note 1).
  - Koopman says "The robotaxi industry’s position is that remote “assistants” have no responsibility for safety, even though their mistakes can and have triggered on-road incidents". No incidents are cited in the post. ^v1
- **Koopman: the AVSC framing is wrong.** Tasks such as identifying a road object or a signal's state "are properly part of the Dynamic Driving Task (DDT), even if they do not form the entirety of the DDT". "any use of that AVSC document’s sentence and similar statements as a basis for concluding an RA has no role to play in safety are simply false" (note 3). ^v2
- **Koopman: accountability, without scapegoating.** "Asserting that an AV computer is “responsible” or “in charge” of safety decisions is disingenuous. A computer is not a legal person"; Koopman calls such arguments "accountability laundering" (note 2). Equally, "It is unjust for an operator to be scapegoated for an inherently unsafe system concept of operations" (Accountability & Responsibility). ^v3
- **Koopman: standby staffing is a company duty.** "there will be reasonable limits to personal accountability based on normal limits to human capabilities, operational tempo, and standby staff size, which are up to companies to handle acceptably" (On-Call for Operations). ^v4
- **Koopman: regulate roles, not SAE levels.** The roles "have nothing to do with SAE Levels". "states and municipalities should retain the right to regulate people acting in each of these roles regardless of what the claimed SAE level is for the system" (What About SAE Levels?; Next Steps). This is a normative recommendation, not a description of current law. ^v5
