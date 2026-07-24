
# Quantium Data Analytics

## Data Assessment

### Transaction Dataset

- The transaction dataset contains **264,836 rows** and **8 columns**.
- The dataset includes transaction details such as the transaction date, store number, loyalty card number, transaction ID, product information, quantity purchased, and total sales.
- The dataset was loaded successfully without any import issues.
- No missing values were found in any of the columns.
- The `DATE` column is currently stored as an integer (`int64`) instead of a date format. This column requires further investigation and may need to be converted into a proper datetime format before analysis.

## Summary Statistics

- The `PROD_QTY` column ranges from **1** to **200**.
- No zero or negative quantities were found.
- The maximum quantity (200) appears unusually high and will be investigated further during outlier analysis.

- The `TOT_SALES` column ranges from **1.50** to **650.00**.
- No negative or zero sales values were observed.
- Higher sales values will be examined later to determine whether they represent genuine bulk purchases or potential outliers.

- The `STORE_NBR`, `LYLTY_CARD_NBR`, and `TXN_ID` columns appear to contain valid numerical values.

### Customer Dataset

#### Dataset Overview

- The customer dataset contains **72,637 records** and **3 columns**.
- It stores customer-related information, including the loyalty card number, customer life stage, and premium customer segment.
- The dataset was loaded successfully without any import issues.

#### Data Types

| Column | Data Type | Status |
|---------|-----------|--------|
| LYLTY_CARD_NBR | int64 | Correct |
| LIFESTAGE | object | Correct |
| PREMIUM_CUSTOMER | object | Correct |

#### Observation

- All three columns have appropriate data types.
- The `LYLTY_CARD_NBR` column is correctly stored as an integer.
- The `LIFESTAGE` and `PREMIUM_CUSTOMER` columns are categorical variables stored as text (`object`).
- No data type conversions are required at this stage.
- The customer dataset contains only one numerical column (`LYLTY_CARD_NBR`), which represents the customer loyalty card number.

#### Observations

- The loyalty card numbers range from **1,000** to **2,373,711**.
- No unusual or invalid numerical values were identified.
- The summary statistics do not indicate any immediate data quality issues.
- The remaining columns (`LIFESTAGE` and `PREMIUM_CUSTOMER`) are categorical and will be explored during the customer behaviour analysis.

               #### data cleaning in transaction dataset #### 

- dorp the duplicates (only one row was there)
- The DATE column was stored as Excel serial numbers so we have Converted the DATE column to `datetime` using `pd.to_datetime()` with `origin="1899-12-30"`.

## Outlier Analysis in transaction dataset

- Both `PROD_QTY` and `TOT_SALES` contain extreme outliers.
- The outliers are significantly larger than the majority of observations.
- Box plots identified two extreme outlier records in both `PROD_QTY` and `TOT_SALES`.
- The same two records appear as outliers in both columns.
- The quantity and total sales are consistent with each other, indicating these are likely genuine high-volume transactions rather than data entry errors.
- Therefore, no outliers were removed.
- They are likely valid bulk purchase transactions.

### Product Validation in transaction dataset

- The dataset contained products that were not chips.
- Product names were inspected, and 18,094 transactions containing the word "Salsa" were   identified.
- Removed all salsa transactions from the dataset.
- The business objective is to analyze chip purchasing behaviour. Salsa is a complementary product, not a chip product, so including it would affect the analysis.

### Feature Engineering - PACK_SIZE

- Extracted the pack size (weight in grams) from the `PROD_NAME` column.
- Created a new numerical feature called `PACK_SIZE`.
- Updated the regular expression to handle both uppercase (`G`) and lowercase (`g`).
- Successfully extracted the pack size for all products with no missing values.

### Feature Engineering - BRAND

- Extracted the brand name from the `PROD_NAME` column.
- Standardized inconsistent brand names by replacing abbreviations and misspellings with their correct names.
- Created a clean `BRAND` feature for accurate brand-level analysis.

### Observation merged both dataset

The transaction dataset was successfully merged with the customer purchase behaviour dataset using the `LYLTY_CARD_NBR` field. This integration combines transaction details with customer attributes such as **LIFESTAGE** and **PREMIUM_CUSTOMER**, enabling customer segmentation and behavioural analysis. The merge was completed successfully without introducing any significant missing values.

### EDA

### Total Sales by Brand

- Kettle generated the highest total sales among all brands.
- Doritos, Smiths, and Pringles were the next highest-selling brands.
- Burger generated the lowest total sales.
- The top four brands contributed a significantly larger share of total sales than the remaining brands.
- Sales are concentrated among a few leading brands, indicating stronger customer preference for these brands.

- insight
Customers show a strong preference for Kettle, Doritos, Smiths, and Pringles. These brands should be prioritized for inventory management, promotions, and shelf space, while low-performing brands may require promotional strategies or product review.

### Total Sales by Pack Size

