## Coffee Shop Sales Analysis -- Project Documentation

Data period: 1 January -- 30 June 2023

Tool: Power BI and Power Query

Prepared by: Ojigwe Joy Onyinye

### Project Overview

This project analyses point-of-sale transaction data from a coffee shop
business operating three store locations: Astoria, Hell's Kitchen and
Lower Manhattan. The dataset covers 149,116 transactions recorded over
the six months from January to June 2023, generating total revenue of
\$698,812 from 214,470 units sold.

The raw transaction records were cleaned and validated in Power Query
environment, enriched with calculated columns (DayName, Month,
MonthName, Hour and Revenue), summarized with Charts and cards, and
presented in an interactive dashboard. The analysis examines how revenue
varies by store location, product category, month, day of the week and
hour of the day.

### Business Problem

The business records every sale but had no consolidated view of how its
stores, products and trading periods contribute to revenue. Without this
view, management cannot answer questions such as:

Which store locations and products drive the most revenue, and which are
underperforming?

When are customers buying: which months, weekdays and hours are busiest
and quietest?

Is revenue growing, and is growth consistent across all stores?

Where should staffing, stock and promotional effort be concentrated?

This project converts raw transaction records into structured, reliable
business insight that supports those decisions.

### Project Objectives

This project aims to achieve the following;

Prepare a clean, validated dataset from the raw transaction records.

Define and calculate the key performance indicators (KPIs) that describe
overall sales performance.

Compare revenue across store locations and product categories.

Identify sales patterns across months, days of the week and hours of the
day.

Build an interactive dashboard that lets stakeholders filter and explore
the results.

Translate the findings into practical, evidence-based recommendations.

### Project Scope

In scope

All 149,116 transactions in the dataset, from 1 January to 30 June 2023.

All three store locations, nine product categories and 29 product types.

Revenue-focused descriptive analysis by location, product, month,
weekday and hour.

Data cleaning, validation, KPI calculation, chart analysis and dashboard
development in Power Bi.

Out of scope

Profitability analysis (the dataset contains no cost or margin data).

Customer-level analysis such as segmentation or retention (there is no
customer identifier).

Individual salesperson or staff performance (there is no employee
field).

Forecasting, year-on-year comparison, or any period outside
January--June 2023.

### Dataset Overview

  -----------------------------------------------------------------------
  Attribute                           Detail
  ----------------------------------- -----------------------------------
  Records                             149,116 transactions (one product
                                      line per transaction ID)

  Raw columns                         11

  Columns after cleaning              15 (11 original, with 4 calculated
                                      columns added)

  Period covered                      1 January 2023 -- 30 June 2023 (181
                                      trading days)

  Store locations                     3 -- Astoria, Hell's Kitchen, Lower
                                      Manhattan

  Product categories                  9

  Product types                       29

  Distinct products (product ID)      80

  Unit price range                    \$0.80 -- \$45.00

  Quantity per transaction            1 -- 8 units (98% of transactions
                                      contain 1 or 2 units)
  -----------------------------------------------------------------------

The nine product categories are Bakery, Branded, Coffee, Coffee beans,
Drinking Chocolate, Flavours, Loose Tea, Packaged Chocolate and Tea.

### Data Source

The data is a transactional sales extract sourced from the link provided
by the organization. Each row is one sale line, identified by a unique
transaction ID, with its date, time, quantity, store, product and unit
price. The raw sheet was Connected to Power Bi; all cleaning and some
calculations was carried out in Power Query environment, while other
calculations was carried in table view of the power Bi interface with
the aid of DAX. The cleaned data was renamed sales_data while the excel
sheet "transactions" contains the raw data.

### Data Preparation, Cleaning and Validation

#### 7.1 Data Profiling

To ensure the accuracy and reliability of the data set for analysis, I
profiled the sales_data table using profiling tools which includes;

Column Quality: it checks for each column in the dataset the validity of
the inputs in the cells, the presence or absence of error input in such
columns and if there are any blanks in the columns.

Column Profile: This shows the column statistics and the value
distribution for each column.

Column Distribution: It shows the number of unique and distinct values
in a column.

#### Cleaning steps

  -----------------------------------------------------------------------
  Step                    Action                  Result
  ----------------------- ----------------------- -----------------------
  1                       Checked the Transaction 0 duplicates found
                          ID column for           
                          duplicates (Home tab \> 
                          Remove Duplicates). I   
                          used this only on the   
                          primary field which is  
                          unique.                 

  2                       Used the filter arrow   None found
                          on every column to      
                          check for null cells,   
                          blanks and error values 

  3                       Formatted Unit Price as Correct monetary
                          currency                display
  -----------------------------------------------------------------------

