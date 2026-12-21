# ekobites-bi-dashboard
Power Bi sales dashboard for a fictional lagos food delivery startup.
# EkoBites Sales Dashboard (Power BI)

An end-to-end business intelligence project for **EkoBites**, a **fictional** food-delivery startup in Lagos. It takes three messy CSV files, cleans them in Power Query, models them as a star schema, builds verified DAX measures, and delivers a three-page dashboard for a board of directors.

> **Note:** All data is synthetic and was generated for learning. EkoBites is not a real company.

## Dashboard preview

| Overview | Detail | Insights |
|---|---|---|
| ![Overview](screenshots/overview.png.PNG) | ![Detail](screenshots/details.png.PNG) | ![Insights](screenshots/insights.png.PNG) |

## Business problem

The board wanted to know:

- Is revenue growing, and is the growth steady or just fluctuating?
- What is driving the growth: more orders or bigger orders?
- Are customers satisfied?
- Are discounts being used to buy growth?

## Tools

Power BI Desktop, Power Query (M), DAX, PowerPoint (custom dashboard background).

## The data

| File | Rows | What it holds |
|---|---|---|
| `orders.csv` | 6,070 | One row per order: date, customer, restaurant, area, value, fees, discount, payment method, status, delivery time, rating |
| `customers.csv` | 1,500 | Signup date, channel, home area |
| `restaurants.csv` | 20 | Partner restaurants and cuisine |

Period covered: January to November 2026 (the data ends on 29 November).

## Data cleaning (Power Query)

The orders file was deliberately messy. Every fix was checked with a row count and a column profile on the full dataset.

| Problem | Quality dimension | Fix |
|---|---|---|
| 70 duplicate `order_id` rows (6,070 rows, 6,000 unique) | Uniqueness | Removed duplicates on `order_id` only |
| Dates in 3 formats (`2026-08-14`, `14/08/2026`, `Aug 14, 2026`) | Consistency | Converted with the UK locale (day-first) |
| 42 spellings for 10 areas (case, spaces, "V.I", "Lekki Phase 1") | Consistency | Trim, capitalise, replace values |
| 10 payment-method spellings for 4 real methods | Consistency | Trim, capitalise, map synonyms |
| Discount stored as text because of `N/A` | Validity | Replaced `N/A` with null, set numeric type |
| Negative order values (24 rows, all Delivered) | Accuracy | Took the absolute value |
| Order values about 100 times too large (15 rows) | Accuracy | Divided by 100 where the price per item exceeded ₦20,000 |
| Zero or blank order values (about 90 rows) | Completeness | Left as null, never invented |
| Impossible delivery times (0, negative, over 240 minutes) | Validity | Set to null, kept the row |
| Ratings outside 1 to 5 (39 rows) | Validity | Set to null |
| 99 orders with a blank (40) or unknown (59) customer ID | Integrity | Kept, and flagged with a `customer_known` column |

**Decisions worth noting**

- Bad cells were set to **null instead of deleting rows**, so valid revenue on those orders was kept.
- The ÷100 fix, the ₦20,000 per-item limit and the 240-minute limit are **assumptions**. In a real project they would be confirmed with the data owner.

## Data model

A star schema with one fact table and three dimensions, all one-to-many with single-direction filters.

- **Fact:** `orders`
- **Dimensions:** `customers`, `restaurants`, `Date` (a calendar table with Year, Month Number, Month Name and Month Short)

## Key measures (DAX)

| Measure | Definition |
|---|---|
| Net Sales | Order value minus discount, Delivered orders with a value only |
| Gross Order Value | Order value before discount, same filters |
| Discount Rate | Total discount divided by gross order value |
| Total Orders | Delivered orders |
| Average Order Value | Net sales divided by delivered orders with a value |
| Satisfied % | Ratings of 4 or 5 divided by all rated, delivered orders |
| Active Customers | Distinct customers per month |
| Avg Delivery Mins | Average delivery time, Delivered orders |

```
Net Sales =
CALCULATE(
    SUM(orders[order_value_ngn]) - SUM(orders[discount_ngn]),
    orders[order_status] = "Delivered",
    orders[order_value_ngn] <> BLANK()
)
```

The blank-value filter matters. Without it, discounts on orders with no recorded value were still subtracted, understating net sales by about ₦25,800. I found this by checking the measure against an independent calculation.

## Key findings

1. **Growth is driven by more orders.** Net sales rose about 4× from January (₦1.7M) to October (₦7.3M). Orders grew from about 164 to 687 a month, while average order value stayed near ₦10,800 (a range of about 8%).
2. **Discounts and satisfaction are steady.** The discount rate is about 3%, and about 74% of rated orders are satisfied (4 to 5 stars).
3. **Four areas lead on sales.** Lekki, Ikeja, Yaba and Victoria Island generate about 59% of net sales.
4. **Ajah and Festac are slower** (about 50 minutes against about 38 elsewhere). Festac has the lowest satisfaction (68.5%), but Ajah does not, and Festac has only 221 orders, so slow delivery is a lead to monitor, not a proven cause.

Headline numbers: Net Sales ₦56,456,060, 5,294 delivered orders, average order value ₦10,824, satisfaction 74.0%.

## Limitations

- **Profit cannot be measured.** The data has no cost columns (food cost, rider pay, commissions), so the dashboard reports net sales and says so.
- About 80 delivered orders have no recorded value and are excluded from sales figures.
- Satisfaction counts only customers who left a rating.
- November has data to the 29th only, so its drop in orders is partly a shorter month (per day, about 5% below October, not 11%).
- The data is fictional, so the findings illustrate the method and are not real business results.

## Recommendations

1. Keep growing orders, but confirm they are profitable before increasing spend.
2. Investigate delivery in Ajah and Festac (rider coverage, distance) and recheck satisfaction with more orders.
3. Provide cost data so the next version can report real profit.

## Repository structure

```
  
  powerbi/       BI-Analysis.pbix
  screenshots/   overview.png.PNG detail.png.PNG ,insights.png.PNG
  
  README.md
```

## How to open

1. Download the `.pbix` file from the `powerbi` folder.
2. Open it in Power BI Desktop (Windows).
3. If prompted, update the data source paths to the CSV files in `data`.

## What I learned

- Profiling and cleaning data with checks at every step, and defending each decision.
- Building a star schema and writing DAX measures that respond to filter context.
- Testing my own hypotheses (month length, delivery time) instead of assuming the cause.
- Designing a dashboard around a decision, with takeaways, honest axes and stated limits.

## Author

**Hannah Bisola Olaniyi** | [LinkedIn link] | arinaolaitan@gmail.com]
