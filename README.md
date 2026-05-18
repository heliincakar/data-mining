# Data Mining & Reality Check: Financial and Nutritional Analysis

This repository demonstrates how data mining and unsupervised learning techniques can be used to challenge popular myths (Astrology) and marketing claims (Food Industry) through objective, data-driven analysis.

---

## Technical Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn (K-Means), Matplotlib, Seaborn, yfinance
* **Environment:** Jupyter Notebook / VS Code

---

## Project 1: Astro-Finance (Mercury Retrograde vs. Bitcoin)
**The Question:** Do Mercury Retrograde periods actually cause "chaos" and high volatility in the cryptocurrency market (Bitcoin) as widely claimed in pop culture?

### Methodology
* Daily Bitcoin (BTC-USD) price data from 2020 to 2026 was extracted using the `yfinance` API.
* Mercury Retrograde dates were integrated into the dataset as a boolean feature (Is_Retro) using astronomical calendars.
* Volatility (Standard Deviation of returns) was compared between Retrograde and non-Retrograde periods to identify any statistical anomalies.

### Key Findings
The analysis revealed that, contrary to popular belief, Bitcoin's volatility during Mercury Retrograde periods was actually **~10% lower** than during normal periods. This serves as a mathematical proof that market behavior often contradicts popular superstitions.

![alt text](image-2.png)

---

## Project 2: Food Nutrient Clustering (Marketing vs. Reality)
**The Question:** Do products labeled as "Diet," "Fit," or "Healthy" actually belong to a different nutritional category when analyzed strictly by their chemical/nutritional composition (Calories, Sugar, Protein)?

### Methodology
* A dataset of various snack products was curated based on nutritional values per 100g.
* Features were normalized using `StandardScaler` to ensure unbiased distance calculations for the algorithm.
* **K-Means Clustering** was applied to group products into 3 distinct clusters based on their nutritional density.

### Key Findings
* **The "Trap" Clusters:** The algorithm disregarded the "Diet" labels and grouped several "Fit" biscuits into the same cluster as "Regular Candy/Wafers" due to their high sugar-to-protein ratio.
* **Objective Lens:** Machine learning proves that many "Diet" products are nutritionally identical to regular snacks, highlighting the gap between marketing labels and data reality.

![alt text](image-3.png)