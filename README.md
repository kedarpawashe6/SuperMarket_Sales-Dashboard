# SuperMarket_Sales-Dashboard
Interactive Power BI dashboard analyzing 9,994 supermarket orders (2015-2018) from Tamil Nadu. Covers sales and profit trends, category and sub-category performance, the impact of discounts on profit, and regional and city-level results, using DAX measures across a Home page and 4 report pages. Total sales ₹1.50 Cr, profit margin 25%.


An interactive Power BI report that analyzes supermarket sales performanceby time, product, profit and geography.

## Dashboard Pages
1. **Overall Sales Performance**: Total Sales and Profit KPIs, yearly
   Sales vs Profit trend, and Sales by Category and Region.
2. **Product Performance**: Sales by Category and Sub Category, plus a
   Profit vs Sales scatter plot by Sub Category.
3. **Profit and Discount**: Profit by Category and Region, and how
   Discount affects Profit.
4. **Geographic Performance**: Sales by State on a map, Sales by City,
   and Profit vs Sales by City.

## Key Fields
Sales, Profit, Discount, Year, Region, State, City, Category, Sub Category

## 2. Dataset
- **Size:** 9,994 rows and 13 columns, one row per order.
- **Date range:** 3 Jan 2015 to 30 Dec 2018 (4 years).
- **Columns:** Order ID, Customer Name, Category, Sub Category, City,
  Order Date, Region, Sales, Discount, Profit, State, Year, and a
  month-start date column.
- **Coverage:** 7 categories, 23 sub-categories, 24 cities, all in Tamil
  Nadu, grouped into 5 regions (West, East, Central, South, North).
- **Totals:** Sales ₹1.50 Cr, Profit ₹37.5 lakh, overall profit margin 25.05%.
- **What each part of the dashboard covers:**
  - *Overall Sales Performance:* Sales and Profit cards, yearly trend, and
    sales by category and region.
  - *Product Performance:* sales by category and sub-category, and profit
    against sales for each sub-category.
  - *Profit and Discount:* profit by category and region, and how profit
    changes with discount.
  - *Geographic Performance:* sales by state and city, and profit against
    sales for each city.

## 3. Data preparation
- Checks done:
  - **Missing values:** none. All 13 columns are complete across the
    9,994 rows.
  - **Duplicates:** none. Every Order ID is unique.
  - **Data types:** Order Date is a date, Sales is a whole number, Discount
    and Profit are decimals, and Category, Sub Category, City, Region and
    State are text.
  - **Date range:** 3 Jan 2015 to 30 Dec 2018, checked against the source
    file so the dates were not overwritten.
  - **Value checks:** Discount ranges from 10% to 35%, and no order has a
    negative profit.
  - **Region check:** North appears in only 1 order (₹1,254). I kept it in
    the data and noted it as a limitation.
