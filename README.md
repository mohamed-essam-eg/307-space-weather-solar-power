# Space Weather & Satellite Solar Array Telemetry Analytics

Course challenge for **307 خوارزميات تحليل البيانات (Data Analysis and Algorithms)**.

A CubeSat carries two body-mounted solar panels. The notebook asks how much power the array produces, whether the
observed production matches what the array should produce, and whether the space environment itself changes the
output during the strong geomagnetic storm of May 2024.

## Datasets

Both files were supplied with the challenge and are committed here so the notebook runs without any download step.

| File | What it is | Source |
|---|---|---|
| `RAW_Satellite_Power_Panel1_Panel2_May2024.csv` | 1-minute CubeSat solar-array telemetry, 1 to 27 May 2024: panel voltages, currents, panel powers and total power (12 columns) | Supplied with the 307 course challenge |
| `All_spaceweather_5M.xlsx`, sheet `goess_part_flux_P5M` | 5-minute GOES space-weather observations for the same window: proton and electron fluxes, solar-wind density, speed and temperature, SYM-H, ASY-H, AE/AL/AU indices and the interplanetary magnetic field | Supplied with the 307 course challenge (GOES particle-flux and field/plasma feed) |

The two sources cover the same 1 to 27 May 2024 window at two different rates, which is the integration problem the
challenge asks about.

## Results in one line

The random forest predicts the held-out test block with **MAE 0.128 W against a 0.272 W persistence baseline**
(2.9 % of the 4.43 W mean sunlit generation), and the space-weather finding is **negative**: once the 45-minute
sunlit / 45-minute eclipse duty cycle is known, energetic particle flux, solar wind and the geomagnetic indices add
nothing measurable to array output, so the storm of May 2024 leaves no detectable trace in the power record.

## How to run

Open the notebook in Colab and choose **Run all**. No installs and no downloads are needed: the two data files sit
next to the notebook in the repository and the loader picks them up from there.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohamed-essam-eg/307-space-weather-solar-power/blob/main/307_Space_Weather_Solar_Power_Analysis.ipynb)

Runtime is about two minutes on a laptop CPU. Random seeds are fixed, so the results are reproducible. Locally the
notebook needs `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib` and `openpyxl`.

## What is in the notebook

1. Problem statement and engineering context
2. Data understanding, preparation and integration
3. Feature engineering and algorithmic complexity
4. Algorithm and model development (two references, three advanced models, chronological validation)
5. Model evaluation and performance analysis
6. Statistical validation and significance analysis
7. Bonus: space weather versus solar power during the May 2024 storm
8. Technical decision log
9. Reproduction notes, limitations and references
