# Can the Fed Control Inflation and Maintain Full Employment? (2001–2026)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Presentation-1B365D?style=flat-square&logo=github)](https://lunarpointer.github.io/bookish-tribble/fed-v10.html)
[![Data Sources](https://img.shields.io/badge/Data-BLS%20%26%20FRED%20(299%20Months)-4B5D38?style=flat-square)](https://fred.stlouisfed.org/)
[![Visualization](https://img.shields.io/badge/Built%20With-Plotly.js%20%26%20HTML5-0F766E?style=flat-square)](https://plotly.com/javascript/)

An interactive, 8-slide data-storytelling presentation (**Story 7**) evaluating whether the Federal Reserve has fulfilled its Congressional dual mandate—**price stability** (~2.0% CPI) and **maximum employment** ($\le 4.5\%$ civilian unemployment)—across **299 monthly observations** from **October 2001 through September 2026**.

---

## Live Demo

* **Interactive Slide Deck:** [https://lunarpointer.github.io/bookish-tribble/fed-v10.html](https://lunarpointer.github.io/bookish-tribble/fed-v10.html)
* **Repository:** [`lunarpointer/bookish-tribble`](https://github.com/lunarpointer/bookish-tribble)

---

## Narrative Architecture: Setup $\rightarrow$ Conflict $\rightarrow$ Resolution

Rather than presenting an open-ended dashboard, this project uses an explicit three-act narrative arc paired with action-title headlines and distinct chart architectures per slide:

| Stage | Slide | Title & Analytical Focus | Chart / Visual Architecture |
| :--- | :---: | :--- | :--- |
| **Setup** | **1** | **Story Development Focus & Framework Map** — Establishes Congressional dual-mandate benchmarks (2.0% CPI, $\le 4.5\%$ unemployment) and rubric alignment. | Structured Framework Cards |
| **Setup** | **2** | **The Policy Lever & Real Rate Stance** — Contrasts nominal Fed Funds hikes (peaking at 5.33%) against inflation-adjusted Real Fed Funds ($\text{Fed Funds} - \text{CPI YoY}$, troughing at $-8.37\%$). | Step-Area Corridor + Diverging Real Stance Area Chart |
| **Conflict I** | **3** | **Price Stability Deviations** — Isolates monthly inflation overshoots and deflationary undershoots relative to the 2.0% target ($\text{CPI YoY} - 2.0\%$). | Target-Deviation Diverging Bar Chart with Comfort Band |
| **Conflict II** | **4** | **Maximum Employment Across Regimes** — Compares prolonged post-GFC labor slack (6.65% median) against labor-market resilience during 2020–2026 tightening (4.2% median). | Dual-View Monthly Trajectory + Regime Boxplot Distribution |
| **Conflict III** | **5** | **Monetary Transmission Lags & Crisis Peaks** — Demonstrates the 12–24 month policy lag via lead-lag cross-correlations ($t + k$ months) and contrasts GFC vs. Pandemic peaks. | Empirical Lead-Lag Correlation Curve + Grouped Peak Bars |
| **Resolution I** | **6** | **The Dual-Mandate Bullseye** — Maps all 299 months across four policy quadrants centered at $(4.5\%\text{ Unemp}, 2.0\%\text{ CPI})$ and traces the 2022–2026 disinflation path. | Adapted Chicago Fed Bullseye Quadrant Scatter & Trajectory |
| **Resolution II** | **7** | **The 25-Year High-Wire Act** — Visualizes the constant balancing act between inflation and employment across 299 months. | Custom High-Wire Synthesis Graphic & Mandate Breakdown |
| **Resolution III** | **8** | **Final Verdict & Framework Evaluation** — Evaluates compliance shifts across eras and answers Congress's core question. | 100% Stacked Era Compliance Scorecard |

---

## Key Empirical Findings

1. **Cycle-Wide Anchor, Not Shock Immunity:** Over 299 months (Oct 2001 – Sep 2026), both targets ($\text{CPI } 1.0\%\text{–}3.0\%$ **and** $\text{Unemployment } \le 4.5\%$) were met simultaneously in **21.4% of months (64/299)**—primarily during calm late-cycle expansions (2006–2007, 2017–2019, and mid-2024 to early 2026).
2. **Asymmetric Single-Mandate Prioritization:** In **50.8% of months (152/299)**, one mandate was satisfied while the other lagged—**112 months** met inflation only (slow post-GFC job recovery) and **40 months** met employment only (post-pandemic inflation surges).
3. **External Shocks Drive Dual Misses:** In **27.8% of months (83/299)**, severe exogenous shocks (the 2008 Global Financial Crisis and 2020 COVID-19 lockdowns) knocked both inflation and employment off target simultaneously.
4. **Transmission Lags Require Patience:** Lead-lag Pearson cross-correlations confirm a **12–24 month transmission window** before policy rate changes fully cool inflation, explaining why negative real rates ($-8.37\%$ in March 2022) preceded disinflation.
5. **Improved Full-Mandate Compliance Across Eras:** Simultaneous compliance more than doubled from **10.7%** in the 2001–2007 Pre-GFC era to **27.5%** in the 2020–2026 Pandemic & Tightening era.

---

## Data Sources & Methodology

All series span **October 2001 – September 2026** ($N = 299$ monthly observations) retrieved from the Federal Reserve Economic Data (FRED) portal and the U.S. Bureau of Labor Statistics (BLS):

* **Effective Federal Funds Rate (`FEDFUNDS`):** Board of Governors of the Federal Reserve System (monthly, %).
* **Consumer Price Index (`CPIAUCSL`):** U.S. Bureau of Labor Statistics (All Urban Consumers, converted to 12-month year-over-year % change).
* **Civilian Unemployment Rate (`UNRATE`):** U.S. Bureau of Labor Statistics (seasonally adjusted, %).
* **Recession Shading:** National Bureau of Economic Research (NBER) U.S. business cycle contraction dates.

### Derived Metrics & Compliance Definitions
* **Real Policy Stance:** $\text{Real Fed Funds}_t = \text{FEDFUNDS}_t - \text{CPI YoY}_t$
* **Inflation Target Deviation:** $\text{CPI Gap}_t = \text{CPI YoY}_t - 2.0\%$
* **Mandate Comfort Zone:** $\text{CPI YoY}_t \in [1.0\%, 3.0\%]$ **and** $\text{UNRATE}_t \le 4.5\%$

---

## Repository Structure

```text
bookish-tribble/
├── README.md        # Project documentation, methodology, and key findings
└── fed-v10.html     # Self-contained 8-slide interactive Plotly.js presentation
```

---

## Local Usage & Navigation

Because `fed-v10.html` embeds the full 299-month dataset and uses CDN-hosted **Plotly.js (`v2.35.2`)**, no build step or backend server is required:

1. Clone or download the repository:
   ```bash
   git clone https://github.com/lunarpointer/bookish-tribble.git
   cd bookish-tribble
   ```
2. Open `fed-v10.html` directly in any modern web browser (or serve locally with `python -m http.server 8000`).
3. Navigate slides using the **top navigation pills**, the **Previous / Next** buttons, or your keyboard's **Left (`←`) / Right (`→`) arrow keys**.

---

## Companion Materials

* **Slide Deck Companion:** `Federal_Reserve_Dual_Mandate_Story7.pptx` (static PowerPoint companion matching the 8-slide narrative arc).
