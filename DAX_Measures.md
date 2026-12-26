# GL Retail Inc. | DAX measures

Elton Mazambani · Guided Power BI coursework through Corporate Finance Institute on Coursera

The 25 definitions below come from the FactGLTran table in the saved Power BI model. The figures below are arithmetic checks against the exported report. The DAX has not been rerun in Power BI.

## Reading the 2021 ratios

| Metric | Calculation | Result |
|---|---:|---:|
| Current Ratio | 8,125,437 / 3,318,454 | 2.45x |
| Debt Ratio (long-term debt only) | 408,333 / 8,826,821 | 4.63% |
| Liabilities-to-assets (separate report calculation) | 3,847,381 / 8,826,821 | 43.59% |

The balance sheet card labelled Gross Margin Ratio shows 2.45. That value matches the current ratio. The 0.05 shown on the other card is too rounded to identify its measure by value alone.

## Model relationships

![General ledger filter paths](./Data_Model.png)

Each arrow goes from the one side to the many side. Header filters reach transactions through accounts, and region filters reach them through stores. The refresh timestamp stands apart from the transaction model. Automatic date tables are omitted.

## Ledger and income statement

### SumAmount

Adds signed ledger transaction amounts in the current filter context.

```dax
SumAmount =
SUM(FactGLTran[GLTranAmount])
```

### IS Amount

Restricts the sum to income statement accounts and returns its absolute value.

```dax
IS Amount =
CALCULATE(ABS([SumAmount]),DimHeaders[Statement] = "Income Statement")
```

### I/S SubTotal

Combines rows whose sort order precedes the current statement line.

```dax
I/S SubTotal =
CALCULATE([IS Amount],FILTER(ALL(DimHeaders),DimHeaders[Sort] < MAX(DimHeaders[Sort])))
```

### Income Statement

Selects a subtotal, percentage or base amount according to the header and subcategory filter.

```dax
Income Statement =
var Display_Filter = NOT ISFILTERED(DimGLAccts[Subcategory])
return
SWITCH(TRUE(),
SELECTEDVALUE(DimHeaders[MeasureName]) = "Subtotal" && Display_Filter, [I/S SubTotal],
SELECTEDVALUE(DimHeaders[MeasureName]) = "Per_Of_Revenue"  && Display_Filter, [% of Revenue],
[IS Amount])
```

### Staging - % of Revenue

Divides the subtotal by revenue after clearing statement header filters for the denominator.

```dax
Staging - % of Revenue =
VAR  Revenue = CALCULATE([IS Amount], FILTER(ALL(DimHeaders), DimHeaders[Category] = "Revenue"))
RETURN DIVIDE([I/S SubTotal], Revenue, 0)
```

### % of Revenue

Returns formatted text. Use the numeric staging measure for calculations. The original format string can introduce leading zeros.

```dax
% of Revenue =
FORMAT([Staging - % of Revenue], "0,00%")
```

## Display logic and signs

### Is SubTotal

Tests whether the selected header represents a subtotal.

```dax
Is SubTotal =
SELECTEDVALUE(DimHeaders[MeasureName]) = "Subtotal"
```

### Is Filtered

Checks for a direct filter on account subcategory.

```dax
Is Filtered =
ISFILTERED(DimGLAccts[Subcategory])
```

### Is Not Filtered

Tests whether the subcategory has no direct filter.

```dax
Is Not Filtered =
NOT ISFILTERED(DimGLAccts[Subcategory])
```

### Is SubTotal & Is Not Filtered

Identifies subtotal rows without a direct subcategory filter.

```dax
Is SubTotal & Is Not Filtered =
[Is SubTotal] && [Is Not Filtered]
```

### Sign flip SumAmount

Reverses the sign of the ledger sum.

```dax
Sign flip SumAmount =
[SumAmount] * -1
```

## Revenue and margins

### Gross Margin Ratio

Divides the gross profit subtotal by revenue.

```dax
Gross Margin Ratio =
var Gross_Profit = CALCULATE( [I/S SubTotal], DimHeaders[Category] = "Gross Profit")
var Revenue = CALCULATE([IS Amount], DimHeaders[Category] = "Revenue")
return DIVIDE(Gross_Profit, Revenue, 0)
```

### Operating Margin Ratio

Divides EBIT by revenue.

