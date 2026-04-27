# Project #1 — Nebraska Air Quality Data Analysis

**CIVE 202: Civil Engineering Analysis II  |  University of Nebraska–Omaha  |  Spring 2026**
**Author:** Mina Awad
**Course Instructor:** Dr. Kaycie Lane, P.E.
**Submission Date:** February 3, 2026

---

## Project Overview

The **UNMC Water, Climate and Health Group** retained this analysis to summarize air quality patterns across Nebraska using daily observations from a network of **AirPurple low-cost sensors**. The project translates raw multi-sensor pollutant readings into actionable answers to five specific client questions covering location-level concentrations, extreme events, environmental drivers, EPA AQI health-risk events, and (bonus) altitude effects.

### Dataset

| Property | Value |
|---|---|
| Source | AirPurple sensor network (`AirQuality_Daily_StudentVersion.csv`) |
| Observations | 8,301 daily records |
| Sensor sites | 27 across Nebraska |
| Variables | VOC, PM 1.0, PM 2.5, PM 10.0, temperature, humidity, pressure, sensor altitude/lat/lon |

### Client Questions

1. **Concentration rankings** — Top 5 Nebraska locations by mean and median VOC, PM 2.5, and PM 10.0.
2. **Extreme events** — When and where did the maximum VOC, PM 2.5, and PM 10.0 values occur?
3. **Environmental drivers** — Do humidity and temperature have a noticeable effect on air quality?
4. **AQI health risks** — Have there been events classified "Unhealthy for Sensitive Groups" or worse at any sensor?
5. **(Bonus) Altitude impact** — Does sensor altitude correlate with pollutant concentrations?

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This file |
| `CIVE202_Project1_Mina_Awad.ipynb` | Full analysis notebook (final submission) |
| `AirQuality_Daily_StudentVersion.csv` | AirPurple daily sensor readings |
| `AWAD-CIVE202_Project1_SOW.docx` | Scope of Work |
| `Awad_CIVE202_ACD.docx` | Annotated Code Document — line-by-line code annotations |

---

## Methodology Highlights

- **Per-sensor aggregation** via `pandas.groupby().agg()` for max/min/mean/median statistics on each of the three pollutants.
- **Pivot tables** (`pd.pivot_table`) for compact summary deliverables to the client.
- **Custom categorical functions** built with `def`/`if`/`elif` blocks and applied via `.apply()`:
  - `assign_humidity` — Low / High / Very High (50%, 80% thresholds)
  - `assign_temperature` — Below Freezing / Cool / Warm / Hot (32°F, 50°F, 70°F thresholds)
  - `assign_aqi_pm25` — EPA's 6-tier AQI classification (Good → Hazardous)
  - `assign_aqi_pm10` — EPA's PM 10 AQI breakpoints
  - `assign_altitude` — Low / Medium / High (1,500 ft, 2,500 ft thresholds)
- **Cross-tab analysis** of pollutant statistics by humidity level, temperature level, AQI category, and altitude band.
- **Event-level filtering** to isolate "Unhealthy for Sensitive Groups," "Unhealthy," and "Hazardous" days, then re-grouped by location to flag the highest-risk sensors.

See `Awad_CIVE202_ACD.docx` for a line-by-line annotation of every code block.

---

## Reproducing the Analysis

### Requirements

- Python 3.11+
- `pandas` (the only external package required)
- Jupyter Lab or Jupyter Notebook

### Steps

```bash
# 1. Clone
git clone https://github.com/<your-username>/project1-air-quality-nebraska.git
cd project1-air-quality-nebraska

# 2. Install
pip install pandas jupyter

# 3. Launch
jupyter lab CIVE202_Project1_Mina_Awad.ipynb

# 4. Kernel → Restart Kernel and Run All Cells
```

The notebook reads `AirQuality_Daily_StudentVersion.csv` from the same folder, so everything works out of the box.

---

## Data Source

AirPurple is a low-cost air quality monitoring network. Sensor placement, calibration, and known limitations of low-cost PM monitors should be considered when interpreting results — particularly the right-skew in PM readings, which justifies reporting both mean and median in every summary.

---

## License

Produced for academic coursework at the University of Nebraska–Omaha. Code is shared under the MIT License; report content is subject to course academic-integrity policies.