- The 175g pack size generated the highest total sales among all pack sizes.
- The 150g pack size was the second highest-selling pack size.
- Pack sizes 134g, 110g, 170g, and 330g also recorded strong sales.
- Pack sizes such as 70g, 90g, 125g, 180g, and 220g generated the lowest sales.
- Medium-sized packs (110g–175g) were more popular than very small or very large pack sizes.

- insight
Customers prefer medium-sized chip packs, especially the 175g and 150g variants. These pack sizes should receive higher inventory levels and greater promotional focus. Lower-selling pack sizes may require targeted marketing or a review of their product assortment.

### Total Quantity Sold by Brand

- Kettle sold the highest quantity of products among all brands.
- Smiths, Doritos, and Pringles were the next highest-selling brands by quantity.
- Burger and French sold the lowest quantity of products.
- A few leading brands account for a large share of the total quantity sold.
- The quantity sold follows a similar pattern to total sales, indicating that the top-selling brands are also the most frequently purchased.

-insight
Customers purchase Kettle products more frequently than any other brand, making it the market leader in terms of quantity sold. Since Kettle also generated the highest sales, it is both a high-volume and high-revenue brand. Retailers should ensure sufficient stock availability and prioritize promotional activities for this brand.

### Monthly Sales Trend

- December recorded the highest total sales during the analysis period.
- February recorded the lowest total sales.
- Sales remained relatively stable throughout the year, with only moderate month-to-month fluctuations.
- A noticeable decline occurred in February, followed by a strong recovery in March.
- Overall, there is no clear long-term increasing or decreasing trend in monthly sales.

- insight
Monthly sales remained fairly consistent throughout the year, indicating stable customer demand. The significant drop in February may require further investigation to determine whether it was caused by seasonal factors, fewer trading days, or other business-related events.

### Top 10 Best-Selling Products

- Dorito Corn Chip Supreme 380g generated the highest total sales among all products.
- Smiths Crinkle Chip Original Big Bag 380g ranked second in total sales.
- Kettle and Smiths products appear multiple times in the top 10 list, indicating strong customer preference for these brands.
- Most of the top-selling products are available in medium to large pack sizes (175g–380g).
- The sales difference among the top 10 products is relatively small, showing consistent demand across these popular products.

-insight
Premium products from Kettle, Smiths, and Doritos dominate the top-selling product list. Maintaining stock availability and promoting these products can help maximize sales. Since medium and large pack sizes are highly preferred, inventory planning should prioritize these pack sizes.

### Distribution of Transaction Sales

- Most transactions are concentrated between **$5 and $10**.
- The highest frequency of transactions occurs around **$7–$8**.
- The distribution is positively (right) skewed, with a small number of higher-value transactions.
- Very few transactions exceed **$12**, indicating that high-value purchases are uncommon.

-insight
Most customers make low to medium-value purchases, with transaction values typically ranging from $5 to $10. High-value transactions are rare, suggesting that regular purchases consist of a small number of chip packs rather than large bulk purchases.

### Frequency of Pack Sizes

- The 175g pack size has the highest purchase frequency among all pack sizes.
- The 150g pack size is the second most frequently purchased.
- Pack sizes 110g, 134g, and 170g are also popular among customers.
- Very small (70g–90g) and less common pack sizes (125g, 180g, 220g) have relatively low purchase frequencies.
- Customer purchases are concentrated around medium-sized pack sizes, indicating a strong preference for these products.

-insight
Medium-sized pack sizes, particularly 175g and 150g, dominate customer purchases. Retailers should prioritize these pack sizes in inventory planning and promotional campaigns to maximize sales and meet customer demand.

### Relationship Between Pack Size and Total Sales

- Most transactions have total sales below $30, regardless of pack size.
- Larger pack sizes generally tend to have higher transaction values, indicating a positive relationship between pack size and sales.
- A few extreme transactions are visible, representing bulk purchases with unusually high sales values.
- No strong linear relationship is observed because transaction value also depends on the quantity purchased, not only the pack size.

-insight
Larger pack sizes often contribute to higher transaction values, but pack size alone does not determine sales. The quantity purchased also plays an important role in the final transaction value.

### Correlation Between Numerical Features

- `PROD_QTY` and `TOT_SALES` have a strong positive correlation (0.73), indicating that purchasing more products generally results in higher transaction values.
- `PACK_SIZE` and `TOT_SALES` have a moderate positive correlation (0.35), suggesting that larger pack sizes tend to increase transaction value, but the relationship is not strong.
- `PACK_SIZE` and `PROD_QTY` show almost no correlation (0.01), indicating that the number of packs purchased is independent of the pack size.

-insight
The quantity of products purchased has a much greater impact on total sales than pack size. While larger pack sizes contribute to higher transaction values, increasing the number of products purchased is the primary driver of sales revenue.

### custmor distribution 

