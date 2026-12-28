# Performance Goals & Acoustic Objectives

> Adapted from the acceptance framework in [lldroid958/loudspeaker-engineering](https://github.com/lldroid958/loudspeaker-engineering) for the **PMC8-2 Accuton CELL Mod**, incorporating the project's core imaging, dispersion, and waveguide-loading philosophy.

---

## 1. Listening Context & Core Acoustic Philosophy

Design for critical listening at a mixing/mastering desk: **1.5 m** initial listening distance, with checks at **1 m** and **2 m**. Evaluate single-cabinet behavior before stereo pair tests, and preserve neutral tonal balance, stable imaging, and clean dynamics as SPL increases.

### 1.1 Separation vs. Spaciousness, Spread, and Width
- **Separation:** The ability to resolve individual instruments, transients, and depth planes as distinct, localized objects without mutual masking. Driven by a high direct-to-reflected ratio, low harmonic/intermodulation distortion, and smooth off-axis power response.
- **Width & Spread (Apparent Source Width):** Uncontrolled wide dispersion sprays energy into sidewalls, console/desk surfaces, and ceilings; early reflections fuse with the direct sound and artificially widen mono/center elements.
- **Accurate Spaciousness:** The monitor must not *generate* space. Dry, centered mix elements must sound tight and focused; mix-encoded reverb, panning, and hall ambience must come through solely as engineered in the recording. Controlling spread and early reflections is mandatory.

### 1.2 Dual Role of the CNC Aluminum Waveguide Plate
1. **Directivity & Reflection Control:** Control horizontal and vertical beamwidth to limit early room/desk reflections and match off-axis directivity across the `S220-6-222` → `C51-6-286` → `C25-4-158` crossovers. Flangeless, rear-clamped CELL throats eliminate front mounting-flange diffraction.
2. **Acoustic Loading:** Increase acoustic radiation resistance at the lower operating edge of the `C51-6-286` (critical given $F_s = 581\text{ Hz}$ and $X_{max} = \pm 0.8\text{ mm}$) and `C25-4-158`, reducing diaphragm excursion, lowering distortion, and increasing compression-free headroom.

---

## 2. Manufacturer Baseline (PMC8-2 Stock)

Published stock PMC8-2 specifications (reference baseline only; distortion, compression, and polar response require matched measurements):

| Quantity | Stock PMC8-2 Rating | Notes |
|---|---|---|
| Band edges (-3 dB) | 25 Hz – 25 kHz | On-axis at 1 m, full space |
| Max continuous SPL | 113 dB @ 1 m | Half-space value (PMC applies a 3 dB adjustment from full space) |
| Amplification | 4 × 400 W Class-D (1,600 W total) | Active 3-way with SoundAlign™ DSP |

---

## 3. Proposed Acceptance Thresholds (A01–A09)

All thresholds are engineering proposals for the first prototype; evidence is pending per [verification-plan.md](verification-plan.md).

| ID | Quantity | Proposed Criterion |
|---|---|---|
| **A01** | Band edges | Lower edge ≤ 25 Hz, upper edge ≥ 25 kHz (-3 dB @ 1 m, full space). |
| **A02** | On-axis response | Within ±1 dB from 100 Hz to 16 kHz. |
| **A03** | Pair matching | Absolute left/right difference ≤ 0.5 dB from 100 Hz to 16 kHz. |
| **A04** | Coverage & directivity | **Full CTA-2034-B directivity report required** (Spinorama, early reflections, sound power, ERDI, SPDI), while preserving the coverage limit: across ±60° horizontal and ±20° vertical, adjacent third-octave change in normalized off-axis level ≤ 3 dB from 500 Hz to 10 kHz. Report -6 dB beamwidth separately. |
| **A05** | THD at 96 dB SPL | < 1% from 40 Hz to < 100 Hz, and < 0.3% from 100 Hz to 10 kHz. |
| **A06** | Compression | Absolute change < 1 dB after gain normalization at 102 dB vs. 86 dB SPL (100 Hz to 10 kHz). |
| **A07** | Headroom | Target ≥ 113 dB continuous SPL @ 1 m (half-space, matched PMC protocol); retain separate third-octave max clean SPL curves. |
| **A08** | Tracking latency | < 1 ms digital input to DAC output at 96 kHz (excluding network buffering). |
| **A09** | Self-noise | < 10 dBA at 1 m, active with terminated analogue input at reference gain. |

*Note: Prioritize driver excursion/thermal protection limits and clean output over EQ-assisted LF extension. See [perceptual-transparency.md](perceptual-transparency.md) for the Temporal, Spatial, Integration, and Perceptual benchmark groups, and [verification-plan.md](verification-plan.md) for exploratory nonlinear, dynamic, and burst-decay diagnostics.*
