# Pre-Submission Style & Technical Audit Checklist (TPEL / TIE / TEC / TMAG / TIA / TTE)

Run this checklist silently before finalizing any drafted or edited section, and explicitly flag unresolved technical items for the author.

## 1. Anti-AI & Prose Discipline (All Journals)
- [ ] Zero banned AI-isms (*delve, crucial, pivotal, underscore, landscape, paradigm, leverage, harness, utilize, comprehensive, robust, noteworthy, furthermore, moreover, showcase, foster, pave the way*). Technical terms such as *robust control* and *robust stability* are exempt.
- [ ] Zero generic openings (*"In recent years..."*, *"With the rapid development..."*).
- [ ] Zero semicolons (`;`) joining independent clauses in body prose.
- [ ] Zero mid-sentence colons (`:`) used for inline explanations (allowed only in subtitles, equation lead-ins, captions, ratios, and references).
- [ ] Sentence lengths vary naturally; no consecutive walls of identical 25-word clauses.
- [ ] No repetitive `"Not only... but also..."` or rule-of-three adjective padding.
- [ ] Conclusion states verified metrics and scope only—zero speculative future hype.

## 2. IEEE Formatting & Mathematical Hygiene (All Journals)
- [ ] `Fig. X` mid-sentence and, by the IEEE template default, at sentence start (use `Figure X` there only on user or template request, one form throughout); `(X)` mid-sentence, `Equation (X)` at sentence start; `Table X` in prose; `TABLE X` in captions.
- [ ] Every figure and table sits at the top or the bottom of a page or column (never mid-text), on or after the page of its first citation.
- [ ] No column ends with blank space (only the last column of the paper may be short); check the rendered PDF page by page.
- [ ] No sentence begins with a bare variable symbol (`L_min`, `k_b`, `N_1`).
- [ ] Every symbol is defined upon first use and never reused for two distinct physical quantities (e.g., distinguish main core effective area $A_e$ or $A_c$ from insert fringing area $A_{e,b}$; unify position variable $d$ vs. $s$).
- [ ] Units follow IEEE spacing (`100 kHz`, `3 kW`, `400 V`, `70 mm x 19.6 mm x 10.7 mm`; hyphenated only as compound modifiers like `3-kW prototype`, `100-kHz sweep`).
- [ ] All references are cited in ascending numerical order (`[1]`, `[2]`, `[3]`) with zero unreferenced entries and zero missing citation numbers.

## 3. Journal-Specific Reviewer Traps
- **TPEL:**
  - [ ] ZVS/ZCS conditions explicitly account for switch output capacitance ($C_{\text{oss}}$) and dead time ($t_d$), not only inductor current polarity.
  - [ ] Mode intervals cover a complete half-switching period cleanly with consistent polarity conventions.
  - [ ] Efficiency metrics specify voltage, load range, and whether gate-drive/auxiliary power is included.
- **TIE:**
  - [ ] Physical hardware test rig details (semiconductors, sensors, DSP/FPGA, sampling frequency, execution time) are clearly reported.
  - [ ] Quantitative comparison against 2–4 prior methods is included (preferably in a benchmark table).
  - [ ] Strict 8-page initial submission budget is respected.
- **TEC:**
  - [ ] Initial submission fits the PES page limit (8 pages per PES guidelines, confirm on the TEC page).
  - [ ] Abstract is 150–200 words, single paragraph, self-contained, without citations, displayed equations, or unnecessary acronyms.
  - [ ] Analytical/FEM vs. measurement errors are quantified (RMS or max %) and attributed to concrete physical causes.
  - [ ] Saturation, thermal, mechanical, or grid-code operating bounds are explicitly addressed.
- **TMAG:**
  - [ ] FEM solver formulation ($A$-formulation, $T$-$\Omega$), element order, symmetry, and DOF/mesh convergence are stated.
  - [ ] Material specifications (grade, $\mu_r$, lamination thickness, nonlinear $B$-$H$) and core-loss model (Steinmetz/iGSE) are explicit.
  - [ ] No contradictory modeling claims (e.g., calling a model `"fit-free"` while simultaneously using `"FEM-fitted"` empirical coefficients).
  - [ ] Length fits the target format (contributed paper, 3-page Letter, or conference-linked paper under that conference's instructions).
- **TIA:**
  - [ ] Practical constraints (insulation/thermal class, mechanical clearance, winding manufacturability, cost, duty cycle) are explicitly stated.
  - [ ] Engineering trade-offs and comparison against an established industrial baseline are quantified.
  - [ ] If expanded from an IAS conference paper (ECCE/IEMDC/ICEM), clear new technical extensions are evident.
- **TTE:**
  - [ ] Performance is evaluated across a realistic **drive cycle** (WLTC/UDDS/HWFET) or **wide battery-voltage/load envelope**, not solely at one rated point.
  - [ ] Volumetric and/or gravimetric power density ($\text{kW/L}$, $\text{kW/kg}$) and cooling/ambient conditions are specified for hardware prototypes.
  - [ ] Relevant transportation standards or vehicle/aircraft/rail system requirements are accurately framed.

## 4. Companion-Paper Consistency (If Part I / Part II)
- [ ] Part I and Part II explicitly cross-reference each other in Introduction and References.
- [ ] Shared physical variables, subscripts, and coordinate axes match across both manuscripts.
- [ ] Any simplified model assumption or error-metric difference between Part I and Part II is reconciled explicitly in one sentence.
