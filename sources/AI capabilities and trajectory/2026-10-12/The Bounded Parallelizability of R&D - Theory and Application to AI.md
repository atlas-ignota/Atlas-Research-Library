---
type: source
kind: paper
title: "The Bounded Parallelizability of R&D: Theory and Application to AI"
author: ["Trammell, Philip"]
issued: 2026-07-24
publisher: "Philip Trammell (author's site)"
link: "https://philiptrammell.com/static/Parallelizability.pdf"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Bounded Parallelizability of R&D: Theory and Application to AI

**Provenance.** A theory paper dated "July 24, 2026", posted as a PDF on the author's website. No DOI or arXiv ID was found. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the introduction and related literature (pp. 1–6), the one-sector model and its automation results (§2, pp. 6–13), the AI application (§4, pp. 18–25) and the conclusion (pp. 25–26). The multi-sector theory (§3) was read only for its main proposition, and the proof appendices were not checked. The PDF's mathematical symbols extract badly, so equations are described rather than quoted.

**Who is behind it.**
- Author: Philip Trammell, affiliated with "Epoch AI and Digital Economy Lab, Stanford University". The dot's draft described it as an "Epoch AI / Stanford Digital Economy Lab working paper"; the paper names no series.
- The author thanks Tom Davidson, Chad Jones, Tom Cunningham, Dan Carey, Karthik Tadepalli and Thomas Kwa.
- No funding statement appears.
- Stance: a formal growth-theory paper. It pushes back on models in which more automated researchers translate mechanically into faster progress, and it is cited by [[What if automating AI R&D triggers an intelligence explosion]] for that point.

## Facts

- **The core assumption.** "The bottleneck explored here is a lack of “parallelization technology”, not a hard cap on technological progress per unit time" (pp. 3–4). In the model, technology is a gross complement to research inputs. The ceiling on how many inputs can be used at once rises as technology advances. ^f1
- **What changes against standard models.** When parallelizability is modelled this way, "the conditions for superexponential growth are slightly narrower, and any transition to a superexponential regime induced by automating R&D may unfold much more gradually" (pp. 5–6). Even with returns above the usual explosion threshold, "we can no longer infer an explosion, let alone a sudden explosion, in technology" (p. 12). That inference is the one Trammell attributes to Eth and Davidson (p. 11). ^f2
- **Limits even with unlimited compute.** "Even infinite computation, therefore, would not deliver arbitrary advances quickly" (p. 21). The illustration: brute-force search over all 10-trillion-parameter models is physically impossible. ^f3
- **Simplifications in the AI application.** "We will set aside advances in post-training" (§4.2, p. 22). Once a model reaches the loss needed to automate AI R&D, the model assumes that research is done by more instances of that model, "rather than models of ever lower loss" (p. 22). Experiments are modelled as partial training runs, following Whitfill and Wu (pp. 22–23). The dot's draft gave p. 21; the post-training sentence is on p. 22. ^f4
- **Agent coordination as its own technology.** Trammell adds "agent parallelizability", a technology that sets how many agents can usefully work at once (p. 24). Trammell writes that "Automated researchers may be systematically easier to parallelize than human researchers", possibly yielding "a large, one-time increase" (p. 24). ^f5

## Views

- **Trammell: whether automation accelerates AI depends on an unmeasured comparison.** "If relieving parallelization constraints is no harder than growing the stock of effective research inputs, then automating AI R&D will cause AI development to accelerate almost as quickly as in the Cobb-Douglas case. Otherwise, parallelization constraints will eventually bind, and automating AI R&D may have little impact on the speed of AI development in the long run" (Abstract). Trammell commits to neither branch. ^v1
- **Trammell: the parameters can be measured.** "Many of these parameters have not yet been estimated, but they are all estimable in principle with the right experiments" (p. 26). Trammell proposes two tests. One would "document how much progress an ever larger number of AI agents can make on a well-defined problem, such as NanoGPT speedrun, in finite time". The other would examine whether past NanoGPT speedrun improvements were separable or had to be found in sequence (p. 26). These are proposals; no results are reported. ^v2
- **Trammell: both sides of the serial-experiments debate have a point.** Some argue that progress will be held back by serial experiments; others that enough compute could simulate them away. "This paper offers a model capturing both insights. Today, we do not have the technology that would let us absorb large quantities of compute in ways that radically accelerate medical research. In the future, we may. But developing this technology itself will take time" (pp. 25–26). ^v3

## Summary

Standard semi-endogenous growth models let research progress rise without limit as research inputs rise. With enough researchers, any frontier can be pushed arbitrarily fast. Trammell argues this is implausible because R&D is nonrival: duplicated work adds nothing. How many inputs can be used productively at once is limited by current technology, such as tools, coordination and the time it takes to run experiments. The paper models technology and research inputs as gross complements. The prevailing technology caps how much of the input stock can be absorbed, and the cap rises as technology improves.

In the one-sector model, automating R&D still gives hyperbolic growth if returns are high enough. But the explosion may come later, or not at all, depending on how hard it is to relax the parallelization constraint compared with growing inputs. The multi-sector version, which closely resembles the Davidson et al. network model, shows that a larger technology network gives more chances for such constraints to delay an explosion.

The AI application builds a stylized network from scaling laws. Parameter efficiency, data efficiency and "agent parallelizability" each need both cognition (inference) and experiments (training compute). Serial computation scales with model depth, which limits how far either can be run in parallel.

The paper estimates no parameters, so it offers no forecast or date. It explains why counts of "millions of automated researchers" do not translate directly into speed-ups, and it names experiments that would settle the question.

## Key numbers

- None estimated. The worked illustration on p. 21: storing every binary-weight 10-trillion-parameter model would need a cube so large that light would take over 10 to the power 10^12 years to cross it. The exponent is reconstructed from a garbled extraction.

## Methods and limits

- Pure theory. Its conclusions turn on parameters (for example, the ease of relieving parallelization constraints relative to growing inputs) that nobody has measured.
- The AI application sets aside post-training, fixes researcher capability at the automation threshold while numbers grow, and treats experiments as partial training runs. Each choice limits how directly it applies to current frontier pipelines, where post-training and smarter models matter.
- It addresses a different gap from The Dynamics of Intelligence Explosions (Ord's feedback-cycle duration). Both argue that standard models overstate how quickly an explosion would unfold.
