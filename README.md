# Smart Mobility & Urban Traffic Analytics

## Overview

Predictive analytics project analyzing NYC traffic patterns from 5,000 sensor observations to classify traffic conditions and surface actionable insights for city planners.

---

## Dataset

| Metric | Value |
|--------|-------|
| **Rows** | 5,000 |
| **Columns** | 15 |
| **Features** | Vehicle count, speed, occupancy, weather, emissions, energy |
| **Target** | Traffic Condition (High / Medium / Low) |

---

## Key Findings

- **Speed** is the #1 traffic congestion predictor
- **Rush hours** (7–9 AM, 5–7 PM) drive peak emissions
- Emissions persist even at low congestion — **EV adoption needed**
- Ride-sharing demand is congestion-independent
- Emissions and energy consumption are nearly identical (r = 0.98)

---

## Model Results

| Model | Test Accuracy | CV Score |
|-------|---------------|----------|
| **Random Forest** | **85.2%** | **84.8%** |
| Gradient Boosting | 84.1% | 83.6% |
| Logistic Regression | 78.5% | 77.9% |

---

## Quick Start

1. Open `Smart_Mobility_Analysis.ipynb` in Jupyter/VS Code
2. Run all cells to generate visualizations and model comparisons
3. Review `plot_01_*.png` through `plot_10_*.png` for insights
4. Check Section 8 for city planning recommendations

---

## Recommendations

✓ Deploy speed-triggered adaptive traffic signals  
✓ Implement emissions-based congestion pricing  
✓ Incentivize EV adoption through targeted charges

---

**Author:** Gaurav Vishnu Chavan | **Roll:** DW220
