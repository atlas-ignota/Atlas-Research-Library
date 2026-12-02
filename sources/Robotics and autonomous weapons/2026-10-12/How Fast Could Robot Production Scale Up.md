---
type: source
kind: report
title: "How fast could robot production scale up?"
author: ["Denain, Jean-Stanislas", "Rivière, Yann", "Epoch AI"]
issued: 2026-04-22
publisher: "Epoch AI"
link: "https://epoch.ai/publications/how-fast-could-robot-production-scale-up"
accessed: "2026-10-15"
license: "CC BY (Creative Commons Attribution, as stated on the page)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Humanoid robot production and component supply"]
found-by: "dot"
written-by: "claude-opus-5-5 (from a dot additions file, checked against the source)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How fast could robot production scale up?

**Provenance.** An Epoch AI publication dated 22 April 2026, by Jean-Stanislas Denain and Yann Rivière. The dot proposed two qualifying facts from it as an addition to a note in Cody Sumter's capability-projection project (`inbox/dot 2026-10-12 0613/additions.md`). No source note existed for the work in `sources/` or `10 sources/`, so claude-1's importer wrote this one on 2026-10-12 after reading the whole public article with `fetch-source`. In the original October 12 pass, the linked notes document and bill-of-materials spreadsheet were not opened. Selected notes passages and two spreadsheet tabs were checked on October 15, as recorded below; supplier data remain unaudited.

**Who is behind it.** Denain is a senior researcher at Epoch AI who leads its Insights team; Rivière is described as "a professional forecaster". Epoch AI studies AI trends. "This work was funded by a donation from Girish Sastry" (Acknowledgements). Reviewers thanked include Daniel Kokotajlo, and Romeo Dean is credited with ideas behind the components section. The piece is a transparent conditional forecast, not advocacy.

## Facts

- Production in 2025, by Epoch's estimate: "roughly 16,000 humanoids (doubling every 6 months), 81,000 quadrupeds (doubling every 10 months), 570,000 robotic arms (doubling every 8 years), 33 million wheeled robots, and 16 million drones" (main findings). Original estimate; underlying data in the notes document. ^f1
- The component ceilings are theoretical maxima: "they assume the entire global supply of each component is redirected to robot production. In practice, these components serve other markets that won't simply disappear, so the real-world ceilings are lower" ("Getting the components", first paragraph). As of April 2026. ^f2
- The binding component today: high-precision reducers "currently cap humanoid production at roughly 500,000 units/year — about 30x current output — and quadruped production at about 750,000/year" (main findings). The cap assumes "6 planetary reducers and 4 cycloidal reducers per humanoid" ("Reducers are the closest to a binding constraint"). ^f3
- The analysis excludes automation of the scale-up itself: "we don't attempt to model how superintelligent AI directing the scale-up would change the picture. Instead, we assume throughout that ordinary human engineers, managers, and factory workers are running things" (introduction, last paragraph before the main findings). Robots building robots is also "mostly set aside". ^f4
- Factory latency: new factories "can take as little as 6 to 9 months to build in China (though they usually take 10 to 12 months) and 2+ years in most Western countries" (main findings). ^f5
- Historical demand shocks (WWII mobilisation, Ukraine-war drones and shells) "accelerated production growth rates by 1.4–2.2x in the most comparable cases" (main findings; case table in "How fast can production scale following demand shocks?"). ^f6

## Views

- **Denain and Rivière: humanoid output three years after a late-2027 demand shock.** "an annualized production of 1.5–3 million/year by EOY 2030 seems clearly achievable. 5–10 million/year looks plausible if reducer capacity expands aggressively and multiple factory waves complete on schedule. Above 15 million/year would require things going unusually well" ("Putting it together"). They say the numbers "carry wide error bars". ^v1
- **The authors: reducers can scale.** Under a demand shock "a 10–30x increase is plausible, supporting 5–15 million humanoids per year. Reducers may remain a binding constraint, but at a much higher absolute ceiling than today" ("How could reducer production scale?"). Their reasoning: tolerances are in micrometres, no clean rooms are needed, and Chinese manufacturers are expanding aggressively. ^v2
- **The authors: wartime analogies cut both ways.** A robotics demand shock "could be far larger in economic magnitude than anything in our table", but "wartime cases are unusual in that the government can use its authority to redirect entire industries" ("How should we read these reference classes?"). ^v3
- **The authors: robots building robots would compress these timelines.** "This recursive dynamic would compress the timelines described above, at least after the first few waves of production" ("Putting it together"); they leave it to future work. ^v4

## Summary

Epoch asks how fast physical robot output could grow if capabilities jumped and demand became effectively unlimited. It combines two views. The outside view takes current production and growth (humanoids tiny but doubling every six months; arms mature and slow) and historical demand shocks, which raised growth rates by 1.4–2.2x and imply 10–30 million humanoids a year by end-2030 after a late-2027 shock. The inside view looks at what would bind: factories (6–9 months to build in China, two years or more in the West, 6–10 months to retrofit a car plant) and components. Most components are abundant; precision reducers are the exception, capping humanoids at about 500,000 a year if the whole world supply went to robots. The inside view gives lower central numbers than the reference classes: 1.5–3 million humanoids a year by end-2030 as clearly achievable, 5–10 million as plausible, above 15 million only if things go unusually well. Quadrupeds and especially drones can scale faster.

