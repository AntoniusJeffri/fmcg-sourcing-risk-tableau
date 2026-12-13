# FMCG Sourcing Risk Analysis: Climate Change and Indonesia's Food Supply Chain (Tableau)

> A Tableau data story that tells an FMCG procurement team which Indonesian provinces are safe to source
> raw food materials from, which need a buffer stock, and when to lock prices before local food prices rise.

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-View%20the%20story-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/FinalProjectTableuT/Story2)
![Tableau](https://img.shields.io/badge/Tableau-Desktop-1F77B4)
![Method](https://img.shields.io/badge/Method-CRISP--DM-2E7D32)

A panel dataset of **850 rows (34 provinces × 25 years, 2000–2024) and 41 variables** on climate, farming,
environment and the farm economy is explored in Tableau and turned into a 17-point data story. The story
moves from the problem (climate is pushing up crop failure) to two composite indices built as calculated
fields (**ISSB** for supply sustainability and **IRGSC** for climate risk), a four-quadrant sourcing matrix,
and a price forecast that sets the timing for contract farming and price-lock deals.

![Climate impact and crop failure dashboard](assets/01_climate_impact.png)

## My contribution

data cleaning and preparation, the ISSB / IRGSC composite indices and other
calculated fields, the forecast, the worksheets and dashboards, the 17-point Tableau Story, and the
analysis, findings and business recommendations.

## Highlights

- **25 years of climate pressure in one view.** From 2000 to 2024 the national average temperature rose
  from 27.1 °C to 28.0 °C, annual rainfall fell 21.7% (2,176 → 1,704 mm), extreme events per province
  rose from 1.95 to 4.90 a year, and crop failure rose from 6.0% to 14.6%.
- **Two composite indices as calculated fields.** IRGSC weights flood risk, drought risk, extreme-event
  frequency and crop failure. ISSB measures how well yield holds up against those shocks. Together they
  place every province in a **red / caution / warning / green** sourcing zone
  ([`calculations/calculated_fields.txt`](calculations/calculated_fields.txt)).
- **Rules that turn scores into actions.** Calculated fields map each province to *Priority sourcing*,
  *Sourcing + buffer stock*, *Backup supplier* or *Avoid*, and suggest a buffer stock of 0–3 months.
- **Forecast for timing.** Tableau's exponential smoothing projects the local food price index and a
  supply-risk score five years ahead, which sets the deadline for price-lock contracts.
- **Built as a story, not a single dashboard.** 17 story points in six acts: context, analytical
  questions, data preparation, insight dashboards, interactive demos, recommendation.

## Analysis flow

```mermaid
flowchart LR
    D[Panel dataset<br/>850 rows × 41 columns] --> C[Data cleaning<br/>locale fix, types, outlier check]
    C --> F[Calculated fields<br/>ISSB, IRGSC, risk zones]
    F --> W[Worksheets<br/>maps, matrix, rankings, trends]
    W --> DB[Dashboards<br/>with action filters]
    W --> FC[Forecast<br/>exponential smoothing]
    DB & FC --> S[Tableau Story<br/>17 story points]
    S --> R[Recommendation<br/>contract farming + price lock]
```

## Analytical questions

| # | Question | Where it is answered |
|---|---|---|
| AQ1 | How have rainfall, temperature and extreme events affected farm output over 25 years? | Climate trend and yield correlation |
| AQ2 | Which provinces are most at risk of crop failure? | Crop-failure ranking and risk map |
| AQ3 | Which climate factor hurts yield the most? | Temperature anomaly vs. yield scatter |
| AQ4 | Which provinces are the safest long-term sourcing bases? | ISSB × IRGSC matrix and sourcing ranking |
| AQ5 | When should a buyer lock prices before local food prices rise? | Price-index and supply-risk forecasts |

## Composite indices

| Field | Formula (simplified) | Used in |
|---|---|---|
| `IRGSC` (Integrated Risk & Growth Sourcing Compass) | 0.3·flood risk + 0.3·drought risk + 0.2·extreme events + 0.2·crop failure % | Y axis of the sourcing matrix, buffer-stock rule |
| `ISSB` (Integrated Supply-chain Sustainability Balance) | yield (t/ha) ÷ (temperature anomaly + extreme events + crop failure %) | X axis of the sourcing matrix |
| `ISSB_Row` | 0.4·food security index + 0.2·irrigation % + 0.2·(100 − crop failure %) + 0.2·(100 − extreme events) | Sourcing-priority ranking |
| `Prediksi_Risiko_Supply_FMCG_Row` | 0.6·IRGSC_Row + 0.4·(100 − ISSB_Row) | Supply-risk forecast and map |

The full Tableau formulas, including the zone and recommendation rules, are in
[`calculations/calculated_fields.txt`](calculations/calculated_fields.txt).

## Dashboards

**Sourcing matrix (ISSB vs IRGSC).** Each dot is a province, and the reference lines are the averages.
Top-left is the red zone (high risk, low resilience); bottom-right is the green zone (priority sourcing).

![ISSB vs IRGSC sourcing matrix](assets/02_sourcing_matrix.png)

**Investment priority and price forecast.** Yield vs. crop failure, coloured by each region's main
barrier to sustainable farming, above the local food price index and drought risk with a forecast band.

![Investment priority matrix and price forecast](assets/03_investment_forecast.png)

**Five-year supply-risk forecast.** Projected supply-risk score, a risk map, the sourcing-priority
ranking and the highest-risk provinces, linked by action filters.

![Supply risk forecast dashboard](assets/04_supply_risk_forecast.png)

## Story points

![Story point: problem context](assets/05_story_problem_context.png)

![Story point: the climate adaptation paradox](assets/06_story_adaptation_paradox.png)

![Story point: predictive timing](assets/07_story_predictive_timing.png)

## Findings

- **Crop failure more than doubled.** The national average went from 6.0% in 2000 to 14.6% in 2024,
  so by the end of the period about 1 in 7 hectares planted was at risk.
- **Temperature anomaly is the clearest driver.** In the correlation view, provinces with a larger
  temperature anomaly have lower average yields.
- **Highest crop-failure exposure:** Kepulauan Riau (11.5%), Sulawesi Tengah (10.9%), Papua (10.8%)
  and Nusa Tenggara Timur (10.7%), averaged over 2000–2024.
- **Sourcing zones.** In the ISSB × IRGSC matrix, Nusa Tenggara Barat, Sumatera Utara and Sumatera Barat
  fall in the red zone, while Kalimantan Tengah, Sulawesi Selatan, Maluku Utara and Gorontalo fall in the
  green zone. Java provinces lead the `ISSB_Row` sourcing-priority ranking, with Jawa Barat first.
- **Climate adaptation paradox.** Some disaster-hit regions (for example NTB and Jawa Tengah) adopt
  sustainable practices faster than "safe" regions. That makes them candidates for green contract
  farming, not regions to avoid.
- **Timing.** The local food price index rose from about 100 to 121 over the period, and the forecast
  keeps it climbing. The recommendation is to sign contract-farming and price-lock agreements in 2026,
  ahead of the price spike the story projects around 2028.

## Repository layout

```
calculations/   Tableau calculated fields (ISSB, IRGSC, risk zones, sourcing rules)
assets/         dashboard and story-point screenshots
```

The packaged workbook (`.twbx`) and the CSV dataset are **not** published here. The interactive story
is on [Tableau Public](https://public.tableau.com/views/FinalProjectTableuT/Story2).

## Limitations

- The dataset is a compiled provincial panel. Row-level sources are not documented, so the findings
  illustrate the method rather than official statistics.
- `ISSB` (ratio) in the matrix and `ISSB_Row` (weighted score) in the ranking are two different
  formulas, so a province can rank differently in the two views.
- The ranking bars sum the row-level score across all 25 years rather than averaging it.
- The forecasts use Tableau's built-in exponential smoothing, with no external validation.

## Context

Final project for the Data Visualization course, Information Systems Study Program, Universitas
Multimedia Nusantara (2026). Built with Tableau Desktop and published to Tableau Public.
