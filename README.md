# 🚗 Uber NYC Demand Analysis — EDA Case Study

> **Extracting actionable business insights from 29,000+ ride records across New York City boroughs**

[![Made with Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-2.0-green?style=flat-square)](https://pandas.pydata.org)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.13-orange?style=flat-square)](https://seaborn.pydata.org)
[![McCombs · UT Austin](https://img.shields.io/badge/McCombs-UT%20Austin-bf5700?style=flat-square)](https://mccombs.utexas.edu)

---

## 📌 Business Problem

Ridesharing demand is highly volatile — it fluctuates with time, weather, borough, and local events. For Uber to maximise driver availability and revenue, it needs to understand *what drives pickups* and *when*.

As a Data Scientist in Uber's New York office, the task was to analyse historical ride and weather data to answer three key questions:

1. What variables influence the number of pickups?
2. Which factor affects pickups the most — and why?
3. What recommendations can help Uber capitalise on demand fluctuations?

---

## 📊 Dataset

| Feature | Description |
|---|---|
| `pickup_dt` | Date and time of pickup (hourly) |
| `borough` | NYC borough (Manhattan, Brooklyn, Queens, Bronx, Staten Island, EWR) |
| `pickups` | Number of pickups in that hour |
| `spd` | Wind speed (mph) |
| `vsb` | Visibility (miles) |
| `temp` | Temperature (°F) |
| `dewp` | Dew point (°F) |
| `slp` | Sea level pressure |
| `pcp01` | 1-hour liquid precipitation |
| `pcp06` | 6-hour liquid precipitation |
| `pcp24` | 24-hour liquid precipitation |
| `sd` | Snow depth |
| `hday` | Holiday flag (Y/N) |

**Dataset shape:** 29,101 rows × 13 columns | **Period:** January–June 2015

---

## 🔍 Key Findings

### Demand Drivers
- **Time of day** is the strongest predictor — pickups peak during evening rush hours (5–8 PM) across all boroughs
- **Temperature** shows a strong positive correlation with pickups — warmer weather drives significantly more rides
- **Day of week** matters: weekdays consistently outperform weekends in total pickup volume
- **Borough concentration**: Manhattan dominates with ~60%+ of all pickups; Staten Island and EWR contribute minimally

### Weather Impact
- **Visibility** has a positive effect — low visibility (fog, heavy rain) suppresses demand
- **Snow depth** negatively impacts pickups — extreme winter conditions reduce rides significantly
- **Wind speed** has a moderate negative correlation with demand

### Holiday Effect
- Only ~4% of observations fall on holidays; holiday demand patterns differ significantly from regular weekdays — pickups spike late night on holidays

### Missing Value Treatment
- `borough` (3,043 nulls): Treated as a separate `Unknown` category — null % matched each borough's share (~15%)
- `temp` (359 nulls): All from Brooklyn, January 1–15. Imputed using mean temperature from Jan 16–31 for Brooklyn (mean ≈ median, low skew)

---

## 🛠️ Technical Approach

```
Data Loading → Overview & Shape Check → Data Type Fixing (datetime parsing)
→ Feature Engineering (hour, month, weekday extraction)
→ Missing Value Treatment → Univariate Analysis → Bivariate Analysis
→ Correlation Heatmap → Borough-level Segmentation → Business Recommendations
```

**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

---

## 💡 Business Recommendations

1. **Surge pricing preparation**: Pre-schedule driver incentives for 5–8 PM on weekdays, especially in Manhattan
2. **Weather-based dynamic allocation**: Reduce driver targets on snow days; increase supply on warm, clear evenings
3. **Borough-specific strategy**: Focus driver acquisition in Manhattan and Brooklyn; deprioritise Staten Island and EWR for supply-side investment
4. **Holiday playbook**: Shift driver availability to late-night slots on public holidays — demand pattern inverts vs. regular days
5. **Temperature triggers**: Build a demand forecasting alert when temperature crosses 65°F — historically a strong pickup catalyst

---

## 📁 Project Structure

```
uber-demand-eda/
├── Uber_Case_Study.ipynb    # Main analysis notebook
├── Uber_Data.csv            # Dataset (29K+ records)
└── README.md
```

---

## 🚀 How to Run

```bash
git clone https://github.com/shaw-vishal/uber-demand-eda
cd uber-demand-eda
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Uber_Case_Study.ipynb
```

---

## 👤 Author

**Vishal Shaw** — Data Scientist | PGP DS & GenAI, McCombs School of Business, UT Austin

[Portfolio](https://shaw-vishal.github.io) · [GitHub](https://github.com/shaw-vishal) · [Email](mailto:vishshaw6@gmail.com)
