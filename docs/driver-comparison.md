# Driver Comparison: Accuton CELL Mod vs. Stock PMC8-2

Engineering comparison between the **Accuton CELL / ceramic-sandwich** transducers specified in [project-spec.md](project-spec.md) and the **stock PMC8-2** driver complement.

> **Note on stock data:** PMC does not publish full Thiele/Small parameters or individual driver datasheets for its bespoke PMC8-2 drivers. Stock entries below reflect published PMC8-2 / `PMC55` / SB Acoustics specifications.

---

## 1. Side-by-Side Driver Comparison

| Band | Stock PMC8-2 | Accuton CELL Mod | Key Engineering Difference |
|---|---|---|---|
| **HF (1")** | **Custom 27 mm SB Acoustics** soft textile dome | **`C25-4-158`** 25 mm ceramic dome (4 Ω, 93.5 dB, 100 W, $S_d = 5.94\text{ cm}^2$) | Accuton pushes diaphragm breakup well above the audible band (>25 kHz) with an underhung double-neodymium motor; stock SB Acoustics is a well-damped soft dome with a traditional faceplate. |
| **MF (2")** | **`PMC55`** 55 mm soft textile dome in `n-compass` waveguide | **`C51-6-286`** 51 mm ceramic dome (6 Ω, 93 dB, 120 W, $F_s = 581\text{ Hz}$, $X_{\max} = \pm 0.8\text{ mm}$) | `PMC55` tolerates lower crossovers (~600 Hz in PMC 3-way designs) with soft-dome forgivingness. `C51-6-286` offers lower distortion and faster transient decay, **but** Accuton recommends crossing **$\ge 800\text{ Hz}$**. |
| **LF (2× 8")** | **Custom 8" PMC** long-throw woofers (20 mm excursion cited, 400 W/ch amp) | **`S220-6-222`** 8.5" ceramic-sandwich cone (6 Ω, 91.5 dB, 150 W, $F_s \approx 21\text{–}25\text{ Hz}$, $X_{\max} = \pm 5.25\text{ mm}$, $V_{as} \approx 90\text{–}139\text{ L}$) | `S220-6-222` pairs an underhung 120 mm Neo motor with an ultra-stiff ceramic-sandwich cone for clean upper-bass/lower-midrange up to ~1 kHz, **but** has less linear excursion ($\pm 5.25\text{ mm}$) and thermal power rating (150 W vs. 400 W amp rail) than the stock long-throw woofers. |
| **Waveguide** | Stock **`n-compass`** molded diffuser/waveguide | **Custom CNC aluminum** dual waveguide (rear-clamped CELL) | Stock `n-compass` targets wide, uniform dispersion. The CNC plate targets tighter directivity control (suppressing desk/sidewall reflections per [performance-goals.md](performance-goals.md)) **and** acoustic loading near 600–800 Hz to protect the `C51-6-286`. |

---

## 2. Strengths & Trade-Offs of the Accuton Platform

### Why Accuton Is Used
- **Pistonic rigidity ($\alpha\text{-Al}_2\text{O}_3$ ceramic & ceramic-sandwich):** High stiffness-to-weight ratio keeps cone/dome breakup outside the operating passband (eliminating the need for grille cutouts on the `C25` and `C51` CELL domes).
- **Underhung neodymium motors:** Across all three drivers, the short voice coil remains inside the magnetic gap over its linear stroke, paired with vented titanium voice coil formers—yielding very low harmonic/intermodulation distortion, low inductance, and minimal power compression.
- **Flangeless CELL packaging (`C25`, `C51`):** Straight machined aluminum cylinders (`57.6 mm` and `85.6 mm` OD) clamp from behind the CNC aluminum plate, enabling tighter center-to-center spacing (~82–90 mm) and eliminating front-flange diffraction.

### Engineering Constraints & Risks
1. **The Midrange Crossover Squeeze (`C51-6-286` vs. `PMC55`):**
   - With $F_s = 581\text{ Hz}$ and $X_{\max} = \pm 0.8\text{ mm}$, the `C51-6-286` cannot be crossed as low as a 2" soft dome.
   - The `S220-6-222` woofers must play higher (~800–1,000 Hz, well within their rigid pistonic band), **and** the CNC waveguide must provide meaningful radiation-resistance loading near 600–800 Hz to preserve excursion headroom.
2. **LF Headroom vs. Linearity (`S220-6-222` vs. Stock 8" LF):**
   - On a standalone PMC8-2 cabinet, the stock long-throw 8" woofers likely retain higher raw 25–50 Hz SPL headroom before limiting (target 113 dB continuous / 125 dB peak @ 1 m).
   - Pairing the mains with the **2× `S220-6-222` sub extension** (`PMC8-2 SUB` conversion, four 8.5" drivers per side) restores low-frequency headroom while maintaining the low-distortion ceramic-sandwich signature.
3. **Crossover & DSP Requirements:**
   - Low internal damping in ceramic diaphragms makes steep, well-behaved filtering essential to avoid exciting high-Q out-of-band breakup.
   - Stock SoundAlign™ user EQ/boundary trims do not expose the factory 3-way crossover or excursion limiters, so Stage 1 / Stage 6 must verify either internal DSP reprogramming or an external/replacement DSP + amp architecture.
4. **Physical Fragility:** Pure ceramic domes (`C25`, `C51`) will shatter on direct mechanical impact; handling jigs and protective procedures are required during assembly and testing.
