# Perceptual Transparency & Spatial Performance

A04 asks whether the spectrum changes smoothly within the listening area. A speaker can satisfy that limit while radiating a narrow band of excess energy toward the ceiling. Use the full angular data to locate such features, the individual driver responses (`S220-6-222`, `C51-6-286`, `C25-4-158`) to investigate their cause, and controlled stereo trials to assess what listeners hear.

All four groups are required for the final comparison. Only the [A04 coverage limit](performance-goals.md) has a numerical acceptance threshold here. Record the coverage score even if the spatial report is incomplete, but leave A04 pending before testing or inconclusive if required evidence is missing after testing. Keep the other groups descriptive until limits are approved.

---

## 1. Spatial · A04 and Full Spinorama

Use the complete directivity measurement and reporting procedure in [ANSI/CTA-2034-B](https://www.cta.tech/standards/ansicta-2034-b/). Record the edition, applicable clauses, axis, rotation origin, angle signs, distance, drive, bandwidth, angular weights, and processing settings. Document deviations. This scope covers spatial response only.

1. Measure full 360° horizontal and vertical circles in 5° steps including the rear hemisphere. Retain both sides without assuming symmetry. Extract the 10° grid for the standard curves (36 directions per circle, 70 distinct directions after accounting for shared front and rear axes). Check agreement at shared axes. Preserve denser spherical scans separately.
2. Plot absolute SPL in dB re 20 µPa and on-axis-relative level in dB against frequency in Hz and angle in degrees for both planes. Include polar slices through each crossover, −6 dB beamwidth versus frequency, null angles, and depths. Show 3D radiation where spherical data support it.
3. Score coverage separately. At every 5° within ±60° horizontal and ±20° vertical, subtract the on-axis level at each frequency and compare adjacent third-octave bands from 500 Hz to 10 kHz. Report the largest absolute change, angle, and band pair against the unchanged ≤ 3 dB limit.
4. Produce the following curves from calibrated absolute responses using the standard's direction sets, averaging, and weighting. Retain the underlying tables and curves for each unit and repeat. Never average normalized maps to estimate radiated power.

| Output | What to Report |
|---|---|
| **Direct sound** | On-axis response and listening window (axis, horizontal ±10°, ±20°, ±30°, and vertical ±10°). |
| **Early reflections** | Floor, ceiling, front wall, side wall, and rear wall contributions and the combined early reflections curve. |
| **Sound power** | Standard weighted sound power estimate. Compare with independently integrated full-sphere data when available and label the two methods separately. |
| **Directivity indices** | Listening window minus early reflections (ERDI) and listening window minus sound power (SPDI), in dB versus frequency. |
| **Predicted in-room response** | Publish the predicted curve and its component weights. Keep actual desk and room measurements separate. |

Inspect changes in both indices at each crossover and trace peaks in the reflections back to the relevant angles. A smooth listening window can hide an isolated off-axis null.

---

## 2. Temporal · Arrival and Decay

Capture the broadband acoustic impulse with a synchronized electrical reference. Keep the original time origin and state any common propagation or capture delay removed in ms. Plot impulse and integrated step responses with polarity, time scale, filtering, and baseline correction identified. Show pre-arrival energy, overshoot, and settling within the valid recording window.

Plot cumulative spectral decay (CSD) in dB versus Hz and ms. Record window length, slice interval, normalization, and noise floor. Check persistent ridges with a second window and repositioned microphone. Derive group delay in seconds as $-\frac{d\phi}{d\omega}$ from unwrapped phase in radians and angular frequency in rad/s. Mask low-confidence phase near nulls and report the affected bands. Keep acoustic delay separate from A08 electronic latency.

---

## 3. Integration · Crossover and Acoustic Centres

At each crossover (`S220-6-222` ↔ `C51-6-286` and `C51-6-286` ↔ `C25-4-158`), measure each filtered way alone and all ways together with identical gain, DSP, microphone position, and timing. Preserve passive loading. Overlay magnitude, relative phase, and the complex pressure sum against the measured total. Report residuals and repeat with one adjacent way polarity-inverted as a diagnostic. Independent peak alignment would erase relative delay.

Track main-lobe angle, secondary lobes, and nulls across the overlap in both planes. Fit relative acoustic-centre offsets in mm from phase across multiple angles using known geometry, sound speed, and electrical filter delays. Report fit band, uncertainty, and residuals on withheld angles. Where filter delay and centre offset cannot be distinguished, report only effective relative delay in ms.

---

## 4. Perceptual · Controlled Stereo Comparison

Compare the final pair with a physical **stock PMC8-2** pair in the same room. Mark symmetric speaker positions, toe-in, ear height, and the **1.5 m** seat. Repeat at **1 m** and **2 m** as separate conditions. Match playback levels at the seat with a common calibration signal and record residual differences in dB. Verify channel balance and polarity. Freeze presets and room treatment.

Conceal identities from listener and operator, randomize and counterbalance order, swap physical positions between blocks, and include hidden repeats. Predefine listeners, excerpts, trial counts, rating anchors, and analysis before revealing identities. Use identical synchronized excerpts and collect independent ratings before discussion.

| Attribute | Listening Task |
|---|---|
| **Separation** | Track individual overlapping voices or instruments and rate how easily each can be followed. |
| **Imaging** | Locate a phantom centre and known pans. Record perceived direction, focus, and stability with a prescribed head movement. |
| **Depth** | Rank near and distant sources in a layered scene and rate front-to-back spacing. |
| **Spaciousness** | Rate apparent stage width and listener envelopment separately on ambient passages. |

Save anonymous trial data, stimulus IDs, order, and matching logs. Report paired differences by listener and excerpt, uncertainty intervals, and hidden-repeat consistency. Record preference separately. Limit conclusions to tested conditions and identify any incomplete controls.

---

## 5. Evidence and Review

Freeze simulation predictions before prototype correlation. Repeat the [verification protocol](verification-plan.md) for both final units and publish the stereo comparison. Attach the run manifest, calibration, raw synchronized waveforms, complex responses, uncertainty, and valid ranges. Store large data outside Git with checksums. Reject nonfinite inputs, inconsistent units, incomplete required grids, and unconverged simulations. Mark unsupported bands unknown. Predictions and listening scores cannot establish hardware compliance.
