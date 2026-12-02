---
type: "source"
accessed: "2026-10-19"
areas: ["AI security and control"]
topics: ["Machinery stopping and functional safety standards"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "IPAnema Safe: A Cable-Driven Parallel Robot for Safe Operation Above People"
author: ["Martin, Christoph","Fabritius, Marc","Lehnertz, Christian","Traub, Jakob","Stoll, Johannes T.","Kraus, Werner","Pott, Andreas"]
issued: "2026-06-30"
publisher: "Robotics"
link: "http://dx.doi.org/10.3390/robotics15070124"
doi: "10.3390/robotics15070124"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
---

# IPAnema Safe: A Cable-Driven Parallel Robot for Safe Operation Above People

**Provenance.** Publisher PDF read, especially §§3.2, 5 and 5.2.4–6; genuine 18-page article. Primary [PDF](https://mdpi-res.com/d_attachment/robotics/robotics-15-00124/article_deploy/robotics-15-00124.pdf) retrieved after HTML route failed. DOI metadata verified with bib.

**Who is behind it.** Fraunhofer IPA/University of Stuttgart robotics researchers, evaluating their own design for MARIN crew training. Article reports no external funding and no conflicts (p.17). This is a system-design/validation paper, not an independent certification audit.

## Facts

- Risk assessment requires every safety function at "the highest Performance Level e" (§3.2, p.4). As of June 2026; original design requirement, including stopping, braking and position/speed/force limits. ^f1
- Verification uses "Pilz’s PAScal software" plus controller code reviews and unit tests (§5.2.4, p.16). As of article; original author-reported verification method. ^f2
- Validation manipulates transmitted pose/speed to a constant, sends out-of-limit commands and checks fault detection/stopping; electrical tests cover "wire breaks or short circuits" (§5.2.4, p.16). As of article; original reported tests. ^f3
- Maximum measured braking distance is "0.233 m" across five positions with ten repetitions each, during maximum-speed downward motion; allowance is 0.3 m (§5.2.4, p.17). As of article; original experiment, 50 trials calculated from the stated design. ^f4

## Views

- Authors conclude their PL e safety features permit operation above people and argue the methods generalize to similar robots (§6, p.17). No statistical rare-failure confidence claim. ^v1

## Summary

This cable robot demonstrates the chain from risk assessment to safety-function specification, hardware/software design, calculation and experimental validation. Standard STO/SS1/SS2/brake implementations are not explained; the detailed contribution is position, speed and cable-force supervision (§5, p.12). A certified Pilz controller checks the ordinary TwinCAT robot controller and independently triggers stops when their state estimates disagree.

Its braking test addresses physical clearance, combining a 0.3 m braking allowance with 0.2 m pose uncertainty to preserve a 2.7 m lower clearance (p.17). The 0.233 m maximum is a stopping-distance observation. It is not the dangerous-failure frequency associated with PL e. The authors report PAScal verification but publish no numerical PFH result or failed-demand denominator sufficient to estimate rare emergency-stop failure.

## Key numbers

- PL e requirement (p.4); 5×10 braking trials, maximum 0.233 m versus 0.3 m allowance (p.17), matching ^f1/^f4.

## Methods and limits

Self-reported design calculation, fault injection and repeated controlled braking tests. No fleet exposure, observed dangerous failures/hour or independent certification file. Stop implementations are partly outside the paper's detailed scope.

