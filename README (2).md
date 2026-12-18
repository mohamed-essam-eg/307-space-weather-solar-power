# Space Weather & Satellite Solar Array Telemetry Analytics

| Course | 307 Data Analysis and Algorithms |
|---|---|
| Challenge | Space Weather & Satellite Solar Array Telemetry Analytics (May 2024) |

## Team

| # | Name | ID |
|---|---|---|
| 1 | Mohamed Essam sadik | 931260080 |
| 2 | Malak Ahmed Rabie | 931250418 |
| 3 | Karim Ayman Bakr | 931240258 |

## What this project does

The notebook forecasts the total solar-array output of a two-panel CubeSat five minutes ahead, using the
satellite's own voltage and current telemetry together with the GOES space-weather measurements for the same
window. It cleans and time-aligns the two sources, builds lagged, calendar and environmental features, splits the
27 days chronologically into 60/20/20 train, validation and test blocks, and compares a persistence reference
against a random forest and histogram gradient boosting, with a solar-history-only ablation to test whether the
space-weather inputs add anything.

The headline result is that the space environment does not help: persistence is the hardest model to beat at
**MAE 0.652 W** on the test block, against **0.866 W** for the random forest and **1.009 W** for gradient boosting,
and the storm days differ from the quiet days by only **+0.003 W (95% interval −0.005 to +0.010 W)**, so the
May 2024 storm leaves no measurable trace in the array output.

## Files

| File | What it is |
|---|---|
| `DAA_Notebook.ipynb` | The full analysis notebook: preparation, integration, features, models, evaluation, interpretation and the technical decision log |
| `DAA_Final_Presentation.pptx` | The final presentation of the project |
| `RAW_Satellite_Power_Panel1_Panel2_May2024.csv` | 1-minute CubeSat solar-array telemetry, 1 to 27 May 2024: raw channels, panel voltages, currents, panel powers and total power |
| `All_spaceweather_5M.xlsx` | 5-minute GOES space-weather observations for the same window, sheet `goess_part_flux_P5M`: proton and electron fluxes, solar-wind plasma, geomagnetic indices and the interplanetary magnetic field |

## How to run

The notebook is built for Google Colab and needs no installation.

```text
1. Open DAA_Notebook.ipynb in Colab with the badge below.
2. Run the first cell. It asks you to upload two files:
       RAW_Satellite_Power_Panel1_Panel2_May2024.csv
       All_spaceweather_5M.xlsx
   Both are in this repository; download them first, then upload them when prompted.
3. Choose Runtime > Run all, and let the notebook run top to bottom.
```

The last cell packages the result tables and downloads them as a ZIP.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohamed-essam-eg/307-space-weather-solar-power/blob/main/DAA_Notebook.ipynb)

## Datasets

Both files were supplied with the 307 course challenge and are committed here so the work can be re-run as it was
submitted.

- `RAW_Satellite_Power_Panel1_Panel2_May2024.csv` — 1-minute CubeSat solar-array telemetry for 1 to 27 May 2024, the
  course challenge telemetry file.
- `All_spaceweather_5M.xlsx` — 5-minute GOES space-weather observations for the same window, sheet
  `goess_part_flux_P5M`. The workbook holds 8,641 rows, of which 868 carry no timestamp; those rows are kept in the
  file but excluded from the time-based integration.
