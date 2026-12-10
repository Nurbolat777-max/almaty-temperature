# Understanding Hourly Temperature in Almaty

SDS 307 Modern Regression Analysis, final project. Khamidulla Bexultan and Serikov Nurbolat.

**Live site:** the interactive project page (`index.html`) is published with GitHub Pages.

**Question:** how are current weather and time of day associated with the temperature in Almaty one hour later, after accounting for the current temperature?

| File | What it is |
|---|---|
| `index.html` | Interactive project website: next-hour calculator built from the fitted model, charts, findings |
| `SDS_307_Final_Project.ipynb` | Full analysis notebook (cleaning, EDA, models, assumption checks, interpretation) |
| `almaty_hourly_era5_seamless_2023_2025.csv` | Hourly ERA5-Land data for Almaty, 2023–2025, from Open-Meteo |
| `era5_vs_seamless_check.csv` | Three days of ERA5 vs ERA5-Land, used to justify the data source |
| `SDS307_Almaty_Presentation.pdf` | Presentation slides |

**Result:** on the held-out year 2025, the final multiple regression lowers the error from 1.34 °C ("next hour = now") to 0.80 °C (−40 %) and explains 64 % of the hourly change.

Data: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ECMWF ERA5-Land).
