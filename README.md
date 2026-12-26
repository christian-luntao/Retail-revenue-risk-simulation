# Statistical Hypothesis Testing & Monte Carlo Risk Analysis of Retail Revenue

## Overview
An end-to-end statistical modeling and financial risk simulation evaluating 6 months (180 days) of **simulated** daily revenue data for a hypothetical mini grocery store in Philippine Pesos (PHP). Using synthetic data designed to mirror realistic retail seasonality, this project progresses from classical parametric hypothesis testing to non-parametric bootstrapping, calendar segmentation, and a 10,000-run Monte Carlo profit and stress-test simulation.

---

## Synthetic Data Generation
To ensure full reproducibility, the 180-day baseline dataset is generated in Python using a fixed random seed (`np.random.seed(549785554)`):
* **Baseline Distribution:** Drawn from a normal distribution ($\mu = \text{₱25,000}$, $\sigma = \text{₱4,000}$, $n = 180$).
* **Weekend Seasonality:** Every 6th and 7th day (`Day % 7 >= 5`) is tagged as a weekend and receives a **+₱3,000** revenue boost prior to calendar segmentation and Monte Carlo sampling.

---

## Methodology & Findings

* **Baseline Summary & One-Sample *t*-Test:** Evaluated 180 days of baseline simulated daily revenue (mean **₱24,995.15**, SD **₱3,922.57**, median **₱25,061.99**) against management's daily target of ₱24,000. The difference is statistically significant (*t* = **3.4037**, *p* = **0.0008**), confirming daily sales reliably exceed the target.
* **Assumption Stress-Testing:** Verified normality using the Shapiro-Wilk test (*p* = **0.8059**, indicating no significant departure from normality) and computed a 10,000-resample non-parametric Bootstrap 95% confidence interval for the true mean: **(₱24,427.24, ₱25,559.79)**.
* **Calendar Driver Analysis:** Segmented weekdays (mean **₱24,456.45**) vs. weekends (mean **₱29,357.76**), revealing a **+₱4,901.31** weekend revenue boost. A two-sample *t*-test confirms this difference is highly significant (*p* < **0.0001**).
* **Monte Carlo Monthly Risk Simulation:** Sampled with replacement from the weekend-adjusted 180-day dataset to simulate 10,000 future 30-day months against **₱690,000.00** in fixed monthly operating expenses (₱23,000/day) to measure loss probability and 5% Value-at-Risk (VaR).
* **Downturn Stress Test (-15% Revenue Shock):** Modeled a nearby competitor opening where daily sales drop by 15% (`Daily_Sales * 0.85`) while fixed operating costs remain constant, comparing normal vs. stressed profit distributions.

---

## Key Simulation Results (10,000 Simulated 30-Day Months)

| Scenario | Fixed Monthly Cost | Expected Monthly Profit | Probability of Net Loss | 5% Worst-Case Profit (VaR) |
| :--- | :--- | :--- | :--- | :--- |
| **Baseline (Normal Operations)** | ₱690,000.00 | ₱85,427.32 | 0.02% | ₱45,658.77 |
| **Stress Test (-15% Revenue Drop)** | ₱690,000.00 | -₱30,625.04 | 93.35% | -₱64,577.55 |

### Key Takeaways
* **Strong Baseline Cushion:** Under normal conditions, strong weekend performance pushes average monthly revenue to ~**₱775,427.32**, generating an expected monthly profit of **₱85,427.32** and keeping the risk of a losing month near zero (**0.02%**).
* **High Operating Leverage Risk:** Because fixed overhead (₱690,000/month) makes up ~89% of baseline revenue, a 15% drop in customer demand swings the business into an average monthly loss of **-₱30,625.04** (with a **93.35%** chance of losing money)—highlighting the need for a **₱65,000–₱130,000** cash reserve to weather 1–2 slow months.

---

## Visualizations Generated
Running the script outputs three diagnostic and simulation charts:
1. **Distribution of Daily Sales (180 Days):** Histogram comparing baseline daily sales against the ₱24,000 target and actual sample mean.
2. **Monte Carlo Simulation of Monthly Profits:** Distribution of 10,000 simulated 30-day net profits highlighting the ₱0 break-even threshold and 5th percentile VaR.
3. **Normal vs. -15% Revenue Drop Comparison:** Overlapping profit distributions illustrating the shift into net losses under competitive pressure.

---

## Language Used
* **Python**
