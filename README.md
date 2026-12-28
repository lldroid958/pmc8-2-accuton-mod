# PMC8-2 Accuton CELL Mod

Custom modification of the **PMC8-2** studio monitor featuring Accuton ceramic drivers, a custom CNC-machined aluminum dual-waveguide front plate, and a fiberglass-wrapped cabinet.

> **Docs:** See [project-spec.md](docs/project-spec.md), [driver-comparison.md](docs/driver-comparison.md), [performance-goals.md](docs/performance-goals.md), [perceptual-transparency.md](docs/perceptual-transparency.md), [verification-plan.md](docs/verification-plan.md), and [development-pipeline.md](docs/development-pipeline.md).

## Hardware & Driver Specification

- **Base Platform:** PMC8-2 (Active 3-way ATL™ studio monitor, 534 × 551 × 440 mm)
- **HF (1" Tweeter):** `Accuton C25-4-158` — CELL Ceramic Tweeter (4 Ω, flangeless straight machined aluminum cylinder, 57.6 mm OD, 28 mm depth)
- **MF (2" Midrange):** `Accuton C51-6-286` — CELL Ceramic Mid-Tweeter (6 Ω, flangeless straight machined aluminum cylinder, 85.6 mm OD, 87 mm depth)
- **LF (8" Woofer):** `Accuton S220-6-222` — Ceramic-Sandwich Woofer (6 Ω, 220 mm OD, 191 mm cutout, 112.5 mm depth; 2× per PMC8-2 and 2× per matching sub extension for a full-Accuton stack)

## Mechanical & Cabinet Modifications

- **CNC Aluminum Waveguide Plate:** Replaces the original PMC8-2 waveguide assembly with a newly designed aluminum front plate integrating custom waveguides for the `C25-4-158` and `C51-6-286`.
- **Rear-Clamped CELL Mounting:** Accuton's Cell Concept drivers have no front mounting flange. The aluminum plate will feature precision-bored throats that accept the straight cylindrical housings from behind, clamped directly from the rear.
- **Fiberglass Wrap:** The modified cabinet will be wrapped in fiberglass.

## Repository Layout

```text
pmc8-2-accuton-mod/
├── cad/
│   ├── exports/        # Generated STEP/STL/DXF files (gitignored)
│   └── scripts/        # Parametric CAD for aluminum waveguide plate & rear clamps
├── docs/
│   ├── assets/                   # Concept renders and visual references
│   ├── development-pipeline.md   # 7-stage build, simulation & verification workflow
│   ├── driver-comparison.md      # Accuton CELL vs. stock PMC8-2 driver & trade-off analysis
│   ├── perceptual-transparency.md # Temporal, Spatial, Integration & Perceptual benchmarks
│   ├── performance-goals.md      # Separation/spaciousness philosophy & A01-A09 targets
│   ├── project-spec.md           # Detailed driver, mechanical, and cabinet specifications
│   └── verification-plan.md      # Measurement protocols & nonlinear/structural diagnostics
├── sim/                # Acoustic / BEM / FEM waveguide simulations
├── .gitignore
└── README.md
```
