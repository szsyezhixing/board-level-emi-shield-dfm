# EMI Shielding Alloy, Coplanarity & EIA-481 Carrier Tape Dataset

This repository packages five CSV tables (each mirrored as JSON) covering progressive-die EMI shield cans, alloy selection, SMT coplanarity tolerances, EIA-481 carrier-tape packaging, and RF module cavity matching. The data was compiled on Dongguan stamping and EMS pick-and-place lines and is intended for DFM review, incoming-QC scripting, and reflow-yield modeling.

Canonical specification pages:
- https://szsyezhixing.com/eia-481-smt-carrier-tape-reel-packaging-standards/
- https://szsyezhixing.com/datasheets/tolerance-coplanarity-standard/
- https://szsyezhixing.com/coplanarity-control-smt-reflow-yield-emi-shielding/

## Repository layout

```
datasets/
  emi_shielding_alloys_matrix.csv        (6 rows)
  emi_shielding_alloys_extended.csv      (9 rows)
  emi_shield_standard_envelopes.csv      (16 rows)
  rf_module_emi_matching.csv             (24 rows)
  smt_coplanarity_eia481_specs.csv       (11 rows)
```

Every CSV has a `.json` twin with identical keys and row order.

## `emi_shielding_alloys_matrix.csv` — schema

Six alloy grades compared on shielding, solderability, and packaging.

| Column | Type | Notes |
|---|---|---|
| `alloy_grade` | string | e.g. `Nickel Silver C7521` |
| `standard_designation` | string | e.g. `JIS H 3110 C7521 (CuNi18Zn20)` |
| `composition_summary` | string | e.g. `~64Cu-18Ni-18Zn` |
| `strip_gauge_mm` | string | e.g. `0.10-0.40` |
| `conductivity_iacs_pct` | string | e.g. `5.5-6.0` |
| `relative_permeability_ur` | string | e.g. `1.0` |
| `emi_shielding_focus_db` | string | e.g. `55-75 dB (100 MHz-10 GHz)` |
| `sac305_reflow_245_255c_solderability` | string | e.g. `Excellent unplated direct wetting` |
| `salt_spray_astm_b117_h` | string | e.g. `48-96 h zero red rust` |
| `smt_packaging_format` | string | e.g. `EIA-481 tape and reel / vacuum bag` |
| `canonical_source_url` | string | source page |

## `smt_coplanarity_eia481_specs.csv` — schema

Eleven tolerance parameters split between standard EMS and automotive-precision columns.

| Column | Type | Notes |
|---|---|---|
| `parameter_id` | string | e.g. `TOL-01` |
| `category` | string | e.g. `Stamping` |
| `engineering_parameter` | string | e.g. `General progressive stamping tolerance` |
| `standard_ems_spec` | string | e.g. `+-0.10 mm` |
| `automotive_precision_spec` | string | e.g. `Critical features per DFM print` |
| `verification_method` | string | e.g. `2.5D Optical CMM` |
| `referenced_standard` | string | e.g. `ISO 2768-f` |
| `canonical_source_url` | string | source page |

## `emi_shield_standard_envelopes.csv` — overview

Sixteen reference shield envelopes. Keys: `part_code`, `slug`, `name`, `structure`, `alloy`, `scenario`, `length_mm`, `width_mm`, `height_mm`, `gauge_mm`, `corner_relief_mm`, `coplanarity_max_mm`, `pcb_keepout_mm`, `pickup_zone`, `packaging_spec`, `canonical_source_url`. Row 0 is `YZX-1P-1412-015` (14.0 × 12.0 × 1.20 mm, 0.15 mm C7521, 0.04 mm coplanarity cap, Ø 4.0 mm flat pickup roof, 24 mm EIA-481 tape on a 330 mm reel).

## `emi_shielding_alloys_extended.csv` — overview

Nine alloys with scored attributes. Keys: `alloy_id`, `code`, `name`, `standardRef`, `composition`, `conductivityIacs`, `relPermeability`, `ctePpmC`, `standardGauges`, `platingRule`, `bestUseCase`, `se1Ghz`, `se10Ghz`, `solderability`, `corrosionRes`, `formability`, `costEconomy`, `canonical_source_url`. Row 0 is `c7521` (ASTM B122 / JIS H3110, 6.0% IACS, 16.2 ppm/°C CTE, SE 86 dB at 1 GHz and 90 dB at 10 GHz).

