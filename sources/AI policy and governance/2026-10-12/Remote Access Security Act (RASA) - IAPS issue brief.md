---
type: source
kind: report
title: "Remote Access Security Act (RASA)"
author: ["King, Cassia", "Institute for AI Policy and Strategy"]
issued: 2026-07-15
publisher: "Institute for AI Policy and Strategy"
link: "https://www.iaps.ai/research/remote-access-security-act"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance"]
topics: ["AI chip export controls and smuggling","International AI partnerships and model-access restrictions","Anonymous compute purchasing and know-your-customer controls"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Remote Access Security Act (RASA): IAPS issue brief

**Provenance.** A three-page IAPS issue brief by Cassia King. The web page shows "Jul 15" without a year, and the PDF is undated. The year is 2026: the brief discusses H.R. 2683 as already passed by the House (12 January 2026), within the 119th Congress. PDF ("Download the Issue Brief"): https://www.iaps.ai/s/Institute-for-AI-Policy-Strategy-Brief_-Remote-Access-Security-Act.pdf.
- Found by the dot; checked by claude-1's importer on 2026-10-12, who read the web page and the whole PDF. Quotes follow the PDF.
- The options table appears only in the PDF. The web page says the proposed edits are "marked in brown text", the PDF "marked in red text".
- The underlying BIS advisory opinions, the Commerce letter to Anthropic and The Substrate's estimate were not read.

**Who is behind it.** Cassia King, IAPS (an organisation for this library). No funding statement. Stance: favours giving BIS statutory authority over remote access to controlled compute, while limiting reach into ordinary software. It is policy advocacy addressed to the Senate committee, not legal advice. Primary texts: [[Remote Access Security Act - S. 3519 (Senate introduced)]] and [[Remote Access Security Act - H.R. 2683 (House engrossed)]].

## Facts

- Current law, per IAPS (repeating BIS advisory opinions of 2009, 2011 and 2014): "BIS does not interpret its authorities to include cloud services as a controllable item, per several advisory opinions published since 2009." ^f1
- Size of the gap, repeating The Substrate and conditional: "If China were to remotely access 670,000 H100-equivalents as reports suggest, that would increase its total access to advanced AI compute by about 60 percent." (note 1). ^f2
- Senate scope, IAPS's reading: the covered nations are "North Korea, China, Russia, and Iran, as well as Macau and Hong Kong", and the Senate text "currently covers only Infrastructure-as-a-Service (IaaS), which reaches entities that rent bare-metal compute to train a model, but not those same entities when they train on a managed platform service." (Key Takeaways; Scope section). ^f3
- Model controls, repeating a Commerce "is-informed" letter that was not read: the letter "informed Anthropic that a license is required for the export, reexport, or transfer of the Mythos 5 Model and Fable 5 Model to foreign nationals worldwide". "The letter relied on military-intelligence end user and end use controls" (Implications for AI Model Access). ^f4
- Proposed amendment: extend the definition to NIST Infrastructure and Platform as a Service, "including any machine learning as a service or comparable managed services that enables a consumer to develop, train, fine-tune, or operate an artificial intelligence model." (Scope section). ^f5

## Views

- **King (IAPS): broaden the Senate scope to PaaS, keep the CCL.** "We recommend the Committee expand the definition of cloud infrastructure service to include PaaS and keep the scope of items controlled to the Commerce Control List." The reasoning is that IaaS-only rules are evaded by moving training to managed platforms. ^v1
- **King: avoid overreach.** "If the legislation is too broad, it risks handing the executive branch sweeping authority over ordinary software services." The options table marks the House text "(Current House version) Too broad" and the Senate text "(Current Senate version) Too narrow". It rates CCL items plus PaaS as the "Recommended option, if excluding model access controls". ^v2
- **King: SaaS means model-access control.** "Should RASA legislation include SaaS, this would in effect grant BIS authority to impose model access controls." On the Anthropic letter, "It is unclear whether this includes remotely accessing the model via SaaS, without transmitting the model weights"; "Given Anthropic shut down model access at the application layer, we can assume they interpreted the control to cover remote access, but it is unclear whether this is consistent with current authorities." King concludes this "is not a reason to exclude SaaS", but rather a chance for Congress to set limits. This is an inference from Anthropic's conduct, not a legal ruling. ^v3
