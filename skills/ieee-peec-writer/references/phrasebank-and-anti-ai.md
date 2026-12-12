# Authentic Phrasebank & Anti-AI Guide (TPEL / TIE / TEC / TMAG / TIA / TTE)

## 1. Banned AI-isms and Authentic IEEE Replacements

| Avoid (LLM / AI-isms) | Use Instead (Authentic IEEE Style) |
| :--- | :--- |
| delve into, explore, shed light on | analyze, investigate, derive, formulate, clarify |
| crucial, pivotal, paramount, vital | critical, primary, required, dominant |
| landscape, paradigm, realm, tapestry | domain, architecture, topology, framework |
| leverage, harness, utilize | use, employ, apply, exploit (only for a specific physical effect) |
| comprehensive, multifaceted, holistic | detailed, analytical, full-order (or omit and state scope directly) |
| robust (as praise), superior, remarkable, exceptional | state exact condition (e.g., *stable under ±30% inductance variation*). Keep *robust control*, *robust stability*, and *robustness analysis* when they name the technique. |
| noteworthy, notably, it is worth noting | delete transition; state the technical observation directly |
| furthermore, moreover, additionally | delete or use plain *In addition,* sparingly (max once per page) |
| showcase, demonstrate the efficacy of | confirm, validate, show, verify |
| pave the way for, revolutionize, foster | delete entirely; end with verified engineering scope |
| hardly matters, found by trial | has a negligible influence on, determined empirically |

---

## 2. Section-by-Section Authentic Idioms

### Abstract & Introduction (All 6 Journals)
- **Opening directly with the technical problem:**
  - *TPEL:* `"The leakage inductance L_k governs both the power transfer and the ZVS range of a dual-active-bridge (DAB) converter [1]."`
  - *TIE:* `"Conventional model predictive control relies on accurate stator inductance values, causing steady-state current ripple under magnetic saturation [1]."`
  - *TEC:* `"High-speed permanent-magnet synchronous machines experience elevated stator iron and rotor eddy-current losses under pulsewidth-modulated excitation [1]."`
  - *TMAG:* `"Sliding a ferrite bar into the inter-winding gap varies the leakage inductance of a high-frequency transformer without requiring an external inductor [1]."`
  - *TIA:* `"Industrial variable-speed induction motor drives operating in high-ambient environments require conservative thermal margins to meet Class F insulation limits [1]."`
  - *TTE:* `"Onboard chargers for 800-V electric vehicles must maintain high efficiency across a wide battery voltage range of 250–900 V while achieving volumetric power densities above 4 kW/L [1]."`
- **Stating the literature gap (dry contrast):**
  - `"Existing methods extend soft switching by adding auxiliary resonant networks [2], [3], which increases component count and conduction loss."`
  - `"Although 3-D finite-element analysis captures fringing fields accurately [4], its computational cost precludes direct use inside iterative multi-frequency sizing loops."`
- **Connecting companion papers (Part I / Part II):**
  - `"Building on the physical shunt mechanism and MEC established in Part I [4], this paper formulates a systematic design procedure..."`

### Modeling, Operating Principle & Design
- **TPEL (Switching intervals & ZVS):**
  - `"Prior to t0, switches S1 and S4 conduct, and the primary current increases linearly."`
  - `"Interval 1 [t0, t1]: At t = t0, S1 turns OFF. The inductor current charges C_oss1 and discharges C_oss2."`
  - `"To guarantee ZVS turn-on of S2, the stored inductive energy at t0 must discharge the bridge-leg output capacitances within the dead time td."`
- **TIE (Control, observers & real-time execution):**
  - `"To compensate for the one-step digital delay, the stator current is predicted at instant k + 1 as"`
  - `"Choosing the Lyapunov candidate V = 0.5 e^T P e yields a negative-definite time derivative for k_p > 0."`
  - `"The proposed algorithm executes in 14.5 us on a TMS320F28379D DSP at a 20-kHz sampling frequency."`
- **TEC (Electromagnetic & electromechanical causality):**
  - `"Assuming infinite core permeability and negligible end-winding effects, the radial air-gap flux density is expressed as"`
  - `"Magnetic saturation is incorporated iteratively by updating the local chord permeability from the measured B-H characteristic."`
