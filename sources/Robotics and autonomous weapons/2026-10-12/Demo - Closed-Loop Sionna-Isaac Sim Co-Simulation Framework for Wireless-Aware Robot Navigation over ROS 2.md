---
type: source
kind: paper
title: "Demo: Closed-Loop Sionna-Isaac Sim Co-Simulation Framework for Wireless-Aware Robot Navigation over ROS 2"
author: ["Lim, Yi Shen", "Oh, Seungeun", "Park, Jihong"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.08618"
arxiv: "2610.08618"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing and PDF footer)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Demo: Closed-Loop Sionna–Isaac Sim Co-Simulation Framework for Wireless-Aware Robot Navigation over ROS 2

**Provenance.**
- A two-page demo paper on arXiv (v1, 6 October 2026). The arXiv comment says "Accepted as a Demo paper at ACM MobiHoc 2026".
- The PDF's ACM reference gives MobiHoc '26 (Tokyo, 23–26 November 2026) and DOI 10.1145/3842721.3850090. On 2026-10-12 doi.org returned 404 for that DOI, so it is not yet registered and `bib` could not verify it.
- Demo video: https://youtu.be/_TE7tGWxK6A.
- The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF and checked every quote. The video and code were not examined.

**Who is behind it.** Yi Shen Lim, Seungeun Oh and Jihong Park (Singapore University of Technology and Design). Funding: "the NVIDIA Academic Grant Program", A*STAR (IAF-ICP H25-MCP3438), the SUTD Kickstarter Initiative, and Singapore's National Research Foundation and Infocomm Media Development Authority. The framework couples two NVIDIA tools (Isaac Sim and Sionna), and NVIDIA is one of the funders. The paper is a showcase of the authors' own system, not an evaluation.

## Facts

- Claimed gap: "to our knowledge no simulator natively unifies both, with existing couplings of the two limited to offline analyses" (Abstract). "Both" means a physics engine and site-specific radio propagation. ^f1
- Simplifications: "For scenes, channels are deterministic (RSS varies with position and changes only when the map is re-traced), poses are ground truth, channels are reciprocal, sharing one map, and association is best-server without inter-cell interference" (§2). The twin is a 540 × 540 m model of the SUTD campus built from OpenStreetMap, with two simulated Nova Carter robots. ^f2
- Result: "the closed-loop planner eliminates communication outage at only +7.4% traversal time over the shortest-path baseline (which spends 7.9 s of its 81.2 s run disconnected)" (Abstract). Robots ran "without halting on link loss", so that every route gave a complete traversal (§3). This is one static scene with no repeated trials. ^f3
- Timing: "Recomputing the map, triggered only by Tx motion or geometry changes, takes ∼16 ms (9.5–29.5 ms over 5 runs)" (§2). But "the global A* search dominates, achieving a full loop at 4.73±0.10 s" (§3, 10 runs). ^f4

## Views

- **Lim, Oh and Park: test robots against real radio geometry before deployment.** "Safe deployment requires a platform where motion and site-specific propagation can be studied, before a robot meets a dead zone" (§1). Their demo is offered as that platform. It shows feasibility, not validated accuracy against measured coverage. ^v1
