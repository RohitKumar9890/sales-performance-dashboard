# MarginMap

A sales dashboard I made to answer one question: which sales actually make money?

It uses the Sample Superstore dataset, which has 9,994 order lines from a US office supplies store between 2014 and 2017.

Live: https://marginmap-lime.vercel.app

![MarginMap overview page](dashboard.png)

## What I found

The store sold $2.30M and kept about 12.5% of it as profit, but discounts are eating into that. Items sold at more than 20% off brought in $363K and still lost $135K.

Tables are the worst case. The store sold $207K worth of them and lost $17.7K.

2017 looks like a great year at first, with sales up 20.4%. Margin went the other way though, from 13.4% to 12.7%. Sales also depend a lot on the last three months of the year, which bring in around 38% of the total.

If this were a real store, I'd look at the discount policy first.

## What's in it

The overview page has sales, profit, margin and orders, and you can click a region, category, segment or sub-category to filter everything. There's a page to compare two years, and one that lists the main insights. Those come from simple rules, not a prediction model.

It also takes other sales files in CSV or Excel. If a file has no profit or discount column, those charts just don't show up.

## Tech

Python (Pandas) for cleaning the data, plain JavaScript, HTML and CSS for the dashboard, SheetJS for reading Excel files. The charts are SVG, no chart library. Hosted on Vercel.
