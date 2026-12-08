<div align="center">

# Christmas Gift Sales Analysis | Multi-Platform BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat&logo=looker&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/ajitjha01/christmas-gift-sales-india-2025)
![Status](https://img.shields.io/badge/Season-2025%20Complete-success)

**Data Sourcing → Validation → Data Preparation → KPI Modelling → Visualization → Insights**

</div>

An end-to-end retail analytics project on **Christmas-season gift purchases across eight Indian cities**. The same analysis was built in **Microsoft Power BI**, **Tableau** and **Google Looker Studio**. It covers when customers buy, what they buy, who they buy for, where demand is concentrated, and how discounts and services such as gift wrapping affect order value.

> **One dataset · Three BI tools · 1,500 orders · ₹2.99M revenue · 15+ business insights**

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Live Dashboards](#3-live-dashboards)
4. [Dataset](#4-dataset)
5. [Project Workflow](#5-project-workflow)
6. [KPI Definitions](#6-kpi-definitions)
7. [Dashboard Design](#7-dashboard-design)
8. [Key Insights](#8-key-insights)
9. [Business Recommendations](#9-business-recommendations)
10. [Tools and Skills Demonstrated](#10-tools-and-skills-demonstrated)
11. [Repository Structure](#11-repository-structure)
12. [How to Use](#12-how-to-use)
13. [Limitations](#13-limitations)
14. [Future Enhancements](#14-future-enhancements)
15. [Author](#15-author)

---

## 1. Project Overview

### Executive Summary

| Total Sales | Total Orders | Units Sold | Avg Order Value | Gift Wrap Rate | Avg Rating |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **₹2.99M** | **1,500** | **2,705** | **₹1,990** | **63.9%** | **4.31 / 5** |

**Five things decision-makers should know**
1. **Demand is concentrated in one week.** 16–22 December brings in **51.4%** of seasonal revenue.
2. **Children are the core customer segment.** Gifts for kids make up **36.8%** of revenue.
3. **Revenue depends on a few premium products.** Items priced ₹2,000 or more are **15.5% of orders but 37.2% of revenue**.
4. **Deep discounts do not grow the basket.** Orders with 15–20% off have a **20–22% lower order value** than orders with no discount, and customers do not buy more units.
5. **Gift wrapping is a mainstream service.** Close to **2 in 3** orders include it, so it can be offered as a paid add-on.

---

## 2. Business Problem and Objectives

### Problem Statement
Gift retailers make a large part of their annual revenue in a short holiday window. Without clear insight into **timing, product mix, customer segments, regional demand and promotion effectiveness**, businesses risk running out of stock in the peak week, discounting too much, and spending marketing budget in the wrong places.

### Objectives
| # | Business Question | Analysis Area |
|---|---|---|
| 1 | When do customers buy, and when is the peak? | Seasonality |
| 2 | Which categories and products drive revenue? | Product performance |
| 3 | Who are customers buying gifts for? | Customer segmentation |
| 4 | Which cities perform best, and on what metric? | Regional analysis |
| 5 | Do discounts increase order value? | Promotion effectiveness |
| 6 | How popular are value-added services like gift wrapping? | Service adoption |

---

## 3. Live Dashboards

| Platform | Access |
|---|---|
| Tableau Public | [View Interactive Dashboard](https://public.tableau.com/app/profile/ajit.jha/viz/ChristmasGiftSalesDashboard/Dashboard1) · [Workbook `.twb`](2025/Dashboard/Christmas%20Gift%20Sales%20Dashboard.twb) |
| Looker Studio | [View Interactive Dashboard](https://datastudio.google.com/s/gpO4v6dLrNk) |
| Power BI | [Download `.pbix`](2025/Dashboard/Christmas%20Gift%20Sales%20Dashboard.pbix) |
| Dataset | [Kaggle: Christmas Gift Sales India 2025](https://www.kaggle.com/datasets/ajitjha01/christmas-gift-sales-india-2025) |

<details open>
<summary><b>Power BI</b></summary>

![Power BI Dashboard](2025/Screenshots/powerbi_dashboard.jpg)
</details>

<details>
<summary><b>Tableau</b> (click to expand)</summary>

![Tableau Dashboard](2025/Screenshots/tableau_dashboard.jpg)
</details>

<details>
<summary><b>Looker Studio</b> (click to expand)</summary>

![Looker Studio Dashboard](2025/Screenshots/looker_dashboard.jpg)
</details>

---

## 4. Dataset

| Attribute | Detail |
|---|---|
| Source | [Kaggle: Christmas Gift Sales India 2025](https://www.kaggle.com/datasets/ajitjha01/christmas-gift-sales-india-2025) |
| File | [`christmas_gift_sales.csv`](2025/data/christmas_gift_sales.csv) |
| Records | 1,500 orders (one row per order) |
| Fields | 16 (10 categorical, 5 numeric, 1 date) |
| Period | 1–24 December 2025 |
| Coverage | 8 cities · 7 categories · 28 products · 5 recipient segments |
| Currency | Indian Rupee (INR) |
| Data Quality | 0 missing values · 0 duplicate Order IDs |
| License | CC0: Public Domain |

<details>
<summary><b>Data Dictionary</b> (click to expand)</summary>

| Field | Type | Description |
|---|---|---|
| OrderID | Text | Unique order identifier |
| OrderDate | Date | Date of purchase |
| City | Text | Delhi, Mumbai, Bengaluru, Chennai, Kolkata, Hyderabad, Pune, Goa |
| AgeGroup | Text | 18-25, 26-35, 36-45, 46-60, 60+ |
| Gender | Text | Male, Female |
| Recipient | Text | Kids, Family, Friends, Partner, Colleagues |
| GiftCategory | Text | Toys, Electronics, Chocolates & Sweets, Clothing, Home Decor, Books & Stationery, Personalized |
| GiftItem | Text | 28 products (four per category) |
| Quantity | Integer | Units purchased (1–5) |
| UnitPrice | Integer | Price per unit (INR) |
| DiscountPct | Integer | Discount applied: 0, 5, 10, 15 or 20% |
| TotalAmount | Integer | Net order value = Quantity × UnitPrice × (1 − DiscountPct/100) |
| Channel | Text | Online, Store |
| PaymentMode | Text | UPI, Card, Cash, COD |
| GiftWrap | Text | Yes, No |
| Rating | Integer | Customer rating (3–5) |

</details>

---

## 5. Project Workflow

```mermaid
flowchart LR
    A["1. Business<br/>Understanding"] --> B["2. Data<br/>Sourcing"]
    B --> C["3. Data Profiling<br/>& Validation"]
    C --> D["4. Data Preparation<br/>(Power Query)"]
    D --> E["5. KPI & Measure<br/>Development"]
    E --> F["6. Dashboard<br/>Wireframing"]
    F --> G["7. Build in<br/>Power BI"]
    G --> H["8. Rebuild in<br/>Tableau & Looker"]
    H --> I["9. Cross-Tool<br/>Reconciliation"]
    I --> J["10. Insights &<br/>Recommendations"]
    J --> K["11. Publish &<br/>Document"]
```

### Phase-by-Phase Breakdown

| Phase | Activities | Output |
|---|---|---|
| **1. Business Understanding** | Defined the problem statement, six business questions and the KPIs needed to answer them | Objectives and KPI list |
| **2. Data Sourcing** | Downloaded the Christmas Gift Sales India 2025 dataset (1,500 orders, 16 fields) from Kaggle | `data/christmas_gift_sales.csv` |
| **3. Data Profiling & Validation** | Checked row counts, data types, value ranges, missing values and duplicate Order IDs. Verified that `TotalAmount = Quantity × UnitPrice × (1 − Discount)` | Clean, validated dataset |
| **4. Data Preparation** | Set data types in Power Query (date, whole number, text) and used the date hierarchy for daily trends. Confirmed revenue columns use **Sum** and not **Count** | Analysis-ready model |
| **5. KPI Development** | Built 6 measures in DAX: Total Sales, Total Orders, Units Sold, AOV, Gift Wrap Orders and Gift Wrap %. Built the same logic as calculated fields in Tableau and Looker Studio | [`Measures_and_Formulas.md`](2025/Docs/Measures_and_Formulas.md) |
| **6. Dashboard Wireframing** | Designed a one-page layout and cut a first draft of 8 visuals down to 5 core visuals to make the page easier to read | Layout blueprint |
| **7. Build in Power BI** | Created KPI cards, line/area, bar and donut charts. Added slicers and cross-filtering, and applied consistent formatting (₹, thousands, sorted bars) | Power BI dashboard |
| **8. Rebuild in Tableau & Looker** | Rebuilt the same layout and KPIs in Tableau Public and Looker Studio | 2 published dashboards |
| **9. Cross-Tool Reconciliation** | Compared every KPI and chart total across the three tools and Excel. Found and fixed filter-scope and aggregation errors | Matching numbers in every tool |
| **10. Insights & Recommendations** | Analysed segments beyond the dashboard (discounts, AOV, premium mix, city efficiency) and turned the findings into actions | Sections 8–9 and [`Insights_2025.md`](2025/Docs/Insights_2025.md) |
| **11. Publish & Document** | Published to Tableau Public and Looker Studio, released the dataset on Kaggle, and documented everything on GitHub | This repository |

---

## 6. KPI Definitions

| KPI | Business Definition | Power BI (DAX) |
|---|---|---|
| Total Sales | Net revenue after discounts | `SUM(GiftSales[TotalAmount])` |
| Total Orders | Number of transactions | `COUNTROWS(GiftSales)` |
| Units Sold | Total gift units sold | `SUM(GiftSales[Quantity])` |
| Avg Order Value | Revenue per transaction | `DIVIDE([Total Sales], [Total Orders], 0)` |
| Gift Wrap Orders | Orders with gift wrapping | `CALCULATE(COUNTROWS(GiftSales), GiftSales[GiftWrap] = "Yes")` |
| Gift Wrap % | Share of orders with gift wrapping | `DIVIDE([Gift Wrap Orders], [Total Orders], 0)` |

Equivalent formulas for Tableau, Looker Studio and Excel: [`Measures_and_Formulas.md`](2025/Docs/Measures_and_Formulas.md)

---

## 7. Dashboard Design

| Zone | Visual | Chart Type | Business Question |
|---|---|---|---|
| Header | City, Gift Category | Slicers | Filter to any market or category |
| Row 1 | Five headline KPIs | Cards | How did the season perform? |
| Row 2 | Daily Sales Trend | Area / Line | When is demand highest? |
| Row 2 | Sales by Gift Category | Horizontal Bar | Which categories drive revenue? |
| Row 3 | Top 10 Gift Items | Horizontal Bar | Which products sell best? |
| Row 3 | Gifts for Recipient | Donut | Who are customers buying for? |
| Row 3 | City-wise Sales | Horizontal Bar | Which markets lead? |

**Design principles**
- **Overview first, then detail:** KPIs at the top, then the trend, then the breakdowns.
- **Five core visuals** so the page stays uncluttered.
- **Bars sorted in descending order**, so the ranking is clear at a glance.
- **Cross-filtering:** clicking any bar or donut slice filters the whole page.
- **The same layout in all three tools**, so the dashboards can be compared directly.

---

## 8. Key Insights

### 8.1 Seasonality: a one-week revenue window
| Period | Revenue | Share of Season |
|---|---|---|
| 1–8 Dec | ₹0.38M | 12.9% |
| 9–15 Dec | ₹0.93M | 31.1% |
| **16–22 Dec** | **₹1.53M** | **51.4%** |
| 23–24 Dec | ₹0.14M | 4.7% |

- Sales on the **peak day, 20 December (₹2.63 Lakh)**, are about **45× the first day** (₹5,855).
- The average daily revenue during the peak week (**₹2.19 Lakh**) is **1.8× the season average** (₹1.24 Lakh).
- The first 12 days bring in only **29.4%** of revenue, so most customers shop late.
- Revenue drops by **54%** on 23 December. Customers finish gift shopping two to three days before Christmas.

> **Business impact:** Inventory, staffing and ad budgets must be in place by mid-December. Stock-outs in the peak week put about half of the season's revenue at risk.

### 8.2 Category Performance: value vs. volume
| Category | Revenue | Share | Orders | Avg Order Value | Avg Rating |
|---|---|---|---|---|---|
| Toys | ₹786,790 | 26.4% | 248 | ₹3,173 | 4.26 |
| Electronics | ₹771,234 | 25.8% | 193 | **₹3,996** | 4.19 |
| Chocolates & Sweets | ₹390,518 | 13.1% | **277** | ₹1,410 | 4.33 |
| Home Decor | ₹390,138 | 13.1% | 232 | ₹1,682 | **4.38** |
| Clothing | ₹303,147 | 10.2% | 202 | ₹1,501 | 4.36 |
| Personalized | ₹196,328 | 6.6% | 218 | ₹901 | 4.34 |
| Books & Stationery | ₹147,469 | 4.9% | 130 | ₹1,134 | 4.27 |

- **Toys and Electronics bring in 52.2% of revenue** from only 29.4% of orders. These are the value drivers.
- **Chocolates & Sweets has the most orders (277)** but a below-average ticket size. It is the volume driver.
- **Electronics has the highest AOV (₹3,996) but the lowest rating (4.19).** This is a satisfaction gap worth looking into.
- **Home Decor has the highest rating (4.38)**, which suggests strong customer fit.

### 8.3 Product Concentration
| Rank | Product | Revenue | Share |
|---|---|---|---|
| 1 | Lego Set | ₹376,668 | 12.6% |
| 2 | Smart Watch | ₹297,934 | 10.0% |
| 3 | Bluetooth Speaker | ₹233,651 | 7.8% |
| 4 | Christmas Tree | ₹203,511 | 6.8% |
| 5 | Remote Car | ₹166,158 | 5.6% |

- The **top 5 products (18% of the range) bring in 42.8% of revenue.**
- The **bottom 10 products (36% of the range) bring in only 11.7%.** Novel, Diary & Pen Set and Santa Cap Set are the weakest.
- **Premium items (unit price ₹2,000 or more)** are **15.5% of orders but 37.2% of revenue**.

### 8.4 Customer Segments: who the gifts are for
| Recipient | Revenue | Share | Avg Order Value | Top Category | Gift Wrap % |
|---|---|---|---|---|---|
| Kids | ₹1,098,413 | 36.8% | **₹2,137** | Toys | 65.2% |
| Family | ₹651,442 | 21.8% | ₹1,986 | Electronics | 62.5% |
| Friends | ₹519,104 | 17.4% | ₹1,937 | Electronics | 64.9% |
| Partner | ₹455,827 | 15.3% | ₹1,816 | Electronics | 60.2% |
| Colleagues | ₹260,838 | 8.7% | ₹1,877 | Electronics | **67.6%** |

- **Kids are the largest and highest-spending segment**, with the highest AOV at ₹2,137.
- **Electronics is the top category for every adult segment.** Toys lead only for kids.
- **Gifts for colleagues are wrapped most often (67.6%)**, which fits corporate and office gifting.

### 8.5 Demographics
| Age Group | Revenue | Share | Avg Order Value | Top Category |
|---|---|---|---|---|
| 18-25 | ₹638,866 | 21.4% | ₹1,924 | Electronics |
| **26-35** | **₹1,003,813** | **33.6%** | ₹1,984 | Toys |
| 36-45 | ₹698,192 | 23.4% | ₹2,036 | Toys |
| 46-60 | ₹456,296 | 15.3% | **₹2,055** | Electronics |
| 60+ | ₹188,457 | 6.3% | ₹1,943 | Toys |

- **The 26–35 age group is the largest segment (one-third of revenue)** and buys mostly toys, which fits young parents.
- **The 46–60 group has the highest AOV**, even though there are fewer buyers.
- **Spending by gender is almost equal** (Male 51% · Female 49%), so campaigns can target both equally.

### 8.6 Regional Performance: volume vs. ticket size
| City | Revenue | Share | Orders | Avg Order Value | Top Category |
|---|---|---|---|---|---|
| Delhi | ₹572,075 | 19.2% | 269 | ₹2,127 | Electronics |
| Mumbai | ₹506,122 | 17.0% | 264 | ₹1,917 | Toys |
| Bengaluru | ₹420,680 | 14.1% | 216 | ₹1,948 | Toys |
| Chennai | ₹405,269 | 13.6% | 189 | **₹2,144** | Toys |
| Kolkata | ₹306,410 | 10.3% | 144 | ₹2,128 | Toys |
| Hyderabad | ₹294,080 | 9.8% | 146 | ₹2,014 | Toys |
| Goa | ₹247,064 | 8.3% | 146 | ₹1,692 | Electronics |
| Pune | ₹233,924 | 7.8% | 126 | ₹1,857 | Toys |

- **Delhi leads on both volume and value**, contributing 19.2% of revenue.
- **Mumbai has almost the same number of orders as Delhi but a 10% lower AOV.** There is room to upsell.
- **Chennai has the highest AOV (₹2,144)**, even though it ranks 4th in revenue.
- **Goa has the lowest AOV (₹1,692).** It has the same order count as Hyderabad but smaller baskets.

### 8.7 Promotion Effectiveness: discounts vs. order value
| Discount | Orders | Avg Order Value | Avg Units / Order |
|---|---|---|---|
| 0% | 486 | ₹2,155 | 1.83 |
| 5% | 262 | **₹2,268** | 1.84 |
| 10% | 261 | ₹1,952 | 1.84 |
| 15% | 250 | ₹1,674 | 1.68 |
| 20% | 241 | ₹1,727 | 1.79 |

- **67.6% of orders were discounted**, which cost **₹2.66 Lakh (8.2% of gross sales)**.
- **Small discounts (5%) gave the highest AOV.** Deep discounts (15–20%) gave a **20–22% lower AOV** and **did not increase units per order**.
- **Conclusion:** deep discounts are cutting margin without making baskets bigger.

### 8.8 Channel, Payment and Basket Behaviour
| Dimension | Finding |
|---|---|
| Channel | **Online brings in 62.4% of revenue.** AOV is almost the same in both channels (Online ₹1,973 · Store ₹2,020) |
| Payment | **UPI is used in 47.8% of orders**, both online and in store. Cash orders have the highest AOV (₹2,279) |
| Basket size | **45.5% of orders contain 2 or more units** and bring in **70.2% of revenue** |
| Gift Wrap | 63.9% overall, the same in both channels (Online 63.7% · Store 64.4%) |
| Satisfaction | **83.9% of ratings are 4 or 5 stars.** Average 4.31 / 5 |

---

## 9. Business Recommendations

| # | Recommendation | Evidence | Expected Impact |
|---|---|---|---|
| 1 | **Have inventory in place by 10 December** and put 60%+ of the marketing budget into 12–22 December | 51.4% of revenue comes in a single week | Fewer peak-week stock-outs |
| 2 | **Replace flat 15–20% discounts with 5–10% offers** or bundle deals | Deep discounts give a 20–22% lower AOV with no increase in units | Recover part of the ₹2.66 Lakh discount spend |
| 3 | **Prioritise children's products and premium items** in displays and campaigns | Kids = 36.8% of revenue; premium items = 37.2% of revenue | Higher revenue per campaign |
| 4 | **Bundle high-volume, low-value items** (sweets, hampers) with premium gifts | Chocolates & Sweets has the most orders but a low AOV | Higher AOV |
| 5 | **Launch a paid premium gift-wrap option** and a **corporate gifting package** | 63.9% wrap adoption; 67.6% for colleagues | A new revenue stream |
| 6 | **Investigate Electronics satisfaction** (product quality, delivery, returns) | Highest AOV but lowest rating (4.19) | Protects the top revenue category |
| 7 | **Run upsell campaigns in Mumbai and Goa**, and use Chennai's high-AOV customers for premium launches | Mumbai AOV is 10% below Delhi; Goa has the lowest AOV | Better city-level ticket size |
| 8 | **Review the bottom 10 products** for replacement or bundling | Bottom 10 = only 11.7% of revenue | A leaner, more profitable range |
| 9 | **Promote UPI and online checkout**, for example with UPI cashback | 62% online revenue; 48% UPI usage | Smoother, faster checkout |

---

## 10. Tools and Skills Demonstrated

| Category | Tools / Skills |
|---|---|
| BI & Visualisation | Power BI Desktop, Tableau Public, Google Looker Studio |
| Data Preparation | Power Query, data type handling, date hierarchies |
| Calculations | DAX measures (`CALCULATE`, `DIVIDE`, `COUNTROWS`), Tableau & Looker calculated fields |
| Validation | Excel (`SUM`, `COUNTIF`), cross-tool reconciliation |
| Analytics | KPI design, segmentation, seasonality, promotion analysis, Pareto analysis |
| Communication | Dashboard storytelling, business recommendations, technical documentation |

---

## 11. Repository Structure

```
christmas-gift-sales-dashboard/
│
├── README.md                                   Project documentation
├── LICENSE                                     MIT License
│
├── 2025/                                       Season 2025 (complete)
│   │
│   ├── data/
│   │   └── christmas_gift_sales.csv            Source dataset (Kaggle)
│   │
│   ├── Dashboard/
│   │   ├── Christmas Gift Sales Dashboard.pbix Power BI report
│   │   └── Christmas Gift Sales Dashboard.twb  Tableau workbook
│   │
│   ├── Docs/
│   │   ├── Measures_and_Formulas.md            DAX, Tableau, Looker & Excel formulas
│   │   └── Insights_2025.md                    Detailed analysis tables
│   │
│   └── Screenshots/
│       ├── powerbi_dashboard.jpg
│       ├── tableau_dashboard.jpg
│       └── looker_dashboard.jpg
│
└── 2026/                                       Next season (coming soon)
```

Each holiday season is stored in its own year folder with the same sub-folders, so results can be compared year over year.

| Folder | Contents |
|---|---|
| [`2025/data`](2025/data) | Raw dataset used by all three dashboards |
| [`2025/Dashboard`](2025/Dashboard) | Power BI and Tableau source files |
| [`2025/Docs`](2025/Docs) | Formula reference and detailed insights |
| [`2025/Screenshots`](2025/Screenshots) | Dashboard previews used in this README |

---

## 12. How to Use

**1. Clone the repository**
```bash
git clone https://github.com/Ajitjha3095/christmas-gift-sales-dashboard.git
cd christmas-gift-sales-dashboard
```

**2. Get the data:** use [`christmas_gift_sales.csv`](2025/data/christmas_gift_sales.csv), or download it from [Kaggle](https://www.kaggle.com/datasets/ajitjha01/christmas-gift-sales-india-2025).

**3. Open the dashboards**
| Tool | Steps |
|---|---|
| Power BI | Open `2025/Dashboard/Christmas Gift Sales Dashboard.pbix` in Power BI Desktop. If prompted, point the data source to `2025/data/christmas_gift_sales.csv` |
| Tableau | Open the [live dashboard](https://public.tableau.com/app/profile/ajit.jha/viz/ChristmasGiftSalesDashboard/Dashboard1), or open `2025/Dashboard/Christmas Gift Sales Dashboard.twb` in Tableau Desktop/Public and reconnect it to the CSV |
| Looker Studio | Open the [live dashboard](https://datastudio.google.com/s/gpO4v6dLrNk), then use **Make a copy** to edit it with your own data source |

---

## 13. Limitations

- The dataset is a simulated retail dataset (as noted on its Kaggle page), so the findings show the analytical approach rather than actual market figures.
- It covers a **single season**, so year-over-year comparison is not possible yet.
- There is **no cost or margin data**, so profitability cannot be measured. The discount impact is assessed on revenue only.
- There are **no customer IDs**, so retention, repeat purchase and cohort analysis are out of scope.
- The 23–24 December dip may partly reflect delivery cut-offs, which the data does not capture.

---

## 14. Future Enhancements

- [ ] Add the **2026 season** and year-over-year measures (`SAMEPERIODLASTYEAR`)
- [ ] Add a dedicated **Date table** for advanced time intelligence
- [ ] Add **cost and margin** fields to measure discount profitability
- [ ] Add a **sales forecast** for the next season using Power BI's forecasting feature
- [ ] Add a **map visual** for geographic analysis
- [ ] Publish to the **Power BI Service** with scheduled refresh

---

## 15. Author

**Ajit Jha**
Analytics Professional | Business Intelligence & Data Analytics

`Data Analytics` • `Business Intelligence` • `SQL` • `Python` • `pandas` • `Power BI` • `DAX` • `Tableau` • `Looker Studio` • `Excel` • `Data Visualization`

| Platform | Link |
|---|---|
| LinkedIn | [linkedin.com/in/ajitjha01](https://www.linkedin.com/in/ajitjha01) |
| GitHub | [github.com/Ajitjha3095](https://github.com/Ajitjha3095) |
| Tableau Public | [public.tableau.com/app/profile/ajit.jha](https://public.tableau.com/app/profile/ajit.jha) |
| Kaggle | [kaggle.com/ajitjha01](https://www.kaggle.com/ajitjha01) |

If you find this project useful, feel free to explore the dashboards, the KPI model and the insights, and consider giving the repository a star.

---

<sub>Code and documentation licensed under the MIT License. Dataset: <a href="https://www.kaggle.com/datasets/ajitjha01/christmas-gift-sales-india-2025">Kaggle</a> (CC0: Public Domain).</sub>
