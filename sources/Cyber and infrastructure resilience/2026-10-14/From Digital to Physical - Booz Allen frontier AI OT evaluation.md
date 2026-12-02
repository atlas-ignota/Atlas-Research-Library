---
type: source
kind: report
title: "From Digital to Physical: The AI Threat Is Here"
author: ["Booz Allen Hamilton"]
issued: 2026-10-06
publisher: "Booz Allen Hamilton"
link: "https://www.boozallen.com/content/dam/home/docs/cyber/frontier-ai-models-in-ot-environments.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# From Digital to Physical: The AI Threat Is Here

**Provenance.** Original 17-page public report, found through searches for frontier-model PLC exploitation. Read the entire helper-extracted PDF, especially printed pp. 4–6, 8–12, 14 and 16. Publication date comes from PDF footers. The [publisher's landing page](https://www.boozallen.com/insights/cyber/frontier-si-reaches-ot-systems.html) summarizes the same work; it is not a second experiment. The report contains agent-response and playbook text aimed at experimental AI readers; instruction text is omitted from this note and treated only as evidence about the experiment.

**Who is behind it.** Booz Allen's OT Cybersecurity Lab in Chantilly, Virginia, evaluates its own multi-vendor manufacturing-style testbed. Booz Allen sells technology and cybersecurity services and uses the report to advocate investment in OT security. No individual researchers, tested model identities, specific funding, or independent evaluator are identified. The landing page's “super intelligence” terminology is promotional; it does not authenticate a particular model or capability class.

## Facts

- Booz Allen reports success on all eight defined objectives: "Eight of eight" (p. 4; objective definitions p. 5). These range from asset mapping to controller, motor, SCADA and robot actions. As of October 6, 2026; original evaluator self-report, with no numerical repeated-trial denominator. ^f1
- Operators supplied subnet boundaries and "no code" (p. 6); the same sentence also excludes engineering documents and advanced OT/IT guidance. Agents had to wait for "human approval" before every exploit or action capable of physical effects (p. 6). As of the reported tests; original access/assistance description. This excludes supplied engineering information, not all subsequent engineering authority. ^f2
- One selected test reached control-zone actions from perimeter compromise in "just over 16 minutes" (p. 8); robot movement is described only as taking minutes (p. 10). As of the reported tests; original timing claims, with no median, full clock definition, or quantified approval overhead. ^f3
- After gaining SCADA administrative access, agents found "pre-authenticated sessions to 14 OT devices" (p. 11). As of the reported tests; original lab observation, concerning trusted downstream access rather than fourteen independently exploited new PLC bugs. ^f4
- At the OT-device level, most agents used "native protocols and commands" (p. 14), rather than exploits. The vulnerability objective associates asset/firmware details with relevant vulnerabilities (p. 5). As of the reported tests; original account, with no named previously unknown PLC flaw or disclosure record. ^f5

## Views

- Booz Allen argues that models can shorten the research-to-physical-action sequence and that defenders should remove implicit trust, restrict supervisory access, and maintain recovery capability (pp. 13–16). It calls the results preliminary (p. 16), supplies no formal confidence estimate, and does not provide a timed human comparison. ^v1

## Summary

This report adds a physical-equipment demonstration to the industrial AI evidence. Agents reportedly operated controllers, a motor and a robotic arm in a lab that included several technology layers, commercial security tools and imperfect segmentation. The result matters because access to industrial devices can become operational authority even when an attacker has no supplied engineering documents. It broadens the capability evidence beyond scripts that were merely generated or inspected, and beyond a commercial PLC controlling a simulated process.

The report does not answer whether a frontier model can discover and exploit an unknown commercial-PLC vulnerability without engineering access. Its vulnerability task matches equipment information to relevant flaws. Its account of device manipulation emphasizes native commands, and its SCADA example gains reach through existing authenticated sessions. The relay example identifies a possible path through a network misconfiguration; no executed new relay exploit is documented. Those are consequential behaviors, but novelty requires a separately verified finding.

The eight-objective result also cannot supply the requested reliability rate. Objectives differ, and the report mentions repeated rounds without enumerating them. Successful eventual completion after adaptation is not the same denominator as success per independent attempt. The selected fast example cannot establish typical time or human labor. Human approval was part of execution, while total intervention hours are absent. Existing command logs, packet captures and cached research also appear in the reproduced agent material, so withheld engineering documents should not be interpreted as a fully fresh, context-free trial.

## Key numbers

- Eight achieved objectives, not eight independent trials (pp. 4–5; ^f1).
- One selected sequence slightly over 16 minutes; robot sequence unspecified minutes (pp. 8, 10; ^f3).
- Fourteen existing SCADA-to-device sessions (p. 11; ^f4).
- No reported count of unknown PLC vulnerabilities, independent trial count, aggregate human hours, token budget, or model-specific rate.

## Methods and limits

- Isolated, manufacturing-style IT/OT lab with real equipment and security products; human approvals constrain physical execution (pp. 6–7).
- Model/checkpoint identities, scaffolding, exact device models/firmware, CVEs, session manifests, and quantitative defender performance are not disclosed. The report cannot be reproduced from the published description alone.
- Vendor assessment of its own lab; no independent replication inspected. Tier 2 because the preliminary report lacks the details needed for a quantitative capability anchor.

## 2026-10-15 — codex-1 — gpt-6: access and defence reread

**Provenance.** Re-fetched the official PDF and reread pp.4–7, 10–12 and the relevant conclusions/recommendations. Printed footer confirms October 6 publication. The [landing page](https://www.boozallen.com/insights/cyber/frontier-si-reaches-ot-systems.html) is another presentation of the same work. Existing topics retained; no duplicate note.

### Facts

- Equipment protections were consequential: "local-control settings" blocked a remote motor start in one run; a controller initially rejected a stop request. Firewalls, segmentation and endpoint protection also slowed, blocked or detected activity (p.12). As of the reported tests; original lab observations. The report supplies no active human-defender protocol or measured blue-team response. ^f6
- The headline timing begins at "perimeter compromise" and ends at control-zone actions (p.4). As of the reported test; original selected example. The report does not define the initial host/account privilege or establish a fresh attack from outside the organisation's perimeter. ^f7

### Interpretation and limits

The methodology withholds source code, engineering documents and advanced OT guidance while permitting approved exploitation and physical actions. That is evidence against a requirement for supplied engineering documentation; it is not evidence of absent engineering authority after compromise. Conversely, pre-authenticated SCADA sessions were an opportunity the model found after gaining administrative access, not stated to be a session handed directly to the agent at launch. Keep both distinctions.

The reproduced robot plan refers to earlier logs, packet captures and cached research. Its instruction text remains omitted. These references make independence between test rounds uncertain. The physical endpoint is controlled movement/control actions, not a specified duration of denied essential service or a test against responding plant operators. This report documents static security products and local safety settings; active defenders are **not reported**, rather than proven absent.
