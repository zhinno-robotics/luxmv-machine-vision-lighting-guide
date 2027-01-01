# Machine Vision Lighting Selection Guide & Evaluation Templates

[![Website](https://img.shields.io/badge/Website-luxmv.com-0f766e)](https://www.luxmv.com)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0f172a)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Open engineering reference, lighting geometry decision matrices, sample-evaluation worksheet, and AI buyer-agent selection skill (`SKILL.md`) maintained by **[LuxMV](https://www.luxmv.com)** for machine vision engineers, OEM machine builders, and system integrators.

Record the exact model, wavelength, working distance and controller settings for each sample image. Keep the drawing revision with your evaluation notes.

---

## 1. Lighting Geometry Selection Matrix

Choose illumination geometry from the **material, surface finish, defect orientation, and motion** rather than brightness alone:

| Inspection Condition / Surface | Primary Candidate Geometry | Public Reference & Model Series |
|---|---|---|
| Flat reflective surface (metal, glass, silicon wafer) requiring uniform specular reflection | **Coaxial Light** | [Coaxial Lights](https://www.luxmv.com/machine-vision-lights/coaxial-lights) |
| Curved, glossy, or uneven surface where glare hides defects | **Dome / Diffuse Shadowless Light** | [Dome Lights](https://www.luxmv.com/machine-vision-lights/dome-lights) |
| Fine surface scratches, embossed marks, or raised edges | **Low-Angle Ring or Bar Light (Dark-Field)** | [Bar Lights](https://www.luxmv.com/machine-vision-lights/bar-lights) · [Ring Lights](https://www.luxmv.com/machine-vision-lights/ring-lights) |
| Silhouette, outer contour, hole diameter, or translucent edge measurement | **Backlight** | [Backlights](https://www.luxmv.com/machine-vision-lights/backlights) |
| High-speed continuous web, plastic film, foil, or sheet inspection | **Line Scan Light** | [Line Scan Lights](https://www.luxmv.com/machine-vision-lights/line-scan-lights) |
| Fluorescence, coatings, moisture, silicon, or material penetration | **UV / IR / SWIR Light** | [UV, IR & SWIR Lights](https://www.luxmv.com/machine-vision-lights/uv-ir-swir-lights) |
| Trigger synchronization, constant-current dimming, or strobe overdrive | **Light Controller** | [Light Controllers](https://www.luxmv.com/machine-vision-light-controllers) |

### Start with the image you need

| Inspection task | First comparison | Record before requesting a sample |
|---|---|---|
| [Separate scratches from machining marks](https://www.luxmv.com/applications/reflective-metal-scratch-inspection) | Rotate the part under a bar light. Check the same scratch against the finish in both orientations. | Light direction, camera exposure and the smallest relevant scratch |
| [Measure an edge at different heights](https://www.luxmv.com/guides/telecentric-collimated-vs-diffuse-backlight) | Compare diffuse and collimated backlights at the nearest and farthest part positions. | Edge shift in pixels, field of view and height range |
| [Read a direct part mark on a shaft](https://www.luxmv.com/applications/laser-etched-dpm-code-reading-lighting) | Compare a grazing ring and a diffuse dome at the same three rotation angles. | First reads, no-reads and misreads at each angle |
| [Check vial fill height](https://www.luxmv.com/applications/transparent-glass-ampoule-fill-level-lighting) | Image known levels at the centre and both sides of the guide rail. | Meniscus reference and largest absolute error in mm |
| [Inspect electrode foil or a tab weld](https://www.luxmv.com/applications/ev-battery-foil-tab-weld-inspection-lighting) | Check the web exposure budget and compare weld images from opposite directions. | Line rate, motion smear and the smallest visible defect |
| [Choose an inspection lens · Deutsch](https://www.luxmv.com/de/industrial-lenses) | Compare the field at the required working distance with the available sensor area. | Sensor dimensions, mounting space and minimum feature size |
| [Read a reflective mark · 日本語](https://www.luxmv.com/ja/machine-vision-lights/coaxial-lights) | Check a coaxial image at the centre and corners as the part tilts. | Mark size and permitted tilt |
| [Synchronize a strobe · 한국어](https://www.luxmv.com/ko/machine-vision-light-controllers) | Compare the camera exposure window with the controller pulse timing. | Trigger type, exposure, pulse duration and repetition rate |

Try a geometry in the [virtual lighting lab](https://www.luxmv.com/tools/virtual-lighting-lab), then compare a known good part and a reject on the bench. Use the [inspection brief](https://www.luxmv.com/tools/lighting-selection-brief) to send the observations and machine limits to engineering.

Use the [bench comparison sheets](./docs/inspection-comparison-records.md) to record repeatable tests for marks, liquid levels and moving foil. Each sheet includes a worked calculation and blank rows to copy into a project record.

### Key Comparison Guides

- [Lighting Selection Method](https://www.luxmv.com/guides/lighting-selection-method) — Geometry → Pattern → Wavelength → Filter order of evaluation.
- [Coaxial vs. Dome vs. Low-Angle Lighting](https://www.luxmv.com/guides/coaxial-vs-dome-vs-low-angle-lighting) — Trade-offs on reflective and curved surfaces.
- [Ring Light vs. Bar Light](https://www.luxmv.com/guides/ring-light-vs-bar-light) — Part-size envelope and directional contrast criteria.
- [Backlight vs. Coaxial Lighting](https://www.luxmv.com/guides/backlight-vs-coaxial-lighting) — Silhouette vs. specular surface inspection.
- [Polarized Lighting for Reflective Surfaces](https://www.luxmv.com/guides/polarized-lighting-reflective-surfaces) — Glare suppression boundaries.
- [Strobe Controller Synchronization](https://www.luxmv.com/guides/strobe-controller-synchronization) — Trigger timing, pulse width, and exposure alignment.

---

## 2. Included Engineering Assets

- **[`SKILL.md`](./SKILL.md)** — Ready-to-use Agent Skill for Claude Code, Cursor, and engineering assistants to shortlist candidate illumination geometries and build prefilled inquiry links.
- **[`docs/lighting-evaluation-record.md`](./docs/lighting-evaluation-record.md)** — Reproducible sample-evaluation record and RFQ input checklist.
- **[`docs/supplier-selection-checklist.md`](./docs/supplier-selection-checklist.md)** — Technical procurement checklist separating public catalog evidence from project-confirmed terms.
- **[`docs/catalog-series-index.md`](./docs/catalog-series-index.md)** — Index of 127 active LuxMV lighting, controller, lens, and camera series with direct spec & 3D STEP links.
- **[`data/luxmv-catalog-series.json`](./data/luxmv-catalog-series.json)** & **[`CSV`](./data/luxmv-catalog-series.csv)** — Machine-readable catalog snapshot. Its 131 rows include four historical navigation entries documented in the series index.
- **[`docs/drop-in-replacement-checklist.md`](./docs/drop-in-replacement-checklist.md)** — 24 V & legacy machine vision light cross-reference checklist.
- **[`llms.txt`](./llms.txt)** — Machine-readable index of LuxMV public engineering resources.

---

## 3. Online Engineering Tools & Ungated 2D Drawings

- **Product Catalog & Geometry Filter**: https://www.luxmv.com/products
- **Ungated 2D Dimensional PDFs**: https://www.luxmv.com/products?drawing=1
- **FOV & Working-Distance Calculator**: https://www.luxmv.com/tools/fov-wd-calculator
- **RFQ Lighting Selection Brief Builder**: https://www.luxmv.com/tools/lighting-selection-brief
- **Application Reference Library**: https://www.luxmv.com/applications

---

## Contact

- Website: https://www.luxmv.com
- Engineering & RFQ Contact: https://www.luxmv.com/contact
- Email: info@luxmv.com