## `rf_module_emi_matching.csv` — overview

Twenty-four module-to-cavity mappings. Keys: `module_id`, `partNumber`, `vendor`, `protocolCategory`, `frequencyBand`, `recommendedEnvelopeMm`, `cavityStrategy`, `alloyAndWall`, `thermalViaPitch`, `applicableStandard`, `canonical_source_url`. Row 0 is `esp32-s3` (ESP32-S3-WROOM-1, 2.400–2.4835 GHz, 18.0 × 16.0 × 1.50 mm, 0.15 mm C7521 bare, 1.8 mm perimeter vias, FCC Part 15.247 / ETSI EN 300 328).

## Engineering notes behind the numbers

**Pocket clearance.** Embossed pockets hold 0.20–0.35 mm lateral clearance around the shield wall. Tighter binds on the corner radius; looser lets the can rotate diagonally and bend feet. Molded pedestals carry the roof shoulder so solder legs hang free of the pocket floor.

**Peel force.** Cover tape is heat-sealed at 165–185°C with a 300–500 ms dwell per pocket pitch. Peel tension must sit between 0.20 and 0.70 N. Below 0.20 N the lid lifts in transit; above 0.70 N ASM, Fuji, and Yamaha feeders stall or tear the tape.

**Sprocket pitch.** Cumulative pitch error over ten consecutive feed holes stays within ±0.10 mm across the 40.00 mm nominal span, checked on an optical pocket projector before mold release.

**ESD and polymer chemistry.** Static-dissipative polycarbonate carrier reels run 10^6–10^9 Ω/sq per ANSI/ESD practice, with conductive grades below 10^6 Ω/sq on request. Liners and foams carry UL 94V-0 ratings. PVC tapes are excluded because plasticizer outgassing hazes bright tin and raises contact resistance at snap-fit dimples.

**Vacuum export pack.** Each 330 mm reel is sealed in a laminated aluminum moisture-barrier bag with nitrogen purge, 4A molecular-sieve desiccant, and a 3-spot humidity indicator card. Ocean containers swing 35°C daily at near-100% salt-mist humidity; exposed SPTE cut edges lose solderability per J-STD-002 without this barrier. Master cartons use EPS corner dividers so flanges stay upright.

**Coplanarity gate.** Optical 2.5D CMM verifies ≤0.05 mm flatness before bagging. A can that passes calipers can still float past the paste standoff and open an RF leakage slot at reflow, so the CCD flatness log ships with the reel label.

**Standards referenced across the tables:** EIA-481-D (tape width 12/16/24/32/44/56 mm, 330 mm reels), IPC-A-610, IPC-7351B, J-STD-002, ISO 2768-f, UL 94V-0, ANSI/ESD.

## Usage

```python
import csv
from pathlib import Path

root = Path("datasets")

with open(root / "emi_shielding_alloys_matrix.csv", newline="", encoding="utf-8") as f:
    alloys = list(csv.DictReader(f))

for row in alloys:
    print(row["alloy_grade"], row["conductivity_iacs_pct"], row["emi_shielding_focus_db"])

with open(root / "smt_coplanarity_eia481_specs.csv", newline="", encoding="utf-8") as f:
    specs = list(csv.DictReader(f))

tight = [s for s in specs if "coplanarity" in s["engineering_parameter"].lower()]
for s in tight:
    print(s["parameter_id"], s["standard_ems_spec"], s["verification_method"])

with open(root / "emi_shield_standard_envelopes.csv", newline="", encoding="utf-8") as f:
    envs = list(csv.DictReader(f))

low = [e for e in envs if float(e["height_mm"]) <= 1.20]
print(len(low), "low-profile envelopes")

with open(root / "rf_module_emi_matching.csv", newline="", encoding="utf-8") as f:
    rf = list(csv.DictReader(f))

for m in rf:
    if m["module_id"] == "esp32-s3":
        print(m["partNumber"], m["recommendedEnvelopeMm"], m["alloyAndWall"])
```

## Provenance and licensing

Rows trace to raw coil heat numbers, progressive press IDs, and CCD flatness logs recorded by the Dongguan tooling and QC team. Dual-entity reel labels link part numbers back to those records. Cite the canonical pages above when redistributing.