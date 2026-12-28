# Verification & Measurement Plan

> Adapted from [lldroid958/loudspeaker-engineering](https://github.com/lldroid958/loudspeaker-engineering) (`docs/05-verification-plan.md`).

Each unit under test requires a serial number, microphone calibration file, firmware/DSP preset hash, orientation, microphone coordinates, environment log, uncertainty estimate, and raw recording ID. Repeat each test after repositioning and report both results; a pass requires both runs (including uncertainty) to fall within the limit.

---

## 1. Acoustic & Electrical Measurement Protocols (A01–A09)

Calibrate the microphone and input chain before and after each session. Reference a single monitor to **1 m full space** on the design axis unless otherwise specified, using an anechoic chamber or validated near-field/windowed scan (report lowest valid window frequency and retain raw data; use 1/24-octave smoothing for response scoring only).

| ID | Verification Method |
|---|---|
| **A01** | Sweep 15 Hz – 32 kHz at 96 kHz sample rate with a calibrated wideband chain. Set mean 500 Hz – 2 kHz level to 86 dB on a log grid; locate first outward -3 dB crossings. |
| **A02** | Use the A01 trace and reference level. Record largest absolute deviation (dB) and its frequency within 100 Hz – 16 kHz. |
| **A03** | Swap left/right units on the exact same stand at identical gain and input. Compare pointwise without separate renormalization. |
| **A04** | Rotate in **5° steps** across both horizontal and vertical principal planes (full 360° spherical data for **CTA-2034-B** Spinorama, early reflections, sound power, ERDI, SPDI, and PIR). Subtract on-axis response at each frequency; verify consecutive third-octave band levels within ±60° H / ±20° V meet the ≤ 3 dB limit. Plot normalized off-axis curves, -6 dB beamwidth, and nulls. |
| **A05** | Stepped sines at 1/12-octave spacing, setting the fundamental to **96 dB SPL** at each step. Capture at 192 kHz (chain calibrated through 50 kHz). Compute RSS of harmonics 2–5 divided by fundamental; report noise floor and individual harmonics. |
| **A06** | Measure identical sweeps at fixed gains **16 dB apart**, referenced to **86 dB** and **102 dB SPL** at 1 kHz. Subtract 16 dB from the higher trace and compare pointwise; log any limiter action. |
| **A07** | Confirm source spectrum, crest factor, duration, RMS/peak detector, geometry, and half-space conversion before comparing against the 113 dB PMC8-2 continuous target. Log driver/amp temperatures and thermal drift. |
| **A08** | Measure synchronized digital stimulus to DAC impulse delay (calibrated capture delay removed) across 20 cold starts; score the maximum. |
| **A09** | Measure 60 s A-weighted equivalent level ($L_{Aeq}$) at reference gain (+4 dBu for 98 dB SPL @ 1 m, 1 kHz), input terminated, auto-mute disabled. Room/instrument noise floor must be ≥ 10 dB below the 10 dBA limit. |

---

## 2. Exploratory Nonlinear, Dynamic & Decay Diagnostics

These diagnostic tests evaluate headroom, intermodulation, thermal/limiter compression, and time-domain decay across drive levels. Keep exploratory metrics separate from **A05**, **A06**, **A07**, and **A09** pass/fail scoring.

| Test | Protocol |
|---|---|
| **Harmonic distortion** | Plot H2–H5 and THD versus frequency at several drive levels, including the A05 (96 dB SPL) condition. Identify which harmonic orders rise first as drive increases. Keep exploratory levels separate from A05 scoring. |
| **Multitone distortion** | Drive simultaneous tones on exact FFT bins with reserved empty bins. Plot residual pressure in those empty bins by band in dB SPL and relative to driven tones in the same band (dB). Measure chain distortion, noise, and leakage first; products landing on driven bins remain unresolved. |
| **Dynamic range** | Overlay gain-normalized short sweeps at increasing input levels to show where output stops tracking drive. Plot maximum clean SPL by third octave and the limiting cause. For usable dynamic range, subtract the same-band noise floor at fixed gain using matched weighting and detector. Keep A07 broadband peaks and A09 A-weighted noise separate. |
| **Multitone compression** | Repeat the same multitone waveform at stepped gains. For each driven tone, plot output change minus input change (dB) relative to the low-level run (negative values indicate compression). Compare cold, warmed, and recovered states, and log limiter activity. Retain A06 as the separate sweep test. |
| **Burst decay** | Simulate and record tapered tone bursts across the passband, zooming in on enclosure resonances and crossovers. Plot residual level relative to steady output against time from burst end in both ms and cycles. Align for propagation and system delay; mark the noise floor and reflection-free window. |

---

## 3. Waveguide, ATL & Fiberglass Enclosure Diagnostics

- **ATL™ & Woofer Correlation:** Capture terminal impedance and phase-referenced near-field sweeps at each `S220-6-222` cone and the ATL™ mouth (individually and combined) to verify resonance frequencies, mouth output, and cancellation dips before applying DSP EQ.
- **Waveguide Loading Verification:** Compare free-baffle / near-field impedance and excursion/THD of `C51-6-286` and `C25-4-158` against the CNC aluminum waveguide-loaded response to quantify low-end acoustic loading gain and verify absence of throat/cavity resonances.
- **Fiberglass Cabinet Structural Check:** Record panel acceleration / exterior radiation and burst decay before and after fiberglass wrapping to verify enclosure damping and absence of cabinet-panel coloration or port leaks.
- **Stock Benchmark Comparison:** Compare the completed mod against a physical stock PMC8-2 using identical placement, calibrated levels, and randomized level-matched listening tests (evaluating vocal imaging, separation, accurate spaciousness, bass decay, and mix translation).