- Fields I created: [Year, taken from Order Date, and a month-start date
  column, used for the yearly and monthly trend.
- How I treated cancelled and returned orders: the dataset has no order
  status, return or cancellation field, so all 9,994 orders are treated as
  completed sales.
- The original dataset is saved unedited in Raw data File

## 4. KPI definitions
- **Total Sales** = SUM(Data[Sales]) → ₹1.50 Cr
- **Total Profit** = SUM(Data[Profit]) → ₹37.5 lakh
- **Profit Margin %** = DIVIDE([Total Profit], [Total Sales]) → 25.05%
- **Total Orders** = DISTINCTCOUNT(Data[Order ID]) → 9,994
- **Average Order Value** = DIVIDE([Total Sales], [Total Orders]) → ₹1,497
- **Average Discount %** = AVERAGE(Data[Discount]) → 22.7%
- **Return Rate % and Cancellation Rate %:** not calculated, because the
  dataset has no order status, return or cancellation field.

All KPIs are DAX measures on the Cleaned Data table. They respond to slicers
and filters, so the cards update when the user filters the dashboard.

## 5. Dashboard preview

Full PDF version: dashboard.pdf


## 6. Key findings
1. **Sales grew every year, and growth sped up.**
   Sales rose from ₹29.8 lakh in 2015 to ₹49.8 lakh in 2018 (+67%), with
   yearly growth of +5.3% (2016), +23.6% (2017) and +28.6% (2018). Profit
   margin stayed at about 25% in every year.
   *Meaning: the business is scaling without losing profitability.*

2. **Category sales are evenly spread, but two sub-categories lead.**
   All 7 categories sit between 13.6% and 15.2% of sales. Health Drinks
   (₹10.5 lakh) and Soft Drinks (₹10.3 lakh) together make up about 14% of
   sales, while Rice is the smallest at 3.3%.
   *Meaning: no single category is a risk, but beverages are the strongest
   individual drivers.*

3. **Discounts do not change profit margin.**
   Discounts range from 10% to 35% (average 22.7%), yet margin stays between
   24.8% and 25.6% at every discount level, and no order made a loss.
   *Meaning: there is no sign that discounting hurts margin, but the data
   also does not prove it raises sales, so heavy discounts may not be
   needed.*

4. **West and East lead regional sales, and South is the most profitable.**
   West has 32.1% of sales and East 28.4%. South has only 16.3% but the
   highest margin among the main regions (25.6%).
   *Meaning: South is the best place to grow, because each extra rupee of
   sales brings more profit.*

5. **City sales are even, with Kanyakumari highest.**
   All 24 cities fall between 3.6% and 4.7% of sales. Kanyakumari is top at
   ₹7.1 lakh and Trichy lowest at ₹5.4 lakh.
   *Meaning: performance does not depend on a few cities, and the weakest
   ones have room to catch up.*

   ## 7. Recommendations
1. **Keep investing in volume growth, because margins hold as sales scale.**
   Sales grew from ₹29.8 lakh in 2015 to ₹49.8 lakh in 2018 (+28.6% in 2018
   alone), while profit margin stayed near 25% every year. The business can
   push for more orders, for example through more stock and promotion in the
   top-selling lines, without losing margin.

2. **Focus on the top sub-categories and fix the low-margin ones.**
   Health Drinks and Soft Drinks bring in about 14% of total sales together.
   Spices (23.8%), Chicken (23.8%) and Atta & Flour (23.9%) have the lowest
   margins, and Oil & Masala is the lowest-margin category (24.4%). Review
   supplier cost and pricing for these items to bring them closer to the
   25% average.

3. **Grow the South region and the weaker cities.**
   South contributes only 16.3% of sales but has the highest margin among
   the main regions (25.6%), so extra sales there are more profitable.
   Trichy (₹5.4 lakh) and Nagercoil (₹5.5 lakh) sell the least, while
   Kanyakumari sells the most (₹7.1 lakh). Local campaigns in the weakest
   cities could close that gap.


   ## 8. How to use the dashboard
1. Download `dashboard/Supermarket_Sales.pbix` and open it in Power BI
   Desktop. The PDF and PNG in `screenshots/` show the finished pages if you
   do not have Power BI.
2. Start on the **Home** page. Click a button to open a report page:
   - **Overall Sales Performance:** Sales and Profit cards, yearly trend, and
     sales by category and region.
   - **Product Performance:** sales by category and sub-category, and profit
     against sales for each sub-category.
   - **Profit and Discount:** profit by category and region, and how profit
     changes with discount.
   - **Geographic Performance:** sales by state and city, and profit
     against sales for each city.
3. **Slicers:** use the **Year**, **Region** and **Category** slicers to
   filter a page. The KPI cards and charts update to match your selection.
4. **Cross-filtering:** click a bar, point or map region in any chart to
   highlight it in the other charts on the page. Click it again to clear
   the selection.
5. **Hover** over any chart element to see its exact values in a tooltip.

## 9. Limitations
- The dataset has no order status, return, cancellation, payment or
  fulfilment fields, so the dashboard cannot show return or cancellation
  rates or payment and delivery performance.
- There is no quantity or cost column, so units sold, average price and
  cost of goods are not analyzed. Profit is used as given in the data.
- Profit margin is almost identical everywhere (about 25% across years,
  categories, regions and discount levels), so the data says little about
  which products or discounts truly drive profit.
- All 9,994 orders are from Tamil Nadu, so the state map and any state
  comparison cover a single state.
- The "North" region has only 1 order (₹1,254), too few to compare with the
  other regions.
- The data runs from 3 Jan 2015 to 30 Dec 2018, so the findings may not
  reflect current performance. The analysis is historical, with no
  forecasting.
- The dataset does not state a currency, so amounts are shown in rupees (₹)
  based on the Tamil Nadu locations.
