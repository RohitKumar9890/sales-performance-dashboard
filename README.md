# MarginMap

MarginMap is an interactive sales dashboard that shows where a retailer makes and loses money, built on 9,994 order lines from 2014 to 2017.

![Dashboard](dashboard.png)

## Pages

- **Home**: the headline result and links to every page
- **Overview**: sales, profit, margin, orders, trend, discounts, regions, categories, segments, top products and sub-categories. Select a bar to filter everything
- **Compare**: any two years side by side, with what went up and down. Years with missing months are compared on the months they share
- **Insights**: findings worked out from the data, sorted by importance
- **Data**: load a CSV or Excel file and match its columns

Light and dark mode are included.

## Findings

- Sales grew 20.4% in 2017 to $733K, while profit margin slipped 0.7 points.
- Order lines sold at more than a 20% discount lost about $135K in total. Lines at 20% or less earned about $422K.
- Tables are the biggest loss-making sub-category, at -$17.7K on $207K of sales.

## Use your own data

Open **Data** and drop a CSV or Excel file. Only a date and a sales column are required. Charts that need a missing column are hidden. The file stays in your browser and is not uploaded anywhere.

## Run it locally

```
python -m http.server 8000
```

Then open http://localhost:8000. There is no build step.

## Files

| File | What it is |
|---|---|
| `index.html`, `style.css`, `app.js` | The dashboard, in plain HTML, CSS and JavaScript |
| `Superstore_Sales.csv` | Cleaned dataset |
| `POWER_BI_GUIDE.md` | Steps, Power Query and DAX to build the same report in Power BI |

## Data

Sample Superstore, a public practice dataset about a US office supplies retailer.
