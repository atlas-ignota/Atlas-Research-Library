---
type: "source"
kind: "report"
title: "International AI Safety Report 2025: Second Key Update: Technical Safeguards and Risk Management"
author: ["Bengio, Yoshua","Clare, Stephen","Prunkl, Carina","Andriushchenko, Maksym","Bucknall, Ben","Fox, Philip","Maslej, Nestor","McGlynn, Conor","Murray, Malcolm","Rismani, Shalaleh","Casper, Stephen","Newman, Jessica","Privitera, Daniel","Mindermann, Sören","Acemoglu, Daron","Dietterich, Thomas G.","Heintz, Fredrik","Hinton, Geoffrey","Jennings, Nick","Leavy, Susan","Ludermir, Teresa","Marda, Vidushi","Margetts, Helen","McDermid, John","Munga, Jane","Narayanan, Arvind","Nelson, Alondra","Neppel, Clara","Ramchurn, Gopal","Russell, Stuart","Schaake, Marietje","Schölkopf, Bernhard","Soto, Alavaro","Tiedrich, Lee","Varoquaux, Gaël","Yao, Andrew","Zhang, Ya-Qin","Aguirre, Leandro","Ajala, Olubunmi","Albalawi, Fahad","AlMalek, Noora","Busch, Christian","Carvalho, André","Collas, Jonathan","Gill, Amandeep","Hatip, Ahmet","Heikkilä, Juha","Johnson, Chris","Jolly, Gill","Katzir, Ziv","Kerema, Mary","Kitano, Hiroaki","Krüger, Antonio","McLysaght, Aoife","Molchanovskyi, Oleksii","Monti, Andrea","Lee, Kyoung Mu","Nemer, Mona","Oliver, Nuria","Pezoa, Raquel","Plonk, Audrey","Portillo, José","Ravindran, Balaraman","Riza, Hammam","Rugege, Crystal","Sheikh, Haroon","Wong, Denise","Zeng, Yi","Zhu, Liming"]
issued: "2025-11-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.19863"
arxiv: "2511.19863"
bib: "verified"
tier: 1
license: "Open Government Licence v3.0; except identified third-party material"
report-number: "DSIT 2025/042"
accessed: "2026-10-19"
areas: ["The field"]
topics: ["Technical AI safety research agendas and priorities"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# International AI Safety Report 2025: Second Key Update: Technical Safeguards and Risk Management

**Provenance.** Read the original November 2025 update's cover, contributors, copyright/disclaimer, introduction, and technical-safeguard map and explanations (pp.1–14); institutional sections were skimmed for scope. Found through the Shallow Review methodology's related maps and the annual report's update series. Verified arXiv title matches the report. This is a separate publication from the January 2025 annual report.

**Who is behind it.** Bengio-chaired international report; lead writers Stephen Clare and Carina Prunkl, a multidisciplinary writing group, expert advisers and UK AISI/Mila secretariat. The advisory panel provides technical feedback and does not endorse a policy. The disclaimer says the synthesis need not reflect every contributor's or supporting government's views.

## Facts
- The introduction distinguishes "technical methods" from "institutional frameworks" (p.6), with the former reviewed across model development, deployment and ecosystem monitoring. Original structure, November 2025. ^f1
- Its technical scope covers "hardware, input prompts, internal computations, and model outputs" for monitoring (Key information, p.7). Original synthesis map; it does not estimate the researchers working at these levels. ^f2
- The copyright notice specifies "Open Government Licence v3.0" (p.3). Original publication terms, not an inference from arXiv access. ^f3

## Views
- The writing group presents layered safeguards as a way to limit single-method failures while emphasizing uncertainty about real-world effectiveness and generalization (pp.4,7–13). This supports a research agenda spanning failure modes and deployment contexts; it is not a ranked allocation across methods. ^v1
- The authors treat provenance and content-identification work as useful for ecosystem awareness but vulnerable to degradation or circumvention (pp.13–14). These are assessments of cited research, not original detector tests in this update. ^v2

## Summary
The technical chapter follows three stages: making models safer during development, monitoring or controlling systems during use, and observing the wider ecosystem afterward. Training research includes data curation, human-feedback methods and robustness against adversarial inputs. Monitoring spans users, content, model internals and reasoning traces, together with human oversight and constraints on agent action. Ecosystem work covers attribution and identification of models and generated content.

The update links improvements to their limitations: malicious inputs can bypass training, deployment conditions differ from evaluations, and provenance signals can be modified. Its institutional chapter connects these technical tools with transparency, standards, evaluations and organizational risk-management procedures. The resulting map is broader than a taxonomy focused only on model alignment, although it remains concerned with general-purpose AI rather than every kind of automated system.

The report is a literature synthesis describing developments since the January annual report. Numbers of companies with published frameworks, attacks or experimental documents would measure entirely different objects from the size of the research workforce; this note does not convert them into staffing or funding indicators. The update's relevance is its organization of active methods and unresolved evidence, not a comparative estimate of the marginal returns to research on each branch.

## Key numbers
No workforce, unique organization-by-agenda or spending counts supplied by the read research map.

## Methods and limits
Secondary synthesis with starred references distinguishing some developer-produced evidence. This session did not reopen all originals behind its empirical performance claims; those claims are not promoted as newly verified facts. Physical/printed page numbers coincide in this PDF.