```dax
Operating Margin Ratio =
var Operating_Margin = CALCULATE([I/S SubTotal], DimHeaders[Category] = "EBIT")
var Revenue = CALCULATE([IS Amount], DimHeaders[Category] = "Revenue")
RETURN DIVIDE(Operating_Margin, Revenue, 0)
```

### Revenue

Selects the revenue category.

```dax
Revenue =
CALCULATE([IS Amount], DimHeaders[Category] = "Revenue")
```

### Gross Profit %

Evaluates the numeric percentage at the gross profit percentage header.

```dax
Gross Profit % =
CALCULATE([Staging - % of Revenue], DimHeaders[Category] = "Gross Profit Percent")
```

## Balance sheet and equity

### B/S Amount

Restricts the ledger sum to balance sheet accounts.

```dax
B/S Amount =
CALCULATE([SumAmount], DimHeaders[Statement] = "Balance Sheet")
```

### Cumulative Amount

Clears date filters and accumulates balances through the latest visible date, then takes the absolute value.

```dax
Cumulative Amount =
CALCULATE(ABS([B/S Amount]), FILTER(ALL(DimDate),DimDate[Date] <= MAX(DimDate[Date])))
```

### B/S Subtotal

Calculates the cumulative balance across the selected balance sheet sections.

```dax
B/S Subtotal =
CALCULATE([Cumulative Amount],ALL(DimHeaders), DimHeaders[Balance Sheet Section] IN VALUES(DimHeaders[Balance Sheet Section]))
```

### Balance Sheet

Selects the appropriate section total, earnings, equity or cumulative balance for the matrix row.

```dax
Balance Sheet =
var Display_Filter = NOT ISFILTERED(DimGLAccts[Subcategory])
RETURN
SWITCH(TRUE(),
SELECTEDVALUE(DimHeaders[MeasureName]) = "Section_Subtotal" && Display_Filter, [B/S Subtotal], 
SELECTEDVALUE(DimHeaders[MeasureName]) = "Retained_Earnings" && Display_Filter, [Retained Earnings],
SELECTEDVALUE(DimHeaders[MeasureName]) = "Total_Equity" && Display_Filter, [Total Equity],
SELECTEDVALUE(DimHeaders[MeasureName]) = "Total_LE" && Display_Filter, [Total Liabilities & Equity],
[Cumulative Amount])
```

### Opening Retained Earnings

Uses account 4100 while clearing date and header filters.

```dax
Opening Retained Earnings =
CALCULATE(ABS([SumAmount]),
FactGLTran[GLAcctNum] = 4100,
ALL(DimDate),
ALL(DimHeaders))
```

### Retained Earnings

Adds cumulative income statement activity to opening retained earnings.

```dax
Retained Earnings =
[Opening Retained Earnings] +
CALCULATE(ABS([SumAmount]),
FILTER(ALL(DimDate), DimDate[Date] <=MAX(DimDate[Date])),
FILTER(ALL(DimHeaders), DimHeaders[Statement] = "Income Statement"))
```

### Total Equity

Combines the section subtotal with retained earnings.

```dax
Total Equity =
[B/S Subtotal] + [Retained Earnings]
```

### Total Liabilities & Equity

Combines liabilities and equity balances with retained earnings.

```dax
Total Liabilities & Equity =
CALCULATE([Cumulative Amount], ALL(DimHeaders),DimHeaders[Balance Sheet Section] = "Total Liabilities" || DimHeaders[Balance Sheet Section] = "Total Equity") + [Retained Earnings]
```

## Liquidity and debt

### Current Ratio

Divides cumulative current assets by cumulative current liabilities. A zero or blank denominator returns zero.

```dax
Current Ratio =
var CurrentAssets = CALCULATE([Cumulative Amount], DimHeaders[Category] = "Current Assets")
var CurrentLiabilities = CALCULATE([Cumulative Amount], DimHeaders[Category] = "Current Liabilities")
RETURN DIVIDE(CurrentAssets, CurrentLiabilities, 0)
```

### Debt Ratio

Uses only the long-term debt subcategory in the numerator. A zero or blank denominator returns zero.

```dax
Debt Ratio =
var TotalDebt = CALCULATE([Cumulative Amount], DimGLAccts[Subcategory] = "Long-Term debt")
var TotalAssets = CALCULATE([B/S Subtotal], DimHeaders[Category] = "Total Assets")
RETURN DIVIDE(TotalDebt,TotalAssets, 0)
```

