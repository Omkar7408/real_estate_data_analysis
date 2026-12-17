# HOUSE MARKET ANALYSIS

## PROBLEM STATEMENT
The housing market has many moving parts: house types, regions, sale types, interest and inflation rates. Without a clear view, it's hard to see how prices have changed, which property types and regions perform best, and how much buyers negotiate below the asking price. This project turns about 100,000 housing transactions into an interactive Power BI dashboard that answers these questions.
 
## Objective
- Give a high-level view of the market: total houses sold, average purchase price, average price per sqm, and the share of discounted    deals.
- Compare house types and regions on price, size, and yield.
- Track how prices and transaction volumes have changed over time, and how they relate to inflation.
- Compare offer price with final purchase price to understand negotiation patterns.
- Let users filter by area, city, region, and sales type.
 
## Dataset
 
- **Source:** Excel / CSV / SQL / Kaggle / API
- **Size:** number of rows : 100,000 , number of columns : 19 
- **Data Definitions:** 

1. Date: Date the sale was completed (dd-mm-yyyy)

2. quarter: Year and quarter of the sale (e.g., 2024Q4)

3. house_id: Identifier for the property record

4. house_type: Type of property (Villa, Apartment, Summerhouse, Townhouse, Farm)

5. sales_type: How the sale took place (regular_sale, family_sale, other_sale, auction)

6. year_build: Year the property was built

7. purchase_price: Final price paid, in Danish kroner (DKK)

8. %_change_between_offer_and_purchase: Percentage difference between the asking price and the final price. Negative means it sold below the asking price, 0 means it sold at the asking price.

9. no_rooms: Number of rooms in the property

10. sqm: Living area in square meters

11. sqm_price: Price per square meter (purchase_price ÷ sqm)

12. address: Street address of the property

13. zip_code: Danish postal code

14. city: City or town where the property is located

15. area: Broader geographic area (e.g., Capital Copenhagen, North Zealand, Bornholm)

16. region: Top-level region (Zealand, Jutland, Fyn & islands, Bornholm)

17. nom_interest_rate%: Nominal interest rate at the time of sale, in %

18. dk_ann_infl_rate%: Danish annual inflation rate at the time of sale, in %

19. yield_on_mortgage_credit_bonds%: Yield on Danish mortgage credit bonds at the time of sale, in %

## Approach
 
1. **Data Cleaning (Power Query):** removed duplicates, fixed data types, handled missing values
2. **Data Modeling:** created relationships between fact and dimension tables
3. **DAX Measures:** built KPIs such as Total Sales, Profit Margin, and YoY Growth
4. **Visualization:** designed interactive pages with slicers, charts, and cards
 

 
## Key Insights
 
- Market size: About 100,000 houses sold, with an average price of €1.93M and an average of €16,407 per sqm. About 33.77% of deals were  discounted.
- Long-term growth: Average purchase price rose from about €0.9M in the early 1990s to about €2.6M by 2021–2024, then flattened.
House types: Villas make up 54.21% of sales, followed by apartments at 19.35%. Farms have the highest average price (€2.7M) and summerhouses the lowest (€1.2M).
- Price per sqm: Apartments are the most expensive per sqm (about €28.7K) despite being among the smaller properties. Farms are the largest (about 196 sqm), but their price per sqm is lower.
- Yield: Farms have the highest yield (4.6%) and summerhouses the lowest (3.8%).
- Regions: Zealand leads sales (95bn) and price per sqm (about €20.85K), followed by Jutland (81bn). Bornholm is the smallest market and the only region where median prices fell (-0.05).
- Sale types: Regular sales dominate (about 88K of 100K). Auctions are the only sale type with positive YoY growth (+0.29), while family sales dropped the most (-0.75).
- Negotiation: Offer and purchase prices are very close, so most properties sell near the asking price.
- Inflation: Transactions peaked around 2020–2021, and the inflation spike followed shortly after.
 
## Screenshots
![House Market Overview](images/house_market_overview.png)

![Sales Performance](images/sales_performance.png)

![Filters Panel](images/filters_panel.png)
 
## How to Use
 
1. Download the `.pbix` file from this repository
2. Open it in Power BI Desktop
3. If prompted, update the data source path under *Transform data → Data source settings*
4. Click **Refresh** to load the data
 
## Tools Used
 
- Power BI Desktop
- Power Query
- DAX
- Excel / SQL (for source data)