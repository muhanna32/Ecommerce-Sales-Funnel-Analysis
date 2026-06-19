# E-Commerce Sales Funnel & Revenue Optimization Analysis 🛒📊

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=mysql&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-4CAF50?style=for-the-badge)

## 📌 Project Overview
This project provides a comprehensive end-to-end analysis of the customer journey within an e-commerce platform, tracking users from their initial page view to the final purchase. 
The primary goal is to identify funnel bottlenecks, measure conversion rates across different stages, and analyze revenue to determine the most effective marketing channels.

**SQL** was used to extract, process, and analyze the raw data, while a fully interactive **Power BI** dashboard was built to visualize the findings and provide actionable insights for decision-makers.

## 🎯 Key Analysis Objectives
1. **Sales Funnel Analysis:** Tracking user drop-offs at each stage (Page View ➔ Add to Cart ➔ Checkout Start ➔ Payment Info ➔ Purchase).
2. **Conversion Rates:** Calculating stage-to-stage conversion rates to pinpoint exactly where potential customers are lost.
3. **Traffic Source Performance:** Evaluating the performance of different marketing channels (Organic, Paid Ads, Social, Email) based on sales volume and conversion rates.
4. **Time-to-Conversion Analysis:** Calculating the average time it takes for a user to move from browsing to purchasing.
5. **Revenue Analysis:** Measuring Total Revenue, Average Order Value (AOV), and Revenue Per Visitor (RPV).

## 📊 Key Findings & Insights
- **Funnel Overview:** Out of **5,000 unique visitors**, **826 users** successfully completed a purchase, resulting in an overall conversion rate of **16.5%**.
- **Revenue Generation:** The store generated **$87,975.11** in total revenue, with an Average Order Value (AOV) of **$106.50**.
- **Traffic Sources Analysis:**
  - **Organic Traffic** is the top-performing channel, bringing in the highest number of visitors and securing the most sales (343 purchases).
  - **Paid Ads** proved to be a highly effective source with a strong conversion rate.
  - **Social Media** generated significant traffic (1,472 visitors) but suffered from a relatively low conversion rate (only 102 purchases), indicating a need for better targeting or landing page optimization.

## 🛠️ Tools & Technologies Used
- **Database & Querying:** SQL (CTEs, Aggregate Functions, Date/Time Functions).
- **Data Visualization:** Power BI (Interactive Dashboards, DAX, Data Modeling).
- **Dataset:** `user_events.csv` (contains user IDs, event types, timestamps, revenue, and traffic sources).

## 💡 Final Strategic Recommendations

### 1. UX & Website Optimization
* **Don't Touch the Checkout Flow:** The conversion rates from Checkout Start to Purchase are excellent (~75%+). This indicates the technical payment flow is frictionless. Do not redesign the checkout page right now; you risk breaking something that is working perfectly.

### 2. Marketing Strategy
* **Stop Over-Investing in Social for Sales:** Social Media is driving nearly 30% of our traffic but has the lowest conversion rate. **Action:** Shift budget away from "Traffic" objectives on social ads and focus on "Retargeting" or "Lead Gen" to capture emails instead.
* **Double Down on Email Marketing:** Email is the highest converting channel. **Action:** Implement an aggressive email capture popup for those high-volume Social visitors. If we can get them onto our email list, the data proves they are far more likely to buy later.

### 3. Financial & Revenue
* **Audit Ad Spend against AOV:** With an Average Order Value of ~$106, we must set a strict Customer Acquisition Cost (CAC) limit. If we are paying more than $30-$40 to acquire a customer via Social Media ads (which convert poorly), we are likely losing money on those specific transactions.
