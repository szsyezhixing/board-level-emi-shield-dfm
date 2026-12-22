# EMI Shield Alloy Comparison: C7521, C77000, SPTE, SUS304/301 & Spring Alloys

Selecting a board-level EMI/RFI shield alloy balances shielding effectiveness across target frequency bands against reflow solderability, stamping ductility, and corrosion durability.

This guide compares the six common sheet and strip alloys used in progressive-die board-level shielding.

---

## 1. Alloy Engineering Parameter Matrix

| Alloy & Temper | Standard & Nominal Chemistry | Conductivity (% IACS) | Rel. Permeability (`μr`) | Tensile Strength (MPa) | Direct Reflow Solderability | Corrosion Behavior (`ISO 9227 / ASTM B117`) | Target Frequency Band | Primary Shield Form |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **C7521 (1/2H)** | `JIS H 3110` (64Cu-18Ni-18Zn) | 6.0% – 7.5% | ~1.0 (Non-magnetic) | 410 – 510 | Excellent bare (no plating needed) | Homogeneous alloy; cut edges resist red rust ≥ 72 h bare | 50 MHz – 77 GHz | 1-piece cans, 2-piece frames & lids |
| **C77000 / C7701 (H)** | `ASTM B122` / `JIS H 3110` (55Cu-18Ni-27Zn) | 5.5% – 6.5% | ~1.0 (Non-magnetic) | 540 – 680 | Good bare; clean flux preferred | Cut edges resist red rust ≥ 72 h bare; slight tarnish | 50 MHz – 77 GHz | Stiff snap-on covers & frame springs |
| **SPTE Tinplate (T2.5/T3)** | `EN 10202` (Low-C Steel + 2.8/5.6 g/m² Sn) | 12% – 15% (core + Sn) | ~200 – 500 | 320 – 440 | Excellent on Sn face; edges unplated | Cut edges oxidize `< 24 h` bare unless edge-sealed | 10 kHz – 1 GHz | Low-cost 1-piece shields & H-field cans |
| **SUS304 (Annealed/1/4H)** | `JIS G 4305` / `EN 1.4301` (18Cr-8Ni) | 2.3% – 2.5% | ~1.02 (cold work shifts) | 520 – 750 | Un-solderable bare; requires Ni+Sn plate | Full Ni/Sn or passivated stainless ≥ 96 h no red rust | 100 MHz – 40 GHz | Deep-drawn automotive cans & stiff frames |
| **SUS301 (3/4H – Full H)** | `JIS G 4313` / `EN 1.4310` (17Cr-7Ni) | 2.2% – 2.4% | ~1.02 – 1.2 (work hardened) | 930 – 1,350 | Requires selective Ni+Sn at solder feet | Passivated ≥ 96 h; plated areas dependent on Sn thickness | 100 MHz – 77 GHz | SMT ground clips & high-retention covers |
| **C17200 / C5191** | `ASTM B194` (BeCu) / `JIS H 3110` (Phos Bronze) | 18% – 25% (BeCu) / 14% (CuSn6) | ~1.0 (Non-magnetic) | 600 – 1,300 | Ni+Au or Ni+Matte Sn plated | With Ni/Sn or Ni/Au plating ≥ 72–96 h | 50 MHz – 77 GHz | Ultra-high-cycle contact springs & clips |

---

## 2. Physics-Driven Selection Rules

### 2.1 Low-Frequency H-Field vs High-Frequency E-Field

- Below `50 MHz`, magnetic H-field coupling dominates near switching regulators, inductors, and power MOSFETs.
- Low-carbon **SPTE Tinplate** provides `μr ≈ 200–500`, shrinking skin depth `δ` and increasing absorption loss at kilohertz harmonics.
- Above `100 MHz`, eddy-current reflection dominates, making **C7521** and plated **SUS304** highly effective with zero magnetic saturation concerns.

### 2.2 Metallurgical Separation: C7521 vs C77000 / C7701

- Never treat `C7521` and `C77000 / C7701` as interchangeable drop-in metals on tight bend radii.
- **C7521** (`64Cu-18Ni-18Zn`) tolerates sharper `90°` draws and complex multi-cavity embossments without outer-bend micro-cracking.
- **C77000 / C7701** (`55Cu-18Ni-27Zn`) has higher zinc content, boosting yield strength for spring-fit lids but requiring larger bend radii.

### 2.3 Cut-Edge Corrosion Under ISO 9227 / ASTM B117

- Tinplate (**SPTE**) relies on sacrificial tin only on rolled top and bottom surfaces.
- Stamping shears expose raw low-carbon steel along the perimeter blank edge and vent holes.
- Unprotected SPTE cut edges typically exhibit red iron oxide within `8–24 h` under `5% NaCl` neutral salt spray (`ISO 9227`).
- Specify **C7521** or full **Ni/Sn-plated SUS304** whenever coastal humidity, industrial condensation, or automotive corrosion testing applies.

---

## 3. Reflow CTE & Thermal Balance Notes

- Typical linear coefficients of thermal expansion (`CTE`): `SPTE ~11.5 ppm/°C`, `C7521 ~16.2 ppm/°C`, `SUS304 ~17.3 ppm/°C`.
- Standard `FR-4` laminates exhibit `14–17 ppm/°C` X/Y expansion.
- Matching `C7521` to `FR-4` minimizes cyclic shear stress on perimeter solder joints over long shield spans (`> 40 mm`).
- When deploying `SUS304` on spans over `35 mm`, confirm `0.15–0.20 mm` wall thickness stiffness does not warp thin `0.8 mm` PCBs during cool-down.
