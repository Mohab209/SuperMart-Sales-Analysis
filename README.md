# SuperMart Global Sales Analysis

Data cleaning and analysis in Excel on a deliberately messy sales dataset: losses, customer segments and profit.

![Dashboard preview](images/dashboard.png)

## Key insights

- Some cities show repeated loss-making orders, which points to pricing or operational issues.
- Customer segments contribute unequally to losses.
- Saudi Arabia leads the top five countries by profit.

## Tools

Excel · Power Query · Pivot Tables · Charts · Slicers

## Repository structure

```text
├── dashboard/SuperMart_Data.xlsx
├── images/dashboard.png
└── README.md
```

## How to open

Download the workbook and open it in Microsoft Excel (desktop). Slicers and the data model do not work fully in the web preview.

## Cleaning steps

| Problem | Fix |
| --- | --- |
| Future order dates | Removed with a condition |
| Duplicate `Order ID`s | De-duplicated in Power Query |
| Missing segment or payment method | Rows removed, nothing assumed |
| Inconsistent product names | Standardised in Power Query |
| Cost per unit above unit price | Flagged for review |

## Acknowledgment

Thanks to **Ahmed Abd Elbaky** for helping me learn Excel professionally.
