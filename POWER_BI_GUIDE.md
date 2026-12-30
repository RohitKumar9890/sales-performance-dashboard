# Sales Performance Dashboard: Power BI guide

Data file: `Superstore_Sales.csv` (9,994 rows, 11 columns, 2014 se 2017).
Ye public practice dataset hai. Dates pehle se `YYYY-MM-DD` format mein hain.

## 1. Data load karo

1. Power BI Desktop kholo > **Get data > Text/CSV** > `Superstore_Sales.csv` chuno.
2. **Transform Data** dabao (Load nahi). Power Query khulega.
3. Left side mein query ka naam badal kar **Orders** rakho.
4. **Home > Advanced Editor** kholo, sab hata kar ye paste karo. Sirf file path apna daalo:

```powerquery
let
    Source = Csv.Document(
        File.Contents("C:\Users\YourName\Documents\Superstore_Sales.csv"),
        [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]
    ),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Types = Table.TransformColumnTypes(Headers, {
        {"Order ID", type text}, {"Order Date", type date}, {"Segment", type text},
        {"Region", type text}, {"Category", type text}, {"Sub-Category", type text},
        {"Product Name", type text}, {"Sales", type number}, {"Quantity", Int64.Type},
        {"Discount", type number}, {"Profit", type number}
    }, "en-US"),
    Trimmed = Table.TransformColumns(Types, {{"Product Name", Text.Trim, type text}}),
    NoBlanks = Table.SelectRows(Trimmed, each [Order Date] <> null and [Sales] <> null),
    Band = Table.AddColumn(NoBlanks, "Discount Band", each
        if [Discount] = 0 then "0%"
        else if [Discount] <= 0.2 then "1-20%"
        else if [Discount] <= 0.4 then "21-40%"
        else "41%+", type text)
in
    Band
```

5. **Close & Apply** dabao.

Data mein 1 row poori tarah duplicate hai. Neeche ke check numbers us row ke saath hain, isliye use abhi rakha hai. Interview mein puchhein to batana ki tumne ise dekha aur kyun rakha ya hataya.

## 2. Date table banao

**Modeling > New table**:

```dax
Date =
ADDCOLUMNS (
    CALENDAR (
        DATE ( YEAR ( MIN ( Orders[Order Date] ) ), 1, 1 ),
        DATE ( YEAR ( MAX ( Orders[Order Date] ) ), 12, 31 )
    ),
    "Year", YEAR ( [Date] ),
    "Month No", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "Month Start", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 )
)
```

- Date table par right click > **Mark as date table** > `Date` column.
- `Month` column chuno > **Sort by column > Month No**.
- **Model view** mein `Date[Date]` ko `Orders[Order Date]` par drag karo (one to many).

## 3. Measures banao

Har ek ke liye **Modeling > New measure**, ek baar mein ek:

```dax
Total Sales = SUM ( Orders[Sales] )
```
```dax
Total Profit = SUM ( Orders[Profit] )
```
```dax
Total Orders = DISTINCTCOUNT ( Orders[Order ID] )
```
```dax
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales] )
```
```dax
Sales LY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
```
```dax
Sales YoY % = DIVIDE ( [Total Sales] - [Sales LY], [Sales LY] )
```
```dax
Sales MoM % =
VAR Prev = CALCULATE ( [Total Sales], DATEADD ( 'Date'[Date], -1, MONTH ) )
RETURN DIVIDE ( [Total Sales] - Prev, Prev )
```

`%` wale measures ka format **Percentage** karo. `Sales YoY %` tab dekho jab ek year chuna ho.

## 4. Numbers check karo

Bina filter ke cards mein ye aana chahiye. Alag aaye to data load mein galti hai.

| Measure | Sahi value |
|---|---|
| Total Sales | 2,297,201 |
| Total Profit | 286,397 |
| Profit Margin % | 12.5% |
| Total Orders | 5,009 |
| Total Sales, sirf 2017 | 733,215 |
| Sales YoY %, sirf 2017 | 20.4% |

## 5. Report page banao

| Jagah | Visual | Fields |
|---|---|---|
| Upar | 4 Cards | Total Sales, Total Profit, Profit Margin %, Total Orders |
| Cards ke neeche | 3 Slicers | Date[Year], Orders[Region], Orders[Category] |
| Beech, poori width | Line chart | X: Date[Month Start], Y: Total Sales |
| Neeche left | Bar chart | Y: Region, X: Total Sales |
| Neeche beech | Bar chart | Y: Product Name, X: Total Sales, Filter: Top N = 10 by Total Sales |
| Neeche right | Bar chart | Y: Sub-Category, X: Total Profit |
| Aakhri | Column chart | X: Discount Band, Y: Total Profit |

- Line chart mein `Month Start` ko Date Hierarchy ki jagah plain field rakho.
- Profit charts mein loss red dikhane ke liye: **Format > Bars > Color > fx**, rule: 0 se kam = red.

## 6. Naya data daalna

CSV mein same column names ke saath nayi rows jodo, save karo, phir Power BI mein **Home > Refresh**. Agar har mahine alag file aati hai to **Get data > Folder** use karo, wo saari files jod deta hai.

## 7. Khud finding nikalo

Dashboard se inka jawab apne shabdon mein likho:

1. Kaunsa discount band loss mein hai? Kitna?
2. Tables sub-category mein loss kis region se aa raha hai?
3. Sales sabse zyada kis quarter mein hoti hai?
4. Tum manager ko kya badalne ko kahoge?

## 8. GitHub par daalo

Repo ka naam `sales-performance-dashboard`. Andar: `.pbix` file, CSV, dashboard ka screenshot, aur README jisme problem, steps aur 3 findings hon. Dataset ka naam (Sample Superstore) zaroor likho.