- **TMAG (FEM setup, MEC & physical mechanism):**
  - `"A 3-D magnetostatic A-formulation using second-order Nedelec elements (half-symmetry model, approximately 3.8 x 10^5 degrees of freedom) is solved with the secondary shorted."`
  - `"The resulting L_k = 2W / I_1^2 is cross-checked against L_11 - M^2 / L_22, yielding a discrepancy below 0.1%."`
  - `"Because R_ext is approximately 326 times R_core, the insert permeability has a negligible influence on L_k for mu_r >= 1000."`
- **TIA (Practical constraints, manufacturability & trade-offs):**
  - `"To accommodate winding tolerances and mechanical actuation, the bar thickness is constrained to t_b = g_f - 1.0 mm, providing a 0.5-mm clearance per side."`
  - `"Increasing the slot fill factor from 0.42 to 0.48 lowers stator copper loss by 12.6% but complicates automated insertion and increases manufacturing cost."`
- **TTE (Mission profiles, drive cycles & power density):**
  - `"Rather than optimizing solely at the 100-kW peak point, the traction motor geometry is sized to minimize energy loss over the Worldwide Harmonized Light Vehicles Test Cycle (WLTC)."`
  - `"The 11-kW onboard charger prototype occupies 2.4 L and weighs 3.1 kg, achieving a volumetric power density of 4.58 kW/L and a gravimetric power density of 3.55 kW/kg."`

### Results, Comparisons & Discrepancy Attribution
- **Reporting measurements:**
  - `"Fig. 8 shows the steady-state experimental waveforms at Vin = 400 V, Vout = 400 V, and P = 3 kW."`
  - `"The measured peak efficiency reaches 97.8% at 1.8 kW, and the WLTC-weighted efficiency improves by 1.9 percentage points over the baseline design."`
- **Attributing modeling-vs.-measurement error:**
  - `"The 6.0% RMS discrepancy between the MEC and measurements is attributed to axial winding positioning tolerances and turn distribution."`
  - `"The slightly higher measured core loss at 150 kHz stems from minor hysteresis loops and localized flux crowding near the core corners."`
  - `"The remaining 1.4% efficiency gap originates from unmodeled PCB trace resistance, dead-time distortion, and gate-drive losses."`

---

## 3. Before / After Rewrite Examples

### Example 1 — TMAG Physical Mechanism & Results
- **AI-style (Avoid):**
  > Notably, the 3-D FEM results underscore a pivotal physical insight: the ferrite bar does not store the leakage energy; rather, it leverages its high permeability to act as a shunt, while its permeability hardly matters as long as it is sufficiently high.
- **IEEE TMAG Style (Target):**
  > The 3-D FEM confirms the shunt mechanism described by (2). The insert bar stores less than 1% of the total leakage energy, whereas the energy stored in the surrounding air increases from 60% to 76% as insertion depth increases from 0 to 50 mm. Varying the bar permeability alone alters L_k by less than 1% for mu_r >= 1000.

### Example 2 — TIA Industrial Design Trade-Off
- **AI-style (Avoid):**
  > Furthermore, the proposed motor design showcases a comprehensive and robust balance between thermal performance, cost-effectiveness, and manufacturability, paving the way for next-generation industrial applications.
- **IEEE TIA Style (Target):**
  > Replacing distributed windings with hairpin conductors reduces end-winding axial length by 24% and lowers hotspot temperature by 11.4 C at rated continuous duty (S1) under 40 C ambient air. Although ac copper loss increases by 8.2% at maximum speed, total loss remains 5.1% lower than that of the baseline industrial induction motor.

### Example 3 — TTE EV Charger / Drivetrain Verification
- **AI-style (Avoid):**
  > In recent years, the rapid expansion of electric vehicles has made high-efficiency onboard chargers crucial in the transportation electrification landscape. Leveraging variable leakage inductance, our converter not only delivers remarkable efficiency, but also fosters superior ZVS performance across all conditions.
- **IEEE TTE Style (Target):**
  > Onboard chargers for electric vehicles experience wide battery-voltage and load variations that degrade zero-voltage-switching (ZVS) performance in fixed-inductance dual-active-bridge converters [1]. Over a 340–460 V output range and 300 W–3 kW load grid at 100 kHz, the proposed variable-leakage transformer extends dual-bridge ZVS coverage from 60% to 91% and maintains approximately 91% coverage from 50 to 200 kHz.
