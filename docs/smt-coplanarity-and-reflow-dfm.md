# SMT Coplanarity, Stencil Aperture & Reflow DFM Guidelines

Board-level EMI shield defects in surface-mount lines rarely trace back to RF physics.

Nearly all production rejections stem from poor perimeter foot coplanarity, excessive stencil volume, solder wicking, or asymmetric thermal mass.

---

## 1. Foot Coplanarity Targets & Measurement

- **Standard SMT Coplanarity:** Maintain perimeter foot flatness `≤ 0.05 mm` across footprint spans up to `40 mm × 40 mm`.
- **High-Reliability / Automotive Target:** Tighten coplanarity to `≤ 0.03 mm` for spans above `40 mm` or fine-pitch adjacent BGAs.
- **Measurement Reference:** Inspect parts unrestrained on a calibrated optical granite reference plane (`2.5D` optical comparator or laser profile scanner).
- **Root Causes of Warpage:** Residual coil camber, uneven blanking burr direction, and springback along un-supported open corners.
- **Tooling Fix:** Add a dedicated progressive-die coining/flattening station (`Coining`) and orient roll grain perpendicular or balanced across long rails.

---

## 2. PCB Land Pattern & Stencil Aperture Design (`IPC-7525`)

| Design Element | Recommended Parameter | Engineering Rationale |
| :--- | :--- | :--- |
| **Wall Thickness Range** | `0.15 mm – 0.25 mm` (`0.20 mm` nominal) | Balances stiffness and stamping weight against pick-and-place stability |
| **PCB Pad Width vs Wall** | Wall `t + 0.30 mm` to `t + 0.50 mm` | Enables visible side-fillet wetting for AOI inspection (`IPC-A-610`) |
| **Solder Mask Dam Spacing** | Divide long rails into `4.0 – 8.0 mm` pads with `0.40 mm` solder mask dams | Stops molten solder from pooling into one corner during reflow |
| **Stencil Thickness** | `0.12 mm – 0.15 mm` standard; `0.15 – 0.18 mm` step-up zone | Compensates for `0.03–0.05 mm` coplanarity gap without shorting adjacent `0402` parts |
| **Aperture Ratio / Reduction** | `90% – 100%` of shield pad width; round inner corners | Limits solder balling and keeps paste clear of shield interior cavities |
| **Keep-Out Clearance** | Minimum `0.50 mm` from outer shield edge to adjacent passives | Prevents solder bridging and tombstone pull during reflow |

---

## 3. Architecture Trade-Off: 1-Piece vs 2-Piece vs SMT Clips

| Criteria | 1-Piece Drawn / Folded Can | 2-Piece Frame + Snap Cover | SMT Shield Clips + Lid |
| :--- | :--- | :--- | :--- |
| **RF Isolation Ceiling** | Highest (zero seam gaps above `10 GHz`) | High (`55–75 dB` if dimples spaced `≤ 4 mm`) | Moderate (`40–60 dB`; limited by clip pitch) |
| **Post-Reflow Rework** | Destructive hot-air desoldering required | Non-destructive cover pry and snap re-fit | Tool-less lid lift; lowest rework risk |
| **Total Stack Height** | Lowest (`≥ 1.2 mm` O.A.H. achievable) | Adds `~0.15–0.25 mm` lid overlap thickness | Higher Z-height (`+0.30 mm` clip profile) |
| **Die Tooling NRE** | Single progressive die set | Dual progressive dies (frame + cover) | Zero custom frame die; lid die or laser only |
| **SMT Coplanarity Risk** | Low–Moderate (stiff top deck resists twist) | Requires cross-bars inside large open frames | Highest immunity to large PCB bow/twist |

---

## 4. Anti-Tombstoning & Anti-Warpage DFM Checklist

1. **Avoid Unbroken Frame Loops Over Thin Substrates:** Add temporary tie-bars on open `2-piece` frames wider than `35 mm` or use internal partition ribs.
2. **Place Corner Relief Notches:** Design `R ≥ 0.30 mm` corner relief cutouts where folded walls meet to eliminate flange buckling.
3. **Control Burrs Away From Pads:** Orient stamping punch direction so natural blanking burr faces upward (`away` from PCB pads).
4. **Equalize Thermal Relief Spokes:** Connect ground ring pads to internal copper planes with symmetrical thermal reliefs (`2–4 spokes`) to avoid one-side early wetting.
5. **Respect Minimum Vent-Free Pickup Zone:** Keep top roof perforations at least `2.5 mm` away from the central vacuum nozzle area so suction never drops during placement.
6. **Verify Reflow Ramp Rate (`260°C` Peak):** Hold soak phase (`150°C–200°C`, `60–90 s`) long enough for heavy `0.25 mm` shield walls to reach thermal equilibrium with PCB pads.
