# E-Commerce Sales Funnel & Revenue Optimization Analysis

## 📌 Project Overview
This project analyzes the end-to-end e-commerce sales funnel using **SQL** to extract and transform data, and **Power BI** to visualize drop-off points, evaluate traffic source efficiency, and optimize overall revenue. The insights derived from this interactive analysis provide actionable recommendations for marketing spend and user experience (UX) improvements. 

## 🛠️ Tech Stack
* **Database & Analysis:** SQL (CTEs, Funnel Analysis, Aggregations, Time-to-conversion tracking)
* **Data Visualization:** Power BI (Interactive Dashboard for Funnel & Revenue Tracking)

## 📊 Key Insights & Data Summary

**1. Overall Funnel Health**
Out of 5,000 unique visitors, 826 successfully made a purchase, resulting in a highly effective **17% overall conversion rate**. 

**2. The Checkout Flow is Highly Efficient**
The conversion rates deep in the funnel show no critical bottlenecks:
* **View to Cart:** 31%
* **Cart to Checkout:** 71%
* **Checkout to Payment:** 82%
* **Payment to Purchase:** 92%

**3. Traffic Source Efficiency**
* **Email** is the highest-converting channel by a landslide (34% purchase conversion rate).
* **Organic** traffic brings the most volume (2,038 views) and maintains a strong conversion rate (17%).
* **Social Media** drives a substantial amount of traffic (1,472 views) but suffers from the lowest efficiency (7% conversion rate), indicating a high volume of "window shoppers."

**4. Revenue Metrics**
* **Total Revenue:** ~$87,975
* **Average Order Value (AOV):** ~$106.50
* **Revenue per Visitor:** ~$17.59

---

## 💡 Final Strategic Recommendations

### 1. UX & Website Optimization
* **Don't Touch the Checkout Flow:** The conversion rates from Checkout Start to Purchase are excellent (~80%+). This indicates the technical payment flow is frictionless. Do not redesign the checkout page right now; you risk breaking something that is working perfectly.

### 2. Marketing Strategy
* **Stop Over-Investing in Social for Sales:** Social Media is driving nearly 30% of our traffic but has the lowest conversion rate. **Action:** Shift budget away from "Traffic" objectives on social ads and focus on "Retargeting" or "Lead Gen" to capture emails instead.
* **Double Down on Email Marketing:** Email is the highest converting channel. **Action:** Implement an aggressive email capture popup for those high-volume Social visitors. If we can get them onto our email list, the data proves they are far more likely to buy later.

### 3. Financial & Revenue
* **Audit Ad Spend against AOV:** With an Average Order Value of ~$106, we must set a strict Customer Acquisition Cost (CAC) limit. If we are paying more than $30-$40 to acquire a customer via Social Media ads (which convert poorly), we are likely losing money on those specific transactions.