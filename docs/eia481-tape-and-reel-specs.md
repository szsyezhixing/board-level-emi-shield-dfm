# EIA-481-D Carrier Tape & Reel Packaging Specifications

Automated SMT placement lines require rigid pocket geometry, verified surface ESD behavior, and tightly bounded cover-tape peel force to avoid feeder jams.

This specification summarizes `EIA-481-D` packaging requirements for stamped EMI shield cans and frames.

---

## 1. Carrier Polymer & ESD Specification

- **Conductive Polystyrene (`PS`):** Carbon-loaded black polymer with surface resistivity `< 10^6 Ω/sq` (typically `10^4–10^6 Ω/sq`) for standard pick-and-place feeding.
- **Static-Dissipative Polycarbonate / PS:** Surface resistivity `10^6–10^9 Ω/sq` used where translucent inspection or non-carbon cleanroom surfaces are required.
- **Dielectric / Liner Flammability:** Specify `UL 94V-0` rated ancillary carrier liners or internal insulation films when required by automotive or server safety specs.
- **Moisture & Storage Shelf Life:** Heat-sealed PSA or heat-activated cover tapes maintain stable peel force for `12 months` at `15°C–30°C` and `< 70% RH`.

---

## 2. Cover-Tape Peel Strength Control

| Parameter | EIA-481-D Full Spec Band | Recommended SMT Control Window | Test Conditions |
| :--- | :--- | :--- | :--- |
| **Peel Force (`F_peel`)** | `0.10 N – 1.00 N` (`10–100 gf`) | `0.20 N – 0.70 N` (`20–70 gf`) | `300 ±10 mm/min`, `165°–180°` angle |
| **Trace Oscillation (Chatter)** | No lid tear or pocket skip | `< 15%` peak-to-valley delta | Steady-state peel across `250 mm` length |
| **Track Alignment** | No seal overlap into pocket edge | `≥ 0.30 mm` clear of pocket lip | Dual seal tracks (`0.5–1.0 mm` width) |

Forces below `0.15 N` risk accidental cover lifting in transit, while peaks above `0.85 N` can trigger feeder snap vibration that bounces lightweight shields out of pockets.

---

## 3. Tape Widths, Pitch Rules & Pocket Clearances

| Carrier Width `W` (mm) | Sprocket Hole Layout | Allowable Cavity Pitch `P1` (`4 mm` Steps) | Typical Shield Width Range |
| :--- | :--- | :--- | :--- |
| **16 mm** | Single row (`P0 = 4.00 mm`) | `8 / 12 / 16 mm` | `5 mm – 10 mm` |
| **24 mm** | Single row (`P0 = 4.00 mm`) | `12 / 16 / 20 / 24 mm` | `10 mm – 16 mm` |
| **32 mm** | Single row (double perforated option) | `16 / 20 / 24 / 28 / 32 mm` | `16 mm – 23 mm` |
| **44 mm** | Double row (`4.00 mm` both sides) | `24 / 28 / 32 / 36 / 44 mm` | `23 mm – 34 mm` |
| **56 mm** | Double row (`4.00 mm` both sides) | `32 / 36 / 40 / 44 / 48 / 56 mm` | `34 mm – 44 mm` |
| **72 mm** | Double row (`4.00 mm` both sides) | `44 / 48 / 56 / 64 / 72 mm` | `44 mm – 58 mm` |

- **Pocket Wall Clearance (`A0 / B0`):** Allow `+0.20 mm` to `+0.35 mm` radial gap around shield outer perimeter to prevent binding without allowing `> 2°` rotation.
- **Pocket Depth (`K0`):** Match part overall height `+0.15 mm` to `+0.30 mm`; add bottom corner standoffs so solder feet never scrape pocket floors.
- **Max Cavity Draft Angle:** Keep pocket sidewall draft `≤ 5°` so shields remain centered under feeder advance acceleration.

---

## 4. Pick-and-Place Nozzle Pickup Zone & Reel Standards

- **Minimum Flat Pickup Zone:** Provide an unbroken flat center target `≥ Ø 3.5 mm` for parts under `15 mm`, and `≥ Ø 5.0–7.0 mm` for large multi-cavity cans.
- **Perforation & Marking Exclusion:** Keep thermal vents, laser fiducial marks, and raised embossments completely outside the nozzle land radius.
- **Standard Reel Diameters:** `330 mm` (`13"`) standard reel with `100 mm` hub (`380 mm` / `15"` optional for deep pockets `K0 > 6 mm`).
- **Leader & Trailer Empty Pockets:** Maintain `≥ 400 mm` sealed empty cover-tape leader and `≥ 160 mm` empty trailer pockets per `EIA-481-D`.
