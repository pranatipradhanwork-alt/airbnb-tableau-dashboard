# Airbnb Tableau Dashboard: Chicago vs New Orleans

A comparison of 12,810 Airbnb listings in two cities by price, area, room type and host.

![Dashboard](dashboard.png)

## What the data shows

- **New Orleans costs more.** The median price per night is $200, against $145 in Chicago (38% higher).
- **The biggest gap is in private rooms:** $172 a night in New Orleans and $60 in Chicago.
- **7 of the 8 most expensive areas are in New Orleans**, counting only areas with 50 or more listings.
- **A few hosts hold a lot.** 90 hosts with 10 or more listings run about a third of Chicago listings.
- **Price has almost no link with the number of reviews.**

## How the data was prepared

1. Combined the two city files: 14,881 listings.
2. Removed 1,046 listings with no price.
3. Removed 1,025 listings priced above $558, using the IQR rule for outliers.
4. Used the remaining 12,810 listings in every chart.

## Files

| File | What it is |
|---|---|
| `dashboard.png` | Picture of the dashboard |
| `Airbnb_Chicago_vs_New_Orleans.twbx` | Tableau workbook, with the data inside |
| `airbnb_analysis.ipynb` | Python notebook: cleaning and exploration |

**Tools:** Tableau, Python, pandas, Seaborn, Matplotlib

## Limits

- These are listed prices, not what guests paid.
- The data is one snapshot (latest review: March 2026), so it cannot show seasons or trends.
- Listings above $558 are left out, so the luxury end of the market is not covered.

## Data source

[Inside Airbnb](https://insideairbnb.com/), used for learning. Listing data belongs to its source.
