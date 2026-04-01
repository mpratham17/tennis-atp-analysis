# 🎾 ATP Tennis Tournament Analysis (2000–2016)

Exploratory data analysis of **46,652 ATP Tour matches** across major tournaments from 2000 to 2016, covering player performance, surface statistics, upset trends, and match patterns.

---

## 📁 Dataset

| Property    | Detail                                                              |
|-------------|---------------------------------------------------------------------|
| Source      | ATP Tour Match Data                                                 |
| Matches     | 46,652                                                              |
| Players     | 1,383 unique                                                        |
| Tournaments | 233 unique                                                          |
| Surfaces    | Hard, Clay, Grass, Carpet                                           |
| Series      | Grand Slam, Masters, Masters Cup, International, International Gold |


---

## 📊 Analysis Tasks Covered

### 🟢 Level 1 — Pandas Basics
- Top 10 players by total wins (2000–2016)
- Total matches played per surface
- Matches played per year (with trend plot)

### 🟡 Level 2 — Grouping & Aggregation
- Surface win rates for Federer, Nadal, and Djokovic
- Average winner/loser rank per tournament series
- Upset rate per round (lower-ranked player wins)
- Retirement and walkover trends per year
- Top 5 most dominant players when ranked inside top 10

### 🔴 Level 3 — Match Score Analysis
- Longest matches by total games played
- 5-set match frequency by surface and round
- Grand Slam 5-set match kings (comeback leaders)
- Average games played per round
- Comeback rate — players who win after losing the first set

### ⚫ Level 4 — Upset Analysis
- Upset rate per year — is tennis becoming more unpredictable?

---

## 🔍 Key Findings

- **Nadal** dominates Clay with a **~91% win rate** — highest of any player on any surface
- **Federer** leads on Grass with **~88% win rate**
- **Djokovic** is the most consistent on Hard courts (~85%)
- **4th Round** produces the highest average games played — the most physically grueling round
- **Semifinals** have the highest 5-set match rate (~23%) — most evenly contested stage
- **Carpet** was phased out after 2009 — small sample makes its stats unreliable
- Upset rates remain **relatively stable** across the years (~28-32%)

---

## 🛠️ Data Cleaning Steps

- Dropped 28 bookmaker odds columns and ranking points columns
- Standardized player names — `Nadal-Parera R.` → `Nadal R.`
- Stripped trailing whitespace from all player/location name columns
- Converted ranks to numeric using `pd.to_numeric(errors='coerce')`
- Applied memory-efficient dtypes (`Int8`, `Int16`, `category`)
- Filtered out incomplete matches (`Comment != 'Completed'`) for rate calculations
- Used `Wsets == 3` instead of `W5.notna()` for reliable 5-set match detection

---

## 🚀 Getting Started

```bash
git clone https://github.com/mpratham17/tennis-atp-analysis.git
cd tennis-atp-analysis

# Then open the notebook
jupyter notebook Tennis_ATP_Analysis.ipynb
```

---

## 📂 Repository Structure

```
tennis-atp-analysis/
│
├── Tennis_ATP_Analysis.ipynb   # Main analysis notebook
├── README.md                   # Project overview
├──Tennis.csv                   # Raw-Dataset of Tennis ATP 2000-2016
├──Tennis_Cleaned.csv           # Cleaned Dataset of Tennis.csv
```

---

*Dataset covers ATP Tour matches only. WTA and doubles matches are not included.*
