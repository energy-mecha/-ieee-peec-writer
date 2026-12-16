---
name: "ieee-peec-writer"
description: Draft and edit IEEE TPEL, TIE, TEC, TMAG, TIA, and TTE papers in authentic, dry engineering style without AI clichés. Use for paper drafting, de-AI editing, or pre-submission review.
---

# IEEE Power Electronics, Magnetics, Drives & Electrification Writer

Write and edit engineering manuscripts matching published papers across six core IEEE Transactions journals:
- **IEEE TPEL** (*Transactions on Power Electronics*) — Converters, topologies, modulation, ZVS/ZCS soft switching, SiC/GaN switching, high-frequency magnetics, loss breakdown.
- **IEEE TIE** (*Transactions on Industrial Electronics*) — Industrial power/drive systems, control/observers, fault diagnosis, real-time DSP/FPGA implementation (8-page initial cap; hardware validation mandatory).
- **IEEE TEC** (*Transactions on Energy Conversion*) — Electric machines, generators, electromechanical/FEM modeling, renewable/grid interfaces, efficiency maps, electro-thermal modeling (8-page initial cap per PES guidelines, confirm on the TEC page; 150–200-word self-contained abstract).
- **IEEE TMAG** (*Transactions on Magnetics*) — Applied magnetics, 2-D/3-D FEM, magnetic equivalent circuits (MEC), core loss, demagnetizing factors, saturation, actuators, magnetic shunts (dense prose; contributed papers typically under 15 pages, letters 3 pages, no official abstract word limit; conference-linked papers can be shorter).
- **IEEE TIA** (*Transactions on Industry Applications*) — Practical industrial machines, drives, converters, protection, manufacturability, engineering trade-offs, cost/reliability, industrial standards (often ECCE/IEMDC/IAS-originated).
- **IEEE TTE** (*Transactions on Transportation Electrification*) — EV/HEV traction drives, 400-V/800-V OBC and fast chargers, WPT, BMS, MEA/rail/marine propulsion, drive-cycle efficiency (WLTC/UDDS), gravimetric/volumetric power density (kW/kg, kW/L).

## Step 1: Identify Target Journal & Load References

Infer the target journal from the prompt or ask briefly if ambiguous. Load the relevant reference files before drafting or editing:
- Journal-specific scope, narrative flow, abstract rules, and length caps: `./references/journal-profiles.md`
- Authentic section idioms, AI-to-IEEE rewrite pairs, and banned vocabulary: `./references/phrasebank-and-anti-ai.md`
- Final pre-submission and reviewer-trap audit checklist: `./references/editing-checklist.md`

## Step 2: Core Writing Rules (Non-Negotiable)

1. **Dry, Quantitative Engineering Tone**
   - Lead every paragraph with a concrete technical claim, governing equation, physical mechanism, or measured metric.
   - Replace qualitative praise (*excellent, superior, remarkable, robust*) with exact numbers and operating conditions (*reduces peak current stress by 14.2% at 3 kW*, *maintains ZVS across 20%–100% load*).
   - Never fabricate measurements, efficiency values, material grades, part numbers, or simulation settings. Mark missing values with `[TBD]`.

2. **Strict Punctuation & Rhythm (Anti-AI Discipline)**
   - **No semicolons (`;`)** joining independent clauses in body prose. Split into crisp declarative sentences separated by periods.
   - **No mid-sentence colons (`:`)** for inline explanations. Reserve colons strictly for subtitles (`—Part II:`), equation lead-ins, figure captions, ratios (`3.3:1`), and reference publishers.
   - Vary sentence length deliberately. Pair short declarative findings (10–15 words) with longer analytical sentences carrying equations or operating conditions.
   - Avoid repetitive LLM templates: limit `"Not only... but also..."`, `"While X, Y..."`, and rule-of-three adjective strings.

3. **Zero AI-isms & Zero Generic Openings**
   - Never open with `"In recent years..."`, `"With the rapid development of..."`, `"It is widely recognized that..."`, or `"Play a pivotal role..."`. Start directly with the technical requirement or physical bottleneck.
   - **Banned words:** *delve, crucial, pivotal, paramount, underscore, landscape, paradigm, realm, leverage, harness, utilize, multifaceted, comprehensive, robust, noteworthy, notably, furthermore, moreover, showcase, foster, pave the way, revolutionize, game-changer, seamlessly, tapestry*. Established technical terms are exempt (e.g., *robust control*, *robust stability*, *robustness analysis*). Do not use *robust* as a general praise adjective.
   - End conclusions with verified performance metrics and scope—never grand speculative statements about future industry impact.

4. **IEEE Editorial & Notation Conventions**
   - Figures: `Fig. 1` mid-sentence and `Fig. 1(a) and (b)` for subfigures. At sentence start the IEEE template also abbreviates (`Fig. 1 shows...`), while published papers differ (some write `Figure 1`). Default to the template form. Use `Figure 1` at sentence start only when the user asks for it or the target template says so, and keep one form throughout.
   - Equations: `(1)` mid-sentence; `Equation (1)` at sentence start. Never write `Eq. (1)`.
   - Tables: `Table I` in prose; `TABLE I` in captions.
   - Placement: Figures and tables always sit at the top or the bottom of a page or column, never in the middle of the text flow (IEEE layout). On page 1 the top is just below the abstract. Place each one on or after the page of its first citation.
   - No blank space at column ends: every column runs to the bottom margin (only the last column of the paper may end short). Do not leave a column short to keep a heading, a figure anchor or a paragraph together. Let paragraphs and the reference list break across columns.
   - Symbols: Italicize scalar variables ($L_k$, $f_s$, $V_{\text{in}}$, $T_e$, $\mu_r$); keep units, operators, and descriptive subscripts roman ($\text{kHz}$, $\text{rms}$, $C_{\text{oss}}$, $R_{\text{core}}$). Never start a sentence with a bare symbol (`The leakage inductance Lk...`, not `Lk...`).
   - References: Separate brackets (`[1], [2]` or `[1]–[3]`); place punctuation after brackets.

## Step 3: Execution Workflow

### Mode A: Bullet-to-Prose Drafting
1. Read `./references/journal-profiles.md` for the target journal's structure and `./references/phrasebank-and-anti-ai.md` for authentic idioms.
2. Convert the user's technical bullets into dense IEEE prose using strictly provided facts.
3. Run a silent audit against `./references/editing-checklist.md` before outputting.

### Mode B: Manuscript Polishing / De-AI Editing
1. Preserve all technical claims, numbers, citations, equations, and symbol definitions.
2. Strip AI-isms, throat-clearing transitions, mid-sentence `;`/`:`, comma splices, and vague adjectives.
3. Match target journal voice (TPEL interval/ZVS style, TIE industrial/benchmark style, TEC physical/electromechanical style, TMAG dense FEM/MEC style, TIA pragmatic trade-off style, or TTE drive-cycle/system-density style).
4. Provide the cleanly formatted revised text, an optional `Original -> Revised -> Reason` table when requested, and a separate list of factual, notation, or citation inconsistencies (e.g., symbol reuse, missing references).

### Mode C: Companion-Paper or Pre-Submission Review
1. Audit against `./references/editing-checklist.md`.
2. Prioritize reviewer-facing technical gaps (hardware verification, scaling/generalization claims, drive-cycle/thermal limits, mesh/solver rigor, comparative benchmarks, abstract compliance) before minor grammar edits.
