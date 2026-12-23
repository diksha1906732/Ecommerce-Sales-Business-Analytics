###Exploratory Data Analysis (EDA)

## 1. Overview

Exploratory Data Analysis (EDA) was performed to understand the ecommerce dataset, identify patterns, analyze relationships between variables, and extract meaningful business insights.

## 2. Analysis Performed

### 2.1 Data Exploration
- Explored all cleaned datasets.
- Checked dataset dimensions, columns, and data types.
- Reviewed statistical summaries.

### 2.2 Univariate Analysis
- Analyzed order status distribution.
- Examined payment methods.
- Studied review score distribution.
- Explored numerical variables such as product price and freight value.

### 2.3 Bivariate Analysis
- Compared payment methods with average payment values.
- Analyzed delivery time.
- Examined product category prices.
- Studied payment installments and payment values.

### 2.4 Multivariate Analysis
- Analyzed relationships between payment methods, installments, and payment values.
- Compared product categories using price, freight, and order-item counts.
- Examined delivery time and customer review scores.

### 2.5 Time Series Analysis
- Analyzed monthly order trends.
- Calculated monthly revenue.
- Examined yearly revenue trends.

### 2.6 Correlation Analysis
- Calculated correlations between product price and freight value.
- Analyzed correlations between payment sequential, installments, and payment value.

## 3. Business Insights

### 3.1 Order Analysis
- 97.02% of orders were successfully delivered.
- 0.63% of orders were canceled.
- 0.61% of orders were unavailable.

### 3.2 Payment Analysis
- Credit cards were the most frequently used payment method.
- Credit cards generated the highest total payment value.
- Boleto was the second most frequently used payment method.
- Vouchers had the lowest average payment value.

### 3.3 Product and Category Analysis
- Product categories were analyzed based on total sales, average price, and order-item count.
- Category performance can help identify products that contribute most to sales.

### 3.4 Delivery and Customer Review Analysis
- Delivery time was compared with customer review scores.
- This analysis helps identify possible relationships between delivery performance and customer satisfaction.

### 3.5 Revenue and Sales Trends
Yearly revenue based on product price:

| Year | Revenue |
|---|---:|
| 2016 | 49,785.92 |
| 2017 | 6,155,806.98 |
| 2018 | 7,386,050.80 |

- 2018 recorded the highest revenue.
- Revenue increased from 2017 to 2018.
- The 2016 and 2018 periods may be incomplete, so yearly comparisons should be interpreted carefully.

### 3.6 Correlation Findings
- Product price and freight value had a moderate positive correlation of 0.4142.
- Payment installments and payment value had a moderate positive correlation of 0.3308.
- Payment sequential and payment installments had a very weak negative correlation of -0.0864.
- Payment sequential and payment value had a very weak negative correlation of -0.0696.

**Note:** Correlation does not imply causation.

## 4. Business Recommendations

- Investigate canceled and unavailable orders to improve order fulfillment.
- Maintain a smooth and reliable credit card payment experience.
- Monitor product category performance to identify high-performing categories.
- Analyze delivery delays to improve customer satisfaction.
- Monitor monthly and yearly sales trends for better business planning.
- Review freight costs and their relationship with product prices.

## 5. Conclusion

EDA helped identify important patterns in order status, payment methods, product categories, delivery performance, revenue trends, and numerical relationships.

The findings provide a foundation for understanding business performance and making data-driven decisions.