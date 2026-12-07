# Pawsy Pet Shop | Retail Business Intelligence

![Tableau](https://img.shields.io/badge/Tableau-Business%20Intelligence-1675B8) ![Project](https://img.shields.io/badge/Project-Academic%20Team-2563EB)

**Data Science & Business Analytics · DUE · December 2025**  
**Team:** 3 members | **My responsibility:** Data preparation and long-term & short-term seasonal analysis

## 01 — Business context
Pawsy is the pet retail business studied in our Data Visualization course. The project investigates declining sales and profitability, product portfolio imbalance, customer retention and seasonal demand. Our objective was to turn transaction records into interactive decision-support dashboards for management, marketing, merchandising and operations.

## 02 — Dataset and analytical workflow
| Data scope | Details |
|---|---:|
| Period | Jan 2022 – Dec 2024 |
| Orders (reported) | 1,691,168 |
| Customers | 129,104 |
| Product categories | 10 |
| SKUs | 58 |

**Workflow:** Business questions → prepare input data → define KPIs and dimensions → compare trends and segments → develop Tableau dashboards → interpret findings → recommend actions.

KPIs include revenue, profit, profit margin, order count, average order value (AOV), year-over-year and month-over-month comparisons, product sales velocity and customer lifetime value (CLV). Analysis is organized by time, product category, SKU and customer segment.

## 03 — Full team project: dashboard suite
| Analysis area | Business questions | Analytical approach |
|---|---|---|
| Executive overview | How healthy is the business? | Revenue/profit trends, top customers, segment and category contributions, orders versus customers |
| Product performance | Which products generate volume versus profit? | Category contribution, selling probability, growth, golden selling periods, SKU rankings, price segments and sales velocity |
| Customer insights | Which customers drive value and where is retention risk? | Segment performance, RFM, CLV, customer lifecycle and churn-risk exploration |
| Long-term seasonality (my work) | Which months and seasons drive demand? | Monthly trends, seasonal revenue by customer segment, category-by-month analysis and year comparisons |
| Short-term seasonality (my work) | Which days and hours should operations prioritize? | Weekday/hour heatmap, four-shift comparison, 24-hour trends, product mix and customer segments by shift |

## 04 — Team findings and proposed business actions
| Finding from the report | Recommendation |
|---|---|
| Revenue and profit fell approximately 30% YoY | Investigate demand, customer retention and product mix; monitor YoY performance |
| Essential food and litter account for 68% of revenue but around 31% of profit | Bundle essentials with higher-margin accessories; track attach rate and margin |
| Non-food products contribute approximately 20% of revenue and 40% of profit | Test higher-margin assortments and reduce slow-moving SKUs |
| A3 and B3 are key customer segments; A3 contributes VND 87B revenue | Prioritize retention and targeted offers for these segments |
| Many customers purchase only once per month | Test replenishment reminders, bundles and win-back campaigns |
| December and January account for nearly 40% of annual sales in the report | Prepare stock and campaign calendars ahead of peak demand; test low-season offers |

## 05 — My contribution: seasonal analysis
I participated in preparing the team's input data and was responsible for researching, analyzing and visualizing seasonality. My work connected historical demand patterns with actionable marketing and operational decisions.

### A. Long-term seasonality
**Question:** How should Pawsy prepare stock and promotions across months, seasons and years?

[![Original Tableau long-term dashboard](https://htram256.github.io/pawsy-seasonal-long.png)](https://htram256.github.io/pawsy-seasonal-long.png)

- Compared monthly revenue patterns across 2022–2024 and identified recurring peaks and troughs.
- Examined seasonal revenue by customer segment and monthly revenue by product category.
- Compared category performance across years to distinguish core demand from smaller discretionary categories.
- Found strong year-end and pre-Tet demand, with lower sales around April–May; discretionary products show pronounced Q4 growth.
- Recommended pre-peak replenishment of essentials, seasonal bundles for accessories and low-season retention experiments.

### B. Short-term seasonality
**Question:** When should Pawsy schedule staff, prepare stock and test time-based promotions?

[![Original Tableau short-term dashboard](https://htram256.github.io/pawsy-seasonal-short.png)](https://htram256.github.io/pawsy-seasonal-short.png)

- Built weekday-by-hour order-density heatmaps, four-shift comparisons, weekday/weekend hourly trends, product mix and segment-by-shift visualizations.
- Compared order volume, revenue and AOV to distinguish traffic-driven sales from basket-size changes.
- Identified evenings (19:00–22:00) and weekends as peak periods; evening-shift revenue was nearly twice morning-shift revenue.
- Recommended allocating more staff and checkout capacity to peak hours, preparing essential inventory, and testing evening flash sales and bundles. Use weekday mornings for back-office work or controlled off-peak promotions.

## 06 — Deliverables and limitations
- Original Tableau dashboard screenshots for my seasonal analysis (above; click to enlarge).
- Full team business analysis summarized from the academic report, including overview, products, customers and seasonality.
- Recommendations are proposals, not measured post-implementation results. The analysis is descriptive; observed patterns do not establish causal effects.
- Raw transaction data and original workbook are not currently published here.

**Course:** Data Visualization | **Team attribution:** Product and customer work was completed by teammates; my individual work is explicitly identified above.

[← Back to my portfolio](https://htram256.github.io/)
