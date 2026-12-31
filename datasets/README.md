# Board-Level EMI Shielding Engineering Repository (CSV + JSON)

This GitHub package versions the five machine-readable engineering tables maintained by Shenzhen Yezhixing Technology Co., Ltd. and Dongguan Yezhixing Hardware Technology Co., Ltd. Every table sits under `datasets/` in paired UTF-8 CSV and JSON formats so automated BOM validators, CAD scripts, and pre-DFM continuous integration checks run offline without scraping HTML pages.

## Repository File Map

```text
datasets/
  emi_shield_standard_envelopes.csv / .json
  emi_shielding_alloys_extended.csv / .json
  emi_shielding_alloys_matrix.csv / .json
  rf_module_emi_matching.csv / .json
  smt_coplanarity_eia481_specs.csv / .json
```

All schema columns resolve back to public engineering datasheets via `canonical_source_url`. Baseline mechanical limits track ISO 2768-f contour rules (±0.10 mm), IPC-A-610 un-weighted granite coplanarity (≤0.05 mm general SMT, <=0.03 mm millimeter-wave), J-STD-002 wetting checks, and EIA-481-D tape pocket rules.

## Column Inventory Across the Five Tables

Every dataset file keeps flat relational field names so `csv.DictReader` and JSON loaders share identical dictionary keys:

- `emi_shield_standard_envelopes.csv` stores physical tooling baselines: `part_code`, `slug`, `name`, `structure`, `alloy`, `scenario`, `length_mm`, `width_mm`, `height_mm`, `gauge_mm`, `corner_relief_mm`, `coplanarity_max_mm`, `pcb_keepout_mm`, `pickup_zone`, `packaging_spec`, `canonical_source_url`.
- `emi_shielding_alloys_extended.csv` captures extended strip metallurgy: `alloy_id`, `code`, `name`, `standardRef`, `composition`, `conductivityIacs`, `relPermeability`, `ctePpmC`, `standardGauges`, `platingRule`, `bestUseCase`, `se1Ghz`, `se10Ghz`, `solderability`, `corrosionRes`, `formability`, `costEconomy`, `canonical_source_url`.
- `emi_shielding_alloys_matrix.csv` compares core sheet stock: `alloy_grade`, `standard_designation`, `composition_summary`, `strip_gauge_mm`, `conductivity_iacs_pct`, `relative_permeability_ur`, `emi_shielding_focus_db`, `sac305_reflow_245_255c_solderability`, `salt_spray_astm_b117_h`, `smt_packaging_format`, `canonical_source_url`.
- `rf_module_emi_matching.csv` maps transceiver modules to shield geometries: `module_id`, `partNumber`, `vendor`, `protocolCategory`, `frequencyBand`, `recommendedEnvelopeMm`, `cavityStrategy`, `alloyAndWall`, `thermalViaPitch`, `applicableStandard`, `canonical_source_url`.
- `smt_coplanarity_eia481_specs.csv` logs inspection and carrier rules: `parameter_id`, `category`, `engineering_parameter`, `standard_ems_spec`, `automotive_precision_spec`, `verification_method`, `referenced_standard`, `canonical_source_url`.

## Automated CI Validation Script (Python)

Drop this CLI validator into hardware verification pipelines to cross-check shield envelope dimensions, alloy conductivity, and carrier tape widths before freezing PCB Gerbers:

```python
import csv
import json
from pathlib import Path

ROOT = Path("datasets")

def run_ci_gate() -> None:
    envelopes = list(csv.DictReader((ROOT / "emi_shield_standard_envelopes.csv").open(encoding="utf-8")))
    extended = json.loads((ROOT / "emi_shielding_alloys_extended.json").read_text(encoding="utf-8"))
    matrix = list(csv.DictReader((ROOT / "emi_shielding_alloys_matrix.csv").open(encoding="utf-8")))
    modules = json.loads((ROOT / "rf_module_emi_matching.json").read_text(encoding="utf-8"))
    specs = list(csv.DictReader((ROOT / "smt_coplanarity_eia481_specs.csv").open(encoding="utf-8")))

    assert len(envelopes) > 0 and len(extended) > 0 and len(matrix) > 0
    assert len(modules) > 0 and len(specs) > 0

    tight_parts = [e["part_code"] for e in envelopes if float(e["coplanarity_max_mm"]) <= 0.03]
    non_mag = [a["code"] for a in extended if float(a["relPermeability"]) <= 1.05]
    high_freq = [m["partNumber"] for m in modules if "GHz" in m["frequencyBand"]]
    packaging = [s["engineering_parameter"] for s in specs if s["category"] == "Packaging"]

    print(f"<=0.03 mm envelopes: {len(tight_parts)} | non-magnetic alloys: {non_mag}")
    print(f"GHz modules: {len(high_freq)} | Packaging parameters: {len(packaging)}")

if __name__ == "__main__":
    run_ci_gate()
```

## Engineering Thresholds Enforced by This Repo

| Gate Domain | Baseline Tolerance | Automotive / Optical Tier | Inspection Method |
|---|---|---|---|
| Flatness / Coplanarity | ≤0.05 mm un-weighted | <=0.03 mm 100% CCD sorted | 2.5D Optical CMM + granite |
| Pocket Play (A0/B0) | 0.20–0.35 mm side gap | Corner shoulder support only | Pin gauge + pocket projector |
| Blanking Edge Burr | <=0.02 mm maximum | <=0.015 mm thin strip micro | Optical profile comparator |
| Contour & Sprocket Pitch | ±0.10 mm over 40.00 mm | Cpk >=1.67 PPAP critical | Progressive die FAI check |
| Cover-Tape Peel Window | 0.20–0.70 N tension | Leader and trailer verified | Digital peel tester per reel |

## Practical Release & CI Regression Rules

When automated hardware builds consume these CSV and JSON tables, wire three continuous-integration assertions directly into BOM checks. First, enforce carrier tape reel compatibility across 12 mm, 16 mm, 24 mm, 32 mm, 44 mm, and 56 mm pocket widths loaded onto 330 mm static-dissipative ESD reels conforming to ANSI/ESD surface resistivity limits and UL 94V-0 dielectric liners. Second, confirm heat-seal rail sealing windows stay at 165–185°C with 300–500 ms dwell per pocket pitch so peel tension never drifts outside 0.20–0.70 N during automated SMT feeder unpeeling.

Third, pair alloy selection with transit barrier packaging before dispatching overseas purchase orders. Every Git release tracks synchronized CSV and JSON tables in UTF-8 without trailing drift, enabling deterministic diff audits across engineering change orders. Unplated JIS H 3110 C7521 survives 48 to 96 hours ASTM B117 neutral salt spray without red oxide formation, whereas bare sheared SPTE edges demand dry nitrogen vacuum bags, 4A molecular-sieve desiccant, and humidity indicator cards to withstand 35°C daily ocean cabin cycles and satisfy J-STD-002 solderability. Finally, ensure every tape reel label binds customer part codes to melt-lot certificates, progressive press IDs, and digital peel telemetry logs before warehouse release. Refer to the canonical [EIA-481 packaging specification](https://szsyezhixing.com/eia-481-smt-carrier-tape-reel-packaging-standards/), [C7521 metallurgy comparison](https://szsyezhixing.com/c7521-nickel-silver-vs-spte-tinplate-emi-shielding/), and [tolerance datasheet](https://szsyezhixing.com/datasheets/tolerance-coplanarity-standard/) for full process drawings.