-The customer distribution varies across different life stage segments. **Retirees** represent the largest customer group, followed closely by **Older Singles/Couples** and **Young Singles/Couples**. In contrast, **New Families** form the smallest customer segment. This indicates that the supermarket serves a larger proportion of mature and independent customers than newly established families.

-insight
The dominance of Retirees and Single/Couple customer groups suggests that marketing strategies and product assortments should be tailored to their purchasing preferences. Although New Families represent a smaller customer segment, targeted promotions and family-oriented product bundles could help increase engagement and sales within this group.

### Customer Distribution by Premium Customer

- The customer base is distributed across three premium customer categories. **Mainstream** customers represent the largest segment, followed by **Budget** customers, while **Premium** customers form the smallest group. This indicates that the majority of customers belong to the mainstream market segment.

- Insight
The high proportion of Mainstream customers suggests that they are the supermarket's primary target market and are likely to contribute significantly to overall sales. Budget customers also represent a substantial portion of the customer base, indicating the importance of value-oriented pricing and promotions. Although Premium customers are fewer, they may present opportunities for higher-margin products and personalized marketing strategies.

### Sales by Life Stage

- The **Older Singles/Couples** segment generated the highest total sales, followed by **Retirees** and **Older Families**. In contrast, **New Families** contributed the lowest sales among all life stage categories. This indicates that older customer segments account for a significant share of the supermarket's total revenue.

- Insight
Older customer segments are the supermarket's strongest revenue contributors. The business should prioritize these groups through targeted promotions, loyalty rewards, and product assortments that match their purchasing preferences. Although New Families contribute less revenue, introducing family-oriented offers and value packs could help increase their engagement and spending.

###  Sales by Premium Customer

- Among the three premium customer categories, **Mainstream** customers generated the highest total sales, followed by **Budget** customers. **Premium** customers contributed the lowest total sales. This suggests that the supermarket's revenue is primarily driven by Mainstream customers.

- Insight
Since Mainstream customers contribute the largest share of total sales, the supermarket should continue focusing on this segment through targeted promotions, loyalty programs, and product availability. Budget customers also represent a significant revenue source, making value-based offers important. Although Premium customers generate lower overall sales, they may be interested in premium product ranges and personalized marketing campaigns that could increase their spending.

### Average Spend per Customer

- The average spending per transaction is relatively consistent across all customer segments, ranging from approximately **$7.1 to $7.7**. **Young Singles/Couples** and **Retirees** show slightly higher average spending across most premium customer categories, while **Midage Singles/Couples** tend to have the lowest average spend. Overall, the differences between Budget, Mainstream, and Premium customers are relatively small within each life stage.

- Insight
The similar average spending across customer segments suggests that higher total sales are driven primarily by a larger number of transactions rather than significantly higher spending per purchase. Therefore, increasing customer visits and purchase frequency through loyalty programs and targeted promotions may have a greater impact on revenue than focusing solely on increasing the value of individual purchases.

### Average Chips Purchased by Customer Segment

- The average quantity of chips purchased per transaction is relatively consistent across all customer segments, ranging from approximately **1.8 to 2.0 packs**. **Older Families** purchase the highest average quantity per transaction, while **Young Singles/Couples** purchase slightly fewer packs on average. Overall, there is only a small variation in purchase quantity across different life stage and premium customer categories.

- insight
The similarity in average purchase quantity suggests that customer segments exhibit comparable buying behaviour in terms of the number of chip packs purchased per transaction. Since quantity differences are minimal, overall sales are more likely influenced by customer traffic and purchase frequency rather than the number of packs bought in each transaction.

### Average Price per Unit

- The average price per unit remains fairly consistent across all customer segments, ranging from approximately **$3.7 to $4.0** per pack. **Mainstream Midage Singles/Couples** pay the highest average price per unit, while **Premium Young Singles/Couples** pay the lowest. Overall, price differences between customer segments are relatively small.

- Insight
The small variation in average price per unit suggests that customers across different life stages and premium categories purchase products within a similar price range. This indicates that sales performance is more strongly influenced by customer volume and purchasing frequency than by differences in product pricing.

### Business Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Focus on high-value customer segments** such as Older Singles/Couples and Retirees through targeted promotions and loyalty programs, as they contribute the highest total sales.

2. **Maintain strong engagement with Mainstream customers**, since they represent the largest customer segment and generate the highest overall revenue.

3. **Increase customer visit frequency** through personalized offers and rewards, as purchase frequency appears to have a greater impact on revenue than transaction value.

4. **Promote family-sized products and bundle offers** to encourage higher purchase quantities among family-oriented customer segments.

5. **Develop targeted marketing campaigns** for lower-performing segments, such as New Families, to improve customer engagement and increase sales.

6. **Optimize inventory planning** by ensuring that products preferred by high-performing customer segments remain well stocked, reducing the risk of lost sales.

7. **Use customer segmentation for future marketing strategies**, allowing the supermarket to deliver personalized promotions based on customer life stage and purchasing behaviour.

