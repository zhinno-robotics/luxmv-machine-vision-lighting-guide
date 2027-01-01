# Bench comparison sheets for industrial lighting

Use one sheet per station. Copy the rows for each illumination setup and keep the original images. The numbers in the worked calculations are examples.

Record the sample ID, raw image filename, light model, wavelength, light-to-part distance, camera exposure, aperture, gain and trigger settings. Start with fixed optics and processing. If a geometry needs more light, repeat at the permitted exposure and record what changed.

## 1. Will a direct part mark read at the limits of shaft rotation?

Compare [DPM lighting geometries](https://www.luxmv.com/applications/laser-etched-dpm-code-reading-lighting) on the same shaft. Include the shallowest acceptable mark and the finish that produces the most glare. Use the same reader configuration for both tests. Count one first attempt per trigger and compare the decoded string with the expected value.

| Setup | Shaft angle | Triggers | Correct first reads | No-reads | Wrong strings | Worst frame |
|---|---|---:|---:|---:|---:|---|
| A | Minimum | | | | | |
| A | Centre | | | | | |
| A | Maximum | | | | | |
| B | Minimum | | | | | |
| B | Centre | | | | | |
| B | Maximum | | | | | |

Example calculation with 98 correct reads, one no-read and one wrong string in 100 triggers gives a 98% first-read rate. Keep the wrong string separate because it could pass an item under a different identity. Compare the weakest position for each setup.

## 2. Does the measured liquid height move with the vial?

Use [glass vial and ampoule lighting](https://www.luxmv.com/applications/transparent-glass-ampoule-fill-level-lighting) to compare diffuse and collimated backlighting. Establish the liquid height from a fixed datum and consistently use the same point on the meniscus. Start with a known fill, then repeat near both acceptance limits. Include an empty container to identify glass reflections.

| Setup | Rail position | Reference mm | Reading mm | Signed error mm | Frame ID |
|---|---|---:|---:|---:|---|
| Diffuse | Left | | | | |
| Diffuse | Centre | | | | |
| Diffuse | Right | | | | |
| Collimated | Left | | | | |
| Collimated | Centre | | | | |
| Collimated | Right | | | | |

For a 20.00 mm reference, readings of 19.93, 20.01 and 20.04 mm give a largest absolute error of 0.07 mm and a position-to-position spread of 0.11 mm. Record both. A small average error can conceal a shift at one rail limit.

## 3. What exposure will freeze a moving web?

For [electrode foil and tab weld inspection](https://www.luxmv.com/applications/ev-battery-foil-tab-weld-inspection-lighting), set the along-web sampling pitch and allowable smear in millimetres. Use the maximum web speed. Divide speed by pitch for the minimum line rate. Divide allowable smear by speed for the maximum effective exposure.

| Speed (mm/s) | Pitch (mm/line) | Smear budget (mm) | Minimum lines/s | Maximum exposure (µs) |
|---:|---:|---:|---:|---:|
| 2,000 | 0.05 | 0.02 | 40,000 | 10 |
| | | | | |

At 40,000 lines/s one line period is 25 µs. An exposure lasting that full period would smear the web by 0.05 mm. Check signal on the darkest coating at 10 µs and confirm that the bare foil stays below clipping. Compare the result in the [motion blur experiment](https://www.luxmv.com/tools/virtual-lighting-lab/experiments/motion-blur-exposure).

For a stationary weld, save both lighting directions with the camera fixed. Label each observable feature such as spatter or an irregular edge. Keep any independently measured weld strength with the matching sample ID.

## Transfer to engineering

Attach the worst image from each setup, the comparison rows and the limits of the production fixture to the [evaluation record](./lighting-evaluation-record.md). Carry the most important constraint into the [lighting selection brief](https://www.luxmv.com/tools/lighting-selection-brief).
