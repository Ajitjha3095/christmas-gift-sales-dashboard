# 🧮 Measures & Formulas: 2025

Same KPIs in all three tools. Table name in Power BI: `GiftSales`.

## KPI definitions
| KPI | Meaning | 2025 Value |
|---|---|---|
| Total Sales | Sum of TotalAmount | ₹2,985,624 |
| Total Orders | Number of orders (rows) | 1,500 |
| Gifts Sold | Sum of Quantity | 2,705 |
| Avg Order Value | Total Sales ÷ Total Orders | ₹1,990.42 |
| Gift Wrap % | Orders with GiftWrap = "Yes" ÷ Total Orders | 63.93% (959 / 1,500) |

---

## 🟨 Power BI (DAX)
```DAX
Total Sales = SUM(GiftSales[TotalAmount])

Total Orders = COUNTROWS(GiftSales)

Gifts Sold = SUM(GiftSales[Quantity])

Avg Order Value = DIVIDE([Total Sales], [Total Orders], 0)

Gift Wrap Orders =
CALCULATE(
    COUNTROWS(GiftSales),
    GiftSales[GiftWrap] = "Yes"
)

Gift Wrap % = DIVIDE([Gift Wrap Orders], [Total Orders], 0)
```
**Format tips**
- `Gift Wrap %`: Measure tools → Format → **Percentage**, 1–2 decimals (do **not** multiply by 100 in the formula).
- Trend chart: X-axis = `OrderDate` (Day), Y-axis = `Total Sales` (must be **Sum**, not Count).
- Display units → **Thousands** on both data labels and Y-axis.

---

## 📊 Tableau (Calculated Fields)
```
Total Sales      : SUM([TotalAmount])
Total Orders     : COUNTD([OrderID])
Gifts Sold       : SUM([Quantity])
Avg Order Value  : SUM([TotalAmount]) / COUNTD([OrderID])
Gift Wrap %      : SUM(IF [GiftWrap] = "Yes" THEN 1 ELSE 0 END) / COUNTD([OrderID])
```
**Tip:** The **Top 10** filter on GiftItem must be applied to **Only This Worksheet**. If it is applied to all worksheets, the City and other charts show only Top 10 item sales.

---

## 📈 Looker Studio (Calculated Fields)
```
Total Sales      : SUM(TotalAmount)
Total Orders     : COUNT_DISTINCT(OrderID)
Gifts Sold       : SUM(Quantity)
Avg Order Value  : SUM(TotalAmount) / COUNT_DISTINCT(OrderID)
Gift Wrap %      : SUM(CASE WHEN GiftWrap = "Yes" THEN 1 ELSE 0 END) / COUNT_DISTINCT(OrderID)
```
Set the type of `Gift Wrap %` to **Numeric → Percent**.

---

## 📗 Excel (for cross-checking)
```excel
Total Sales     : =SUM(L2:L1501)
Total Orders    : =COUNTA(A2:A1501)
Gifts Sold      : =SUM(I2:I1501)
Avg Order Value : =SUM(L2:L1501)/COUNTA(A2:A1501)
Gift Wrap %     : =COUNTIF(O2:O1501,"Yes")/COUNTA(O2:O1501)
```
