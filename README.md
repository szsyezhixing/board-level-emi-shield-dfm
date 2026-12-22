# Board-Level EMI/RFI Shield DFM & Packaging Reference

Open-source engineering reference for board-level EMI/RFI shield cans, spring clips, progressive stamping materials, SMT reflow coplanarity, and EIA-481-D carrier tape packaging.

This repository serves hardware design engineers, EMC test leads, and SMT manufacturing teams seeking quantitative mechanical tolerances without vendor lock-in.

**Live Engineering Tool:** [EMI Shield Material Filter & EIA-481 Reel Calculator](https://szsyezhixing.github.io/board-level-emi-shield-dfm/)

---

## Repository Navigation

| Resource | Format | Engineering Scope |
| :--- | :--- | :--- |
| [docs/index.html](https://szsyezhixing.github.io/board-level-emi-shield-dfm/) | Interactive Web Tool | Alloy filter matrix and EIA-481 pieces-per-reel calculator |
| [docs/alloy-comparison-c7521-spte-sus304.md](docs/alloy-comparison-c7521-spte-sus304.md) | Markdown Guide | Electrical, magnetic, corrosion, and reflow metrics across 6 alloys |
| [docs/smt-coplanarity-and-reflow-dfm.md](docs/smt-coplanarity-and-reflow-dfm.md) | Markdown Guide | Coplanarity targets, stencil apertures, 1-piece vs 2-piece trade-offs |
| [docs/eia481-tape-and-reel-specs.md](docs/eia481-tape-and-reel-specs.md) | Markdown Guide | Tape widths, ESD resistivity, peel force, and nozzle flat zones |
| [data/emi-shield-alloys.csv](data/emi-shield-alloys.csv) | CSV Dataset | Flat tabular alloy properties for spreadsheet and CAD scripts |
| [data/emi-shield-alloys.json](data/emi-shield-alloys.json) | JSON Dataset | Structured alloy engineering parameters for automated tooling |

---

## Core Engineering Benchmarks

- **Progressive Stamping Profile Tolerance:** Standard formed perimeter tolerance of `±0.02 mm` to `±0.05 mm` depending on span and bend count.
- **SMT Foot Coplanarity:** Target `≤ 0.05 mm` across standard footprints under `40 mm`, and `≤ 0.03 mm` on automotive or large multi-cavity assemblies.
- **Alloy Distinction:** `C7521` (`JIS H 3110`, 64Cu-18Ni-18Zn) prioritizes formability and direct solderability; `C77000 / C7701` (`ASTM B122`, 55Cu-18Ni-27Zn) increases spring temper stiffness.
- **Carrier Tape Peel Control:** Maintain `0.2–0.7 N` peel force (`300 mm/min`, `165°–180°`) inside the full `EIA-481-D` `0.1–1.0 N` tolerance band.
- **Carrier ESD Grades:** Specify conductive (`< 10^6 Ω/sq`) or static-dissipative (`10^6–10^9 Ω/sq`) pocket polymers matched to device sensitivity.

---

## Licensing

- **Code & Web Tools (`docs/index.html`):** Licensed under the [MIT License](LICENSE-MIT).
- **Engineering Guides & Datasets (`docs/*.md`, `data/*`):** Licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE-CC-BY-4.0).

---

Maintained by [Shenzhen Yezhixing Technology Co., Ltd.](https://szsyezhixing.com/)

- Official Website: [szsyezhixing.com](https://szsyezhixing.com/)
- YouTube: [@szsyezhixing](https://www.youtube.com/@szsyezhixing)
- Instagram: [@szsyezhixing](https://www.instagram.com/szsyezhixing/)
