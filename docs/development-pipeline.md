# Development Pipeline

Staged engineering workflow for the **PMC8-2 Accuton CELL Mod**, structured to validate acoustic loading, directivity, and CELL rear-clamping tolerances before committing to CNC aluminum machining and fiberglass finishing.

---

## Stage 1 · Stock PMC8-2 Baseline & Donor Teardown
- **Benchmark:** Measure the stock PMC8-2 against [A01–A09](performance-goals.md), [CTA-2034-B](perceptual-transparency.md), ATL™ near-field/mouth sweeps, and cabinet panel acceleration to anchor "before" data.
- **Teardown & Metrology:** Measure the stock waveguide pocket, baffle thickness, internal ATL™ fold geometry, and verify stock SoundAlign™ DSP filter/delay/limiter capabilities versus external DSP options.

## Stage 2 · Bare-Driver Bench Characterization
- Measure actual T/S parameters, terminal impedance, and IEC-baffle / near-field sweeps + distortion (H2–H5, multitone) on the specific `S220-6-222`, `C51-6-286`, and `C25-4-158` units.
- Establish the real-world excursion and distortion floor of the `C51-6-286` ($F_s = 581\text{ Hz}$, $X_{max} = \pm 0.8\text{ mm}$) before locking waveguide throat geometry.

## Stage 3 · Acoustic Simulation & Prediction Freeze
- **LF / ATL™ Modeling:** Model `S220-6-222` in the PMC8-2 ATL™ enclosure (1D TMM + 3D FEM) to verify tuning, mouth output, and excursion safety.
- **MF/HF Waveguide Design & Simulation:** Run 3D BEM/FEM on the dual-waveguide aluminum plate (`C25-4-158` + `C51-6-286`) under the project's physical constraints:
  - **Minimum Center-to-Center Spacing:** Flangeless CELL cylinders (`57.6 mm` HF, `85.6 mm` MF) plus rear-clamp wall clearance (~82–90 mm minimum C-to-C), which sets vertical lobing and upper crossover limits.
  - **Dual Optimization Target:**
    - *Directivity (A04 / CTA-2034-B):* Match 2" MF beamwidth to 1" HF at the upper crossover (~2.5–3 kHz) and control vertical spread to suppress desk/ceiling early reflections.
    - *Acoustic Loading:* Optimize 2" MF throat/flare depth to raise radiation resistance near 581 Hz ($F_s$), giving `C51-6-286` excursion headroom within $\pm 0.8\text{ mm}$ $X_{max}$.
    - *Contour Trade:* Evaluate clean continuous profiles (e.g., OS-SE / oblate spheroid / superellipse) against the fluted/scalloped MF mouth from [concept-render.jpg](assets/concept-render.jpg) for off-axis smoothness and diffraction.
  - **Required Simulation Outputs:**
    - Radiation impedance ($R_{rad}$, $X_{rad}$) and loading gain versus a flat baffle.
    - Full 360° H/V polar maps and **CTA-2034-B** Spinorama (checking the $\le 3\text{ dB}$ A04 limit).
    - Acoustic-centre Z-offset versus frequency for crossover phase alignment.
- **Prediction Freeze:** Lock target crossover bands, slopes, acoustic-centre offsets, and expected polar/SPL curves before cutting metal.

## Stage 4 · Parametric CAD & 3D-Printed Fit/Acoustic Jig
- Model the CNC aluminum plate, precision-bored CELL throats, rear clamping rings/O-ring seals, and `S220-6-222` cutouts in parametric CAD (`cad/scripts/`).
- **Pre-CNC Gate:** 3D-print a test waveguide + rear-clamp jig to verify slip/clamp tolerances on the flangeless `C25-4-158` and `C51-6-286` cylinders and run quick bench acoustic correlation sweeps before machining aluminum.

## Stage 5 · Fiberglass Cabinet Wrap & CNC Machining
- Modify cabinet cutouts, apply the fiberglass wrap (rounded edges, sage/celadon finish), and run a structural damping & air-tightness check (panel accelerometer + burst decay vs. Stage 1).
- CNC-machine, brush, and etch the aluminum waveguide plate (including top/bottom honeycomb detailing) and rear-clamp hardware.

## Stage 6 · Single-Unit Correlation & DSP Voicing
- Assemble Unit 1. Verify low-level impedance, polarity, ATL™ correlation, and per-way crossover Integration (magnitude, phase, complex sum, polarity-inversion diagnostic) against Stage 3 frozen predictions.
- Program crossovers, acoustic-centre delay alignment, and excursion/thermal limiters.

## Stage 7 · Pair Build, Sub Extension & Blinded Stereo Comparison
- Build and pair-match Unit 2 (A03 $\le 0.5\text{ dB}$), plus the matching **full-Accuton sub extension** (2× `S220-6-222` per sub, fiberglass-wrapped with matching brushed aluminum center plate).
- Execute the full [A01–A09](performance-goals.md), [CTA-2034-B / Temporal / Integration](perceptual-transparency.md), and [exploratory nonlinear/burst-decay](verification-plan.md) suites on both main units (and verify standalone vs. full-stack LF extension/headroom with the sub extension).
- Run the blinded, level-matched stereo comparison against the physical **stock PMC8-2** pair at 1.5 m (plus 1 m and 2 m conditions).