#### Calculated columns and Measures

  -------------------------------------------------------------------------------------
  Column                  Formula                               Purpose
  ----------------------- ------------------------------------- -----------------------
  Day                     Power Query: Click on Add column,     Day of the week as text
                          highlight date column, on the date    (for example, Sunday)
                          group command, select day, and then   
                          select day name.                      

  Month                   Power Query: Click on Add column,     Month name as text (for
                          select the date column, on the date   example, January)
                          group command in the add column       
                          ribbon, select month, and then select 
                          month name.                           

  Hour                    DAX: Hour = (TransactionTime,"h       Hour of the transaction
                          AM/PM")                               (for example, 7 AM)

  Revenue                 DAX: Revenue =                        Revenue per transaction
                          \[transaction_qty\]\*\[unit_price\]   (unit price × quantity)

  MEASURES                                                      

  Total revenue           DAX: Total revenue=sum(`sales_data`   Shows the total revenue
                          Revenue)                              generated over the
                                                                period covered in the
                                                                dataset.

  Total units sold        DAX: Total units sold=                Shows the total number
                          sum(`sales_data` Transaction_Qty)     of products sold during
                                                                the period covered in
                                                                the dataset.

  Number of product       DAX: Number of                        Number of products sold
                          products=distinctcount(`sales_data`   by the company.
                          product type)                         

  Number of product       DAX: Number of product category=      Number of product
  category                distinctcount(`sales_data` product    category in the data
                          category)                             set e.g. coffee, tea
                                                                etc.

  Number of locations     DAX: Number of location =             
                          distinctcount(`sales_data` store_Id)  
  -------------------------------------------------------------------------------------

#### Validation

After cleaning, the following checks were run against the final data:

Row count is unchanged between the raw and cleaned sheets (149,116).

Transaction IDs are unique, and no field contains empty values.

Revenue equals Unit_Price × Transaction_Qty on every row (maximum
difference: \$0.00).

Every chart (month, weekday, hour, category, store location and product
type) reconciles to the same grand total of \$698,812.

### Analytical Methodology

The analysis is descriptive and uses a consistent approach across every
dimension:

Aggregation: Revenue, Transaction_Qty is summed by each dimension using
Visuals built on the Coffee Shop Sales_data table.

Distinct counts: Distinct counts is used to derive the unique number of
values in columns , it was used precisely for identifying the number of
locations, number of products and number of product category.

Share of total: Each segment's revenue is expressed as a percentage of
total revenue to allow fair comparison.

Ranking: Segments are ranked to identify top and bottom performers.

Trend analysis: Month-on-month change and quarterly totals are used to
describe movement over time.

Cross-checking: Totals from each Visual are reconciled to the master
total, and key results were independently recalculated from the cleaned
data.

Visualization: Results are charted and combined into one interactive
dashboard.

### Key Performance Indicators

  -----------------------------------------------------------------------
  KPI               Value             Definition        On dashboard
  ----------------- ----------------- ----------------- -----------------
  Total Revenue     \$698,812.33      Sum of Revenue    Yes

  Total Units Sold  214,470           Sum of            Yes
                                      Transaction_Qty   

  Store Locations   3                 Distinct count of Yes
                                      Store_Id          

  Product           9                 Distinct count of Yes
  Categories                          Product Category  

  products          29                Distinct count of Yes
                                      product type      

  Average           \$4.69            Total revenue ÷   No
  Transaction Value                   transactions      

  Average Units per 1.44              Total units ÷     No
  Transaction                         transactions      

  Average Daily     \$3,860.84        Total revenue ÷   No
  Revenue                             181 trading days  

  Product Types /   29 / 80           Distinct product  No
  Products                            types and product 
                                      IDs               
  -----------------------------------------------------------------------

### Analysis Performed

#### 10.1 Store Locations Sales Analysis

Revenue is spread almost evenly across the three stores. Hell's Kitchen
leads, followed by Astoria and Lower Manhattan, but the gap between
first and last is only \$6,453.92 (2.8%).

  -------------------------------------------------------------------------------
  Store       Revenue        Share       Transactions   Units       Avg.
  location                                                          transaction
                                                                    value
  ----------- -------------- ----------- -------------- ----------- -------------
  Hell's      \$236,511.17   33.84%      50,735         71,737      \$4.66
  Kitchen                                                           

  Astoria     \$232,243.91   33.23%      50,599         70,991      \$4.59

  Lower       \$230,057.25   32.92%      47,782         71,742      \$4.81
  Manhattan                                                         
  -------------------------------------------------------------------------------

Hell's Kitchen recorded the highest revenue in each of the six months.

Lower Manhattan has the fewest transactions but sells the most units and
has the highest average transaction value, so its customers buy more per
visit.

Product mix differs by store. Hell's Kitchen sells far more coffee beans
(\$18,635 versus about \$10,200--\$11,200 elsewhere) but far fewer
branded items (\$1,942 versus \$5,457--\$6,208). Astoria leads in tea
and drinking chocolate, and Lower Manhattan leads in bakery and flavors.

*IMAGE 1: Analysis of coffee shop store locations performance.*

#### 10.2 Weekday and Hourly Performance Analysis

The dataset has no salesperson or employee field, so individual
performance cannot be measured. This section instead covers the closest
available view of operational performance: when revenue is earned by day
of the week and hour of the day.

Revenue by day of the week

  Day         Revenue        Share
  ----------- -------------- --------
  Monday      \$101,677.28   14.55%
  Friday      \$101,373.00   14.51%
  Thursday    \$100,767.78   14.42%
  Wednesday   \$100,313.54   14.36%
  Tuesday     \$99,455.94    14.23%
  Sunday      \$98,330.31    14.07%
  Saturday    \$96,894.48    13.87%

Sales are very evenly distributed across the week. Monday is the
strongest day and Saturday the weakest, a difference of only about 4.9%.

*IMAGE 2: Analysis of weekday performance*

Revenue by hour of the day

  Hour    Revenue       Share    Hour   Revenue       Share
  ------- ------------- -------- ------ ------------- -------
  6 AM    \$21,900.27   3.13%    2 PM   \$41,304.74   5.91%
  7 AM    \$63,526.47   9.09%    3 PM   \$41,733.10   5.97%
  8 AM    \$82,699.87   11.83%   4 PM   \$41,122.75   5.88%
  9 AM    \$85,169.53   12.19%   5 PM   \$40,134.31   5.74%
  10 AM   \$88,673.39   12.69%   6 PM   \$34,286.20   4.91%
  11 AM   \$46,319.14   6.63%    7 PM   \$28,446.68   4.07%
  12 PM   \$40,192.79   5.75%    8 PM   \$2,935.64    0.42%
  1 PM    \$40,367.45   5.78%                         

The business has a strong morning peak. The three hours from 8 AM to 10
AM bring in 36.7% of all revenue, and 7 AM to 10 AM brings in 45.8%.
Revenue then halves at 11 AM and stays flat at about \$40,000--\$42,000
per hour through to 5 PM, before tapering off in the evening. The 8 PM
hour contributes just 0.42% of revenue.

*IMAGE 3: Analysis of performance of hours of the day*

#### Product-Type Analysis

By product category

  Category             Revenue        Share    Units Sold
  -------------------- -------------- -------- ------------
  Coffee               \$269,952.45   38.63%   89,250
  Tea                  \$196,405.95   28.11%   69,737
  Bakery               \$82,315.64    11.78%   23,214
  Drinking Chocolate   \$72,416.00    10.36%   17,457
  Coffee beans         \$40,085.25    5.74%    1,828
  Branded              \$13,607.00    1.95%    776
  Loose Tea            \$11,213.60    1.60%    1,210
  Flavours             \$8,408.80     1.20%    10,511
  Packaged Chocolate   \$4,407.64     0.63%    487

Coffee and tea together generate 66.7% of revenue. Adding bakery and
drinking chocolate brings the four core categories to 88.9%. The
remaining five categories contribute 11.1% combined.

*IMAGE 4: Analysis of product category performance.*

#### 10.4 Yearly Sales Analysis

The dataset covers only 2023, and only its first six months, so a true
year-on-year comparison is not possible. The analysis therefore
summarizes the half-year and compares its two quarters.

  Period               Revenue        Share of period total   Units Sold
  -------------------- -------------- ----------------------- ------------
  Q1 (Jan--Mar 2023)   \$256,657.61   36.7%                   78,826
  Q2 (Apr--Jun 2023)   \$442,154.72   63.3%                   135,644
  H1 2023 total        \$698,812.33   100%                    214,470

Second-quarter revenue is 72.3% higher than the first quarter. Average
daily revenue for the half-year is \$3,860.84. Because the data stops at
June, the figures should not be annualised: doing so would assume the Q2
level continues all year, which the data cannot confirm.

#### 10.5 Monthly Sales Analysis

  Month      Revenue        Month-on-month change   Units Sold
  ---------- -------------- ----------------------- ------------
  January    \$81,677.74    --                      24,870
  February   \$76,145.19    -6.8%                   23,550
  March      \$98,834.68    +29.8%                  30,406
  April      \$118,941.08   +20.3%                  36,469
  May        \$156,727.76   +31.8%                  48,233
  June       \$166,485.88   +6.2%                   50,942

Revenue rose in every month except February, and June revenue is 103.8%
higher than January's. February's apparent dip is largely explained by
its length: it has 28 days against January's 31. On a per-day basis
February (\$2,719) was slightly above January (\$2,635). The growth is
broad-based: all three stores grew in each month from March to June, and
Hell's Kitchen led in every month.

*IMAGE 5: Analysis of monthly performance.*

### Dashboard Development

The Dashboard worksheet brings the analysis together in a single
interactive view.

Components

KPI cards: Total Revenue, Total Units Sold, Product Categories and Store
Locations.

Charts (six): monthly revenue (line), weekday revenue (Area and Bar),
hourly revenue (column), revenue by product category (column), revenue
by store location (column) and revenue by product category (Clustered
column).

Branding: a header banner, with a consistent color scheme.

*IMAGE 6: Coffee shop sales performance dashboard.*

### Key Findings and Insights

Revenue totals \$698,812.33 from 214,470 units across 149,116
transactions in six months, an average of \$3,860.84 per day.

Strong, consistent growth: monthly revenue doubled between January and
June (+103.8%), with Q2 revenue 72.3% above Q1. June is the best month
and accounts for 23.8% of all revenue.

Stores perform almost identically: Hell's Kitchen leads (33.8%) but only
2.8% separates the top and bottom store, so no store is a clear
underperformer on total revenue.

Different stores, different customers: Hell's Kitchen dominates coffee
bean sales.

Coffee and tea are the business: together they provide 66.7% of revenue,
and four product types provide 44.5%.

A pronounced morning peak: 7--10 AM generates 45.8% of revenue. Revenue
falls by half at 11 AM and stays flat through the afternoon.

Very weak late-evening trade: the 8 PM hour earns only 0.42% of revenue,
and 6 AM earns just 3.1%.

The trading week is balanced: weekday revenue varies by less than 5%,
with Monday strongest and Saturday weakest.

### Recommendations

The recommendations below are based on six months of data. They are
hypotheses to test, and should be confirmed against cost and staffing
data before they are acted on.

Align staffing and stock to the morning peak. Concentrate staff and
prepared stock from 7 to 10 AM, which produces nearly half of daily
revenue, and avoid over-staffing the flat midday and afternoon period.

Create demand in the afternoon. Test an afternoon offer (for example, a
bakery and drink bundle) to lift the flat 11 AM--5 PM period, which has
the most room to grow.

Review trading hours. Compare the labour and operating cost of the 8 PM
hour (0.42% of revenue) and the 6 AM hour (3.1%) against the revenue
they earn, and consider adjusting opening or closing times.

Replicate Hell's Kitchen's coffee bean performance. Investigate why it
sells roughly 1.7 to 1.8 times as many coffee beans as the other stores,
and test the same display, staff recommendation or promotion elsewhere.

Review the low-revenue range. Packaged Chocolate, Loose Tea and Branded
items earn little, so review whether their shelf space and stock
investment are justified. Flavours sells often but at a low value, and
may work best as an add-on to drinks.

Plan capacity for continued growth, but treat the trend with caution
until a full year of data confirms how much of it is seasonal.

Extend the dataset to a full year, and add cost, discount and staffing
data to move from revenue analysis to profitability analysis.

### Project Limitations

Short time window: Only six months (January--June 2023) are included.
Seasonality, year-on-year growth and the cause of the January--June
increase cannot be established.

Revenue, not profit: No cost, margin, discount or refund data is
available, so product and store rankings reflect revenue only.

No customer or staff data: There is no customer ID or employee field, so
repeat-purchase behavior, customer segments and salesperson performance
cannot be analyzed.

Currency assumed: Amounts are formatted as currency in the workbook, and
are presented here in US dollars (\$).

Descriptive analysis only: The work identifies patterns but does not
test statistical significance or forecast future sales. Differences
between stores in particular are small.

Manual workflow: Cleaning and calculated columns are performed in Power
Query and must be refreshed manually when new data is added.

### Tools

  -----------------------------------------------------------------------
  Tool or feature                     Use in the project
  ----------------------------------- -----------------------------------
  Power Query                         Primary platform for cleaning and
                                      transformation

  Power BI                            For analysis, visualization and
                                      dashboard creation.

  Profiling Tools and Remove          Data quality check.
  Duplicates                          

  DAX: SUM, DISTINCT COUNT, DAYNAME,  Calculated columns and Measures
  HOUR, and MONTH NAME.               

  Chart/Visuals                       Aggregation and visual summaries

  Microsoft Word                      Project documentation
  -----------------------------------------------------------------------

### 16. Project Workflow

Understand the data: Open the raw file, then count rows and columns and
identify the period and categories covered.

Standardize: Change table name from Transactions to Sales_data.

Validate: Check for duplicate transaction IDs, blank cells and errors.

Enrich: Add the Day, Month, Hour and Revenue columns, and apply currency
formatting.

Analyze and Visualize: Build visuals for month, weekday, hour, product
category and store location.

Assemble: Arrange cards and visuals in the report view canva.

Interpret: Draw out the findings and recommendations.

Document: Record the method, results and limitations (this document).

### 17. Workbook Structure

The workbook (coffe_shop_sales_analysis.xlsb) contains 11 worksheets:

  ---------------------------------------------------------------------------------
  \#                      Worksheet                         Contents
  ----------------------- --------------------------------- -----------------------
  1                       Raw_Sales_Data                    Original, unmodified
                                                            transaction data (11
                                                            columns)

  2                       Sales_Data                        Cleaned table with
                                                            calculated columns (15
                                                            columns)

  3                       Store_Location_Distinct_Count     DAX: distinct count of
                                                            store locations (3)

  4                       Product_Category_Distinct_Count   DAX: distinct count of
                                                            product categories (9)

  5                       Revenue by month                  Line chart of monthly
                                                            revenue

  6                       Revenue by weekday                Column chart of weekday
                                                            revenue

  7                       Revenue by hour                   Column chart of hourly
                                                            revenue

  8                       Revenue by product category       Clustered column chart
                                                            of category revenue

  9                       Revenue by store location         Column chart of store
                                                            revenue

  10                      Unit sold on weekday              Clustered bar chart of
                                                            product type revenue

  11                      Dashboard                         Five cards and six
                                                            charts
  ---------------------------------------------------------------------------------

### 18. Conclusion

The project turned 149,116 raw transaction records into a clean,
validated dataset, a set of reconciled KPIs and an interactive
dashboard. The analysis shows a healthy and fast-growing business:
revenue doubled between January and June 2023, the three stores perform
almost equally, and coffee and tea are the dominant products. Sales peak
sharply in the morning and are weak late in the evening.

The clearest opportunities are to match staffing and stock to the
morning peak, build demand in the flat afternoon period, test whether
the earliest and latest trading hours justify their cost, and copy
store-specific strengths across locations. The main limitation is the
six-month window, which means that growth and seasonality cannot yet be
separated. Extending the data to a full year, and adding cost and
customer information, would make the next phase of analysis considerably
more powerful.

### Appendix A: Data Dictionary

Cleaned_Sales_Data (15 columns)

  --------------------------------------------------------------------------
  Column            Data type         Description       Origin
  ----------------- ----------------- ----------------- --------------------
  TransactionId     Integer           Unique identifier Original
                                      for each          (transaction_id)
                                      transaction (sale 
                                      line)             

  TransactionDate   Date              Date of the sale, Original
                                      1 Jan -- 30 Jun   (transaction_date)
                                      2023              

  Day               Text              Day of the week,  Calculated
                                      for example       
                                      Sunday            

  Month             Text              Month name, for   Calculated
                                      example January   

  TransactionTime   Time              Time the sale was Original
                                      recorded          (transaction_time)

  Hour              Text              Hour of the sale, Calculated
                                      for example 7 AM  

  TransactionQty    Integer           Number of units   Original
                                      sold in the       (transaction_qty)
                                      transaction       
                                      (1--8)            

  StoreId           Integer           Numeric           Original (store_id)
                                      identifier of the 
                                      store             

  StoreLocation     Text              Store name:       Original
                                      Astoria, Hell's   (store_location)
                                      Kitchen or Lower  
                                      Manhattan         

  ProductId         Integer           Numeric           Original
                                      identifier of the (product_id)
                                      product (80       
                                      distinct)         

  UnitPrice         Currency          Price per unit    Original
                                      (\$0.80 --        (unit_price)
                                      \$45.00)          

  Revenue           Currency          UnitPrice ×       Calculated
                                      TransactionQty    

  ProductCategory   Text              Top-level product Original
                                      group (9          (product_category)
                                      categories)       

  ProductType       Text              Sub-group within  Original
                                      a category (29    (product_type)
                                      types)            

  ProductDetail     Text              Product name      Original
                                      including size,   (product_detail)
                                      for example Latte 
                                      Rg                
  --------------------------------------------------------------------------

Size abbreviations in ProductDetail: Sm = small, Rg = regular, Lg =
large.
