# Project Specification: PMC8-2 Accuton CELL Mod

## 1. Scope

Modification of a **PMC8-2** studio monitor with:
1. Accuton ceramic drivers (`C25-4-158`, `C51-6-286`, `S220-6-222`).
2. A new CNC-machined aluminum front plate with newly designed waveguides replacing the stock waveguide.
3. A fiberglass wrap applied to the enclosure.

*(Performance goals and development pipeline are intentionally deferred.)*

---

## 2. Base Platform Reference (PMC8-2)

- **Architecture:** Active 3-way ATL™ (Advanced Transmission Line) studio monitor
- **Stock Dimensions (H × W × D):** 534 × 551 × 440 mm
- **Stock Weight:** 39 kg
- **Stock Amplification:** 4 × 400 W Class-D (2 × LF, 1 × MF, 1 × HF) with DSP / SoundAlign™ network control

---

## 3. Driver Specifications

> For a side-by-side comparison and engineering trade-off analysis against the stock PMC8-2 drivers, see [driver-comparison.md](driver-comparison.md).

### 3.1 HF — Accuton C25-4-158 (1" CELL Ceramic Tweeter)
- **Type:** 1" (25 mm) ultra-hard ceramic dome, CELL concept
- **Mounting Geometry:** Flangeless straight machined aluminum cylinder; clamps from behind into a precision-bored throat
- **Nominal Impedance:** 4 Ω
- **Sensitivity:** 93.5 dB (2.83 V / 1 m)
- **Power Handling:** 100 W
- **Effective Piston Area ($S_d$):** 5.94 cm²
- **Overall Diameter:** 57.6 mm (58 mm bore/cutout)
- **Overall Depth:** 28 mm

### 3.2 MF — Accuton C51-6-286 (2" CELL Ceramic Mid-Tweeter)
- **Type:** 2" (51 mm) ultra-hard ceramic dome, CELL concept
- **Mounting Geometry:** Flangeless straight machined aluminum cylinder; clamps from behind into a precision-bored throat
- **Nominal Impedance:** 6 Ω ($R_e = 5.6\text{ }\Omega$)
- **Sensitivity:** 93 dB (2.83 V / 1 m)
- **Power Handling:** 120 W
- **Resonance Frequency ($F_s$):** 581 Hz
- **Q Factors:** $Q_{ts} = 1.21$, $Q_{ms} = 4.86$, $Q_{es} = 1.61$
- **Effective Piston Area ($S_d$):** 24 cm²
- **Linear Excursion ($X_{max}$):** ±0.8 mm
- **Overall Diameter:** 85.6 mm (86 mm bore/cutout)
- **Overall Depth:** 87 mm

### 3.3 LF — Accuton S220-6-222 (8" Ceramic-Sandwich Woofer)
- **Type:** 8.5" (220 mm) ceramic-sandwich dome woofer, neodymium motor
- **Nominal Impedance:** 6 Ω ($R_e \approx 6.5\text{–}6.7\text{ }\Omega$)
- **Sensitivity:** 91.5 dB (2.83 V / 1 m)
- **Power Handling:** 150 W
- **Resonance Frequency ($F_s$):** ~21–25 Hz
- **Q Factors:** $Q_{ts} \approx 0.20\text{–}0.26$
- **Equivalent Air Volume ($V_{as}$):** ~89.7–139 L
- **Effective Piston Area ($S_d$):** 224 cm²
- **Linear Excursion ($X_{max}$):** ±5.25 mm
- **Overall Diameter:** 220 mm
- **Baffle Cutout Diameter:** 191 mm
- **Overall Depth:** 112.5 mm
- **Magnet Assembly Diameter:** 120 mm

---

## 4. Waveguide & Front Plate Requirements

- **Material:** CNC-machined aluminum plate replacing the original PMC8-2 waveguide assembly.
- **Waveguide Integration:** Newly designed waveguide profiles for the `C25-4-158` (1" HF) and `C51-6-286` (2" MF).
- **Throat & Clamping:**
  - Precision-bored cylindrical throats matched to the outer diameters of the CELL drivers (`57.6 mm` for `C25-4-158`, `85.6 mm` for `C51-6-286`) with appropriate H7/g6-style slip/press clearance and O-ring or rear-seal provisions as needed.
  - Rear clamping mechanism (clamp rings / retaining brackets) securing the driver cylinders from behind the aluminum plate without front fasteners.

---

## 5. Cabinet, Sub Extension & Fiberglass Wrap

- **Main Monitor Enclosure:** Modified PMC8-2 cabinet adapted for the `S220-6-222` woofer cutouts (191 mm, 2× per PMC8-2) and the new aluminum waveguide plate.
- **Sub Extension (Full-Accuton Stack):** Matching PMC8-2 SUB enclosure converted to **2× `Accuton S220-6-222`** woofers (191 mm cutouts) with matching brushed aluminum center plate and dual ATL™ hex-grille vents, making the entire stack a 100% Accuton-driver system.
- **Exterior Treatment:** Fiberglass wrap over both the main monitor and sub extension enclosures with rounded edges, finished in pale sage / celadon green.

---

## 6. Visual & Industrial Design Reference

Reference render saved at [concept-render.jpg](assets/concept-render.jpg):
- **Layout:** Vertical brushed aluminum center plate flanked by ATL™ hex-grille vents (left) and dual white-cone `S220-6-222` woofers (right), stacked over a matching dual-woofer sub module.
- **Aluminum Plate Styling:** Brushed metal finish with machined/etched honeycomb detailing at the top and bottom edges of the PMC8-2 plate.
- **Note on CELL Mounting:** The concept render shows a traditional front-flanged tweeter; the actual build will use flangeless rear-clamped precision-bored throats for both `C25-4-158` and `C51-6-286`.