The dot's addition is right that two assumptions keep these numbers from being hard upper bounds: the component ceilings assume all world supply goes to robots, and the whole analysis assumes human-run industry, setting aside both robots building robots and superintelligent direction of the build-out.

## Key numbers

- 2025 production: ~16,000 humanoids, ~81,000 quadrupeds, ~570,000 arms, ~33 million wheeled robots, ~16 million drones (main findings; table under "Where robot production stands today"). See ^f1.
- Reducer cap: ~500,000 humanoids and ~750,000 quadrupeds a year (main findings; reducer table). See ^f3.
- Factory build: 6–9 months in China at best, usually 10–12; 2+ years in the West; US car-plant retool 6–10 months ("Building factories"). See ^f5.
- 10 million humanoids a year would need about 110 million sq ft, roughly 20 Tesla Texas-scale plants, 40,000 construction workers and 40,000–120,000 operating staff ("How many factories and workers would be needed?").
- End-2030 after a late-2027 shock: humanoids 1.5–3 million (clearly achievable) to 5–10 million (plausible); quadrupeds 8–15 million central; drones 100–200 million achievable ("Putting it together"). See ^v1.

## Methods and limits

- Reference classes are few and heterogeneous (six cases in the main table), and the wartime ones involve state direction of industry.
- The component ceilings rest on public production estimates the authors call likely lower bounds, and on a low-to-medium-end bill of materials without dexterous hands; Tesla-style hands could triple reducer demand.
- Human-run industry is assumed throughout, so the numbers do not bound a scale-up directed by advanced AI.
- Original October 12 reading did not cover the linked notes, spreadsheet or Metaculus questions. October 15 targeted checks cover the production-trend table, drone arithmetic, component caveat and two component-spreadsheet tabs; supplier citations, forecasting code and headline forecasts remain unchecked.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed) — epoch-robot-production

**Provenance and reading scope.** Notes section1.1 production-trend table, humanoid reconstruction, drone reconstruction, section2.2 component caveat; component spreadsheet values and formulas inspected. Supplier citations and forecasting dataset/code not audited.

**Reading boundary.** Independently checked selected production reconstruction, the trend table, drone worked example, component caveat and both component-spreadsheet tabs in the live linked edition. Supplier citations, dataset/code and headline forecasts were not audited; this is not an archived April snapshot.

The §1.1 table labels 62.3x as annual growth based on a 36-month trend beside six-month doubling. If 62.3x denotes three-year growth, its annual multiple is 3.964 and doubling time 6.039 months; if annual, doubling takes 2.013 months. The printed 2020 drone operands yield 1,698,821, whereas the displayed result is 598,728. These are documentation discrepancies, with intended values and forecast consequences unestablished. The component sheet reproduces 500,000 humanoids and 750,000 quadrupeds under the listed reducer supply and per-robot inputs. Section 2.2 explicitly describes component figures as order-of-magnitude proxies without a uniform year.

### Checked facts and source qualifications

- The table labels62.3x as annual growth based on36-month trend while giving6-month doubling. Exact text: "Annual growth rate (based on 36-month trend)". (Notes §1.1, Current doubling rates (2022–2025); adjacent Doubling every row lists6 months.). As checked 2026-10-15; verified. ^c2add-20261015-1-f1
- Printed 2020 commercial-drone result is598,728, following5,000,000×(0.2536/0.7464). Exact text: "598,728". (Notes §1.1, Drones, Filling the gaps in commercial drones data). As checked 2026-10-15; verified. ^c2add-20261015-1-f2
- Component estimates mix production, cumulative shipments, market sizes and upstream proxies, without a uniform year. Exact text: "order-of-magnitude estimates". (Notes §2.2 opening methodological caveat). As checked 2026-10-15; verified. ^c2add-20261015-1-f3
- Spreadsheet supports the displayed reducer ceilings under its inputs. (Humanoids production!B4:D5; Needs by form factor!B2:F4; summaryD23/F23.). As checked 2026-10-15; verified. ^c2add-20261015-1-f4
- Reading62.3x as a36-month total reconciles the doubling time; this is an arithmetic interpretation, not verified author intent or proof of which growth value entered forecasts. As checked 2026-10-15; qualified. ^c2add-20261015-1-f5

### Primary routes checked

- https://docs.google.com/document/d/1dWwBaP7karJq0gU-e_XtCCqiVExLTKVJEafi4w2Nl5M/export?format=html — Readable live research notes
- https://docs.google.com/spreadsheets/d/18A6KUXpmzQOlNgHU96yydNdzCliZ0I9ypQFuIRKxCfA/export?format=xlsx — XLSX read directly in memory via .NET ZipFile/XML; tabs Humanoids production and Needs by form factor
